# mTLS selbst ausprobieren

Du baust eine kleine eigene Zertifizierungsstelle (CA), startest einen Server, der von jedem Client ein Zertifikat verlangt, und siehst den Unterschied mit und ohne Client-Zertifikat. Du brauchst dafür keinen Cluster, nur `openssl`, `curl` und `python3`. Wer will, macht danach Teil 2 (optional, Beta): mTLS zwischen Pods mit Cilium und Ztunnel auf kind. Getestet mit OpenSSL 3.0.13 unter Ubuntu 24.04.

## 1. CA und zwei Zertifikate erzeugen

```bash
mkdir mtls-test && cd mtls-test

# CA
openssl req -x509 -newkey rsa:2048 -nodes -keyout ca.key -out ca.crt \
  -subj "/CN=demo-ca" -days 2

# Server- und Client-Zertifikat, beide von der CA unterschrieben
for n in server client; do
  openssl req -newkey rsa:2048 -nodes -keyout $n.key -out $n.csr -subj "/CN=$n"
  printf "subjectAltName=DNS:localhost\n" > $n.ext
  openssl x509 -req -in $n.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
    -out $n.crt -days 2 -extfile $n.ext
done
```

## 2. Server, der ein Client-Zertifikat verlangt

Lege die Datei `srv.py` an:

```python
import http.server, ssl

ctx = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
ctx.load_cert_chain("server.crt", "server.key")
ctx.load_verify_locations("ca.crt")
ctx.verify_mode = ssl.CERT_REQUIRED      # das macht aus TLS mTLS

class H(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        cn = self.connection.getpeercert()["subject"][0][0][1]
        self.send_response(200); self.end_headers()
        self.wfile.write(f"hallo {cn}\n".encode())

s = http.server.HTTPServer(("127.0.0.1", 8443), H)
s.socket = ctx.wrap_socket(s.socket, server_side=True)
s.serve_forever()
```

```bash
python3 srv.py &
```

## 3. Ohne und mit Client-Zertifikat

```bash
curl -sS --cacert ca.crt https://localhost:8443/
```

Erwartete Ausgabe (der Server lehnt ab, weil kein Zertifikat mitkommt):

```
curl: (56) OpenSSL SSL_read: OpenSSL/3.0.13: error:0A00045C:SSL routines::tlsv13 alert certificate required, errno 0
```

```bash
curl -sS --cacert ca.crt --cert client.crt --key client.key https://localhost:8443/
```

```
hallo client
```

Der Server kennt jetzt den Namen aus dem Zertifikat (`client`) und kann danach entscheiden, was dieser Client darf.

## 4. Aufräumen

```bash
kill %1
cd .. && rm -r mtls-test
```

## Was du hier gesehen hast

- Die Verbindung kommt nur zustande, wenn der Client ein Zertifikat zeigt, das die CA des Servers unterschrieben hat.
- Die Meldung `certificate required` kommt, wenn der Server ein Client-Zertifikat verlangt und keines mitgeschickt wird (hier mit TLS 1.3).
- Im Cluster übernimmt diese Arbeit meist ein Service Mesh (zum Beispiel Istio), das Zertifikate pro Pod ausstellt und erneuert. Das Prinzip ist dasselbe wie hier.

---

# Teil 2 (optional, Beta): mTLS im Cluster mit Cilium und Ztunnel

Hier schaltest du mTLS zwischen Pods ein und siehst im Mitschnitt, was sich ändert. Du brauchst `docker`, `kind`, `kubectl`, `helm` und `openssl`. Getestet mit kind 0.33.0 (Kubernetes 1.37.0), Cilium 1.20.5 und Helm 3.17.

**Achtung, Beta:** Die Ztunnel-Verschlüsselung ist bei Cilium als Beta gekennzeichnet. Ciliums ältere Funktion „Mutual Authentication" ist in 1.20 als veraltet markiert und in der Entwicklungsversion 1.21 entfernt. Lies vor dem Einsatz die Release Notes deiner Version. Ztunnel braucht `iptables` im Kernel, verschlüsselt nur TCP und lässt sich nur pro Namespace einschalten, nicht pro Pod.

## 5. Cluster ohne Standard-CNI anlegen

Alle Befehle schreiben in eine eigene Kubeconfig, damit deine `~/.kube/config` unberührt bleibt:

```bash
mkdir ztunnel-test && cd ztunnel-test
export KUBECONFIG="$PWD/kubeconfig"

cat > kind.yaml <<'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
networking:
  disableDefaultCNI: true
nodes:
- role: control-plane
- role: worker
- role: worker
EOF

kind create cluster --name ztunnel --config kind.yaml --kubeconfig "$KUBECONFIG"
```

Die Nodes bleiben `NotReady`, bis ein CNI da ist. Das ist hier normal.

## 6. Schlüssel für den Ztunnel erzeugen

Ztunnel braucht ein Schlüsselpaar für die Verbindung zur Steuerung (bootstrap) und eine eigene CA, mit der er die kurzlebigen Zertifikate der Pods ausstellt. Das Skript stammt aus der Cilium-Doku. Die Schlüssel entstehen nur für diesen Test:

```bash
mkdir keys && cd keys

openssl genrsa -out bootstrap-private.key 2048
cat > openssl.conf <<'EOF'
[ req ]
distinguished_name = req_distinguished_name
x509_extensions = v3_ca
prompt = no

[ req_distinguished_name ]
O = cluster.local

[ v3_ca ]
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid:always,issuer
basicConstraints = CA:FALSE
keyUsage = digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth, clientAuth
subjectAltName = @alt_names

[alt_names]
DNS.1 = localhost
EOF
openssl req -x509 -new -nodes -key bootstrap-private.key -sha256 -days 3650 \
  -out bootstrap-root.crt -config openssl.conf

openssl genrsa -out ca-private.key 2048
cat > openssl.conf <<'EOF'
[ req ]
distinguished_name = req_distinguished_name
x509_extensions = v3_ca
prompt = no

[ req_distinguished_name ]
O = cluster.local

[ v3_ca ]
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid:always,issuer
basicConstraints = critical, CA:true
keyUsage = critical, digitalSignature, cRLSign, keyCertSign
EOF
openssl req -x509 -new -nodes -key ca-private.key -sha256 -days 3650 \
  -out ca-root.crt -config openssl.conf

kubectl --namespace kube-system create secret generic cilium-ztunnel-secrets \
  --from-file=bootstrap-private.key=bootstrap-private.key \
  --from-file=bootstrap-root.crt=bootstrap-root.crt \
  --from-file=ca-private.key=ca-private.key \
  --from-file=ca-root.crt=ca-root.crt

cd ..
```

## 7. Cilium mit Ztunnel installieren

```bash
helm repo add cilium https://helm.cilium.io/
helm repo update cilium

helm install cilium cilium/cilium --version 1.20.5 \
  --namespace kube-system \
  --set encryption.enabled=true \
  --set encryption.type=ztunnel

kubectl -n kube-system rollout status ds/cilium --timeout=300s
```

Das Image kann beim ersten Mal ein paar Minuten laden. Danach prüfst du, ob Ztunnel aktiv ist:

```bash
kubectl -n kube-system describe cm cilium-config | grep enable-ztunnel -A2
```

```
enable-ztunnel:
----
true
```

Außerdem läuft jetzt auf jedem Node ein Pod `ztunnel-cilium-...`, dessen Image von Cilium kommt (`quay.io/cilium/ztunnel`).

## 8. Zwei Namespaces: einer mit mTLS, einer ohne

In jedem Namespace läuft ein Server (nginx) auf dem einen Worker und ein Client (curl) auf dem anderen. So muss der Traffic zwischen den Nodes laufen:

```bash
for ns in plain-demo mtls-demo; do
  kubectl create namespace $ns
  cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata: {name: server, namespace: $ns}
spec:
  nodeName: ztunnel-worker
  containers: [{name: nginx, image: nginx:1.27-alpine}]
---
apiVersion: v1
kind: Pod
metadata: {name: client, namespace: $ns}
spec:
  nodeName: ztunnel-worker2
  containers: [{name: curl, image: curlimages/curl:8.11.1, command: [sleep, "3600"]}]
EOF
done

# nur mtls-demo bekommt das Label
kubectl label namespace mtls-demo io.cilium/mtls-enabled=true

kubectl -n plain-demo wait --for=condition=Ready pod/server pod/client --timeout=240s
kubectl -n mtls-demo wait --for=condition=Ready pod/server pod/client --timeout=240s
```

Pods, die schon vor dem Label liefen, nimmt Cilium nachträglich auf. Hier legen wir die Pods vor dem Label an, das funktioniert also genauso.

## 9. Mitschneiden

Ein Sniffer-Pod mit `hostNetwork` auf dem Server-Node sieht den Traffic, der dort ankommt:

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata: {name: sniffer, namespace: default}
spec:
  nodeName: ztunnel-worker
  hostNetwork: true
  containers:
  - name: s
    image: nicolaka/netshoot:latest
    command: [sleep, "3600"]
    securityContext: {privileged: true}
EOF
kubectl wait --for=condition=Ready pod/sniffer --timeout=240s
```

Erst der Namespace ohne Label. Der Mitschnitt läuft 12 Sekunden im Hintergrund, in der Zeit schickt der Client dreimal einen Request mit einem „geheimen" Token:

```bash
IP=$(kubectl -n plain-demo get pod server -o jsonpath='{.status.podIP}')
kubectl exec sniffer -- sh -c \
  "timeout 12 tcpdump -i any -nn -A -l 'host $IP or port 15008' 2>/dev/null > /tmp/plain.txt" &
sleep 3
for i in 1 2 3; do
  kubectl -n plain-demo exec client -- curl -s -o /dev/null \
    -H "Authorization: Bearer geheim-4711" http://$IP/
done
wait
kubectl exec sniffer -- grep -c geheim-4711 /tmp/plain.txt
```

```
6
```

Das Token steht sechs Zeilen lang im Klartext im Mitschnitt. Jetzt derselbe Versuch im Namespace mit Label:

```bash
IP=$(kubectl -n mtls-demo get pod server -o jsonpath='{.status.podIP}')
kubectl exec sniffer -- sh -c \
  "timeout 12 tcpdump -i any -nn -A -l 'host $IP or port 15008' 2>/dev/null > /tmp/mtls.txt" &
sleep 3
for i in 1 2 3; do
  kubectl -n mtls-demo exec client -- curl -s -o /dev/null \
    -H "Authorization: Bearer geheim-4711" http://$IP/
done
wait
kubectl exec sniffer -- grep -c geheim-4711 /tmp/mtls.txt
kubectl exec sniffer -- grep -c '\.15008' /tmp/mtls.txt
```

Bei meinem Test kam hier `0` (kein Token mehr) und danach `88` (Pakete auf Port 15008). Die genaue Zahl der Pakete schwankt. Das Ergebnis ist trotzdem eindeutig: Der Client spricht den Server nicht mehr direkt auf Port 80 an, sondern über Port 15008 (HBONE), und im Mitschnitt ist kein Token mehr lesbar. `grep -c` gibt bei `0` Treffern den Exit-Code 1 zurück, daher meldet `kubectl exec` dazu „command terminated with exit code 1". Das ist kein Fehler.

## 10. Aufräumen

```bash
kind delete cluster --name ztunnel --kubeconfig "$KUBECONFIG"
cd .. && rm -r ztunnel-test
```

## Was du hier gesehen hast

- Dieselben Pods, dieselbe Anfrage: Nur das Namespace-Label hat den Unterschied gemacht.
- Ztunnel läuft als ein Pod pro Node und übernimmt das mTLS für die Pods. Die Anwendung merkt davon nichts.
- Nicht gezeigt: dass im Zertifikat die Identität des Pods steht.
- Regeln, wer mit wem sprechen darf, laufen bei diesem Feature (Cilium 1.20.5, Beta) weiter über NetworkPolicies oder CiliumNetworkPolicies und beziehen das Zertifikat nicht ein. Bei einem eigenen Test auf kind (Server erlaubt nur den Pod `client`, ein zweiter Pod `intruder` wird abgewiesen) blockierte eine Regel auf Port 80 im aktivierten Namespace alle Pods. Eine Regel auf Port 15008 ließ nur `client` durch. Der Grund: Der Traffic zwischen aktivierten Pods läuft über den HBONE-Port 15008. Ein Feld für die SPIFFE-Identität gibt es im Schema der CiliumNetworkPolicy 1.20.5 nicht.
