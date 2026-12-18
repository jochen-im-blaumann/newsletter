# Headlamp: Weboberfläche für Kubernetes ausprobieren und absichern

Du installierst Headlamp, den Nachfolger des Kubernetes Dashboards, auf einem lokalen kind-Cluster. Du meldest dich mit zwei verschiedenen Tokens an, suchst einen Fehler in einem kleinen Shop, behebst ihn und prüfst, was die Oberfläche je nach Rechten zeigt. Am Ende prüfst du die Sicherheitseinstellungen des Charts.

Getestet mit kind 0.33, Kubernetes 1.37.0, Headlamp 0.46.0 (Helm-Chart 0.46.0) und Helm 3.17.

Dir fehlen `kind`, `kubectl` und `helm`? Dann installiere sie zuerst. Du brauchst außerdem einen Browser auf demselben Rechner.

## Vorbereitung

Die Übung nutzt eine eigene Kubeconfig. Deine Datei in `~/.kube` bleibt unverändert.

```bash
mkdir -p ~/headlamp-uebung && cd ~/headlamp-uebung
export KUBECONFIG=$PWD/kubeconfig
kind create cluster --name headlamp --kubeconfig $KUBECONFIG
kubectl wait --for=condition=Ready node --all --timeout=180s
```

Ein kleiner Shop, in dem zwei Dinge kaputt sind:

```bash
kubectl create namespace shop
kubectl -n shop create deployment web --image=nginx:1.29 --replicas=3
kubectl -n shop create deployment cache --image=redis:8
kubectl -n shop create deployment api --image=nginx:gibt-es-nicht
kubectl -n shop create deployment worker --image=busybox:1.37 -- sh -c 'echo "Starte Worker"; echo "Verbinde mit Datenbank ..."; if [ -z "$DB_HOST" ]; then echo "FEHLER: DB_HOST ist nicht gesetzt"; exit 1; fi; echo "Verbunden"; sleep 3600'
```

Die Datei `headlamp-values.yaml` aus diesem Ordner brauchst du im nächsten Schritt. Lade sie herunter oder kopiere den Ordner.

## 1. Headlamp installieren, erst mit den Standardwerten

```bash
helm repo add headlamp https://kubernetes-sigs.github.io/headlamp/
helm repo update
helm install headlamp headlamp/headlamp --namespace headlamp --create-namespace --wait --timeout 4m
```

Zwei Dinge sind bei den Standardwerten auffällig. Erstens: Das Chart legt eine Bindung an `cluster-admin` für das Service-Konto von Headlamp an.

```bash
kubectl get clusterrolebinding | grep headlamp
```

Du siehst `headlamp-admin` mit der Rolle `ClusterRole/cluster-admin`.

Zweitens: Der Pod erfüllt die Pod-Sicherheitsstufe `restricted` nicht. Das prüfst du, ohne etwas zu ändern (Trockenlauf):

```bash
kubectl label --dry-run=server --overwrite ns headlamp pod-security.kubernetes.io/enforce=restricted
```

Die Warnung nennt `allowPrivilegeEscalation != false`, `unrestricted capabilities` und `seccompProfile`.

## 2. Mit den abgesicherten Werten installieren

```bash
helm upgrade headlamp headlamp/headlamp --namespace headlamp -f headlamp-values.yaml --wait --timeout 4m
until [ "$(kubectl -n headlamp get pods --no-headers | wc -l)" -eq 1 ]; do sleep 3; done
kubectl get clusterrolebinding | grep -c headlamp
kubectl label --dry-run=server --overwrite ns headlamp pod-security.kubernetes.io/enforce=restricted
```

Die Schleife wartet, bis der alte Pod weg ist (das dauert bis zu 30 Sekunden). Ohne sie nennt die Warnung noch den alten Pod. Danach ist die Bindung weg (`0`), und der Trockenlauf läuft ohne Warnung durch.

## 3. Zwei Zugänge anlegen und anmelden

Ein Admin und ein Nutzer, der nur lesen darf:

```bash
kubectl create serviceaccount admin-user -n default
kubectl create clusterrolebinding admin-user --clusterrole=cluster-admin --serviceaccount=default:admin-user
kubectl create serviceaccount viewer -n default
kubectl create clusterrolebinding viewer --clusterrole=view --serviceaccount=default:viewer
```

Headlamp erreichst du über einen Port-Forward. Lass diesen Befehl in einem eigenen Terminal laufen:

```bash
kubectl -n headlamp port-forward svc/headlamp 8080:80
```

Öffne <http://localhost:8080>, wähle den Cluster `main` und füge einen Token ein. Den Admin-Token holst du mit:

```bash
kubectl -n default create token admin-user
```

Der Token gilt eine Stunde. Mit `--duration=24h` verlängerst du ihn.

## 4. Umsehen und den Fehler finden

1. **Workloads → Pods**, Filter auf den Namespace `shop`: `api` steht auf `ImagePullBackOff`, `worker` auf `CrashLoopBackOff` oder `Error`.
2. Klicke auf den Pod `worker`, dann auf **Show Logs** (Symbol mit den Textzeilen). Dort steht `FEHLER: DB_HOST ist nicht gesetzt`.
3. Vergleiche mit der Kommandozeile: `kubectl -n shop logs deploy/worker` zeigt alle drei Zeilen. In meinem Test zeigte die Oberfläche bei diesem sofort abstürzenden Pod nur die letzte Zeile.
4. Öffne den Pod `api` und lies unten die Events: Dort steht, dass das Image `nginx:gibt-es-nicht` nicht gefunden wird.
5. **Map** im linken Menü, Namespace `shop`: Die beiden kaputten Deployments `api` und `worker` tragen ein Ausrufezeichen.

## 5. Beheben und zuschauen

```bash
kubectl -n shop set env deployment/worker DB_HOST=db
```

Lass die Pod-Liste in Headlamp offen. Der neue `worker`-Pod erscheint und wird `Running`, ohne dass du die Seite neu lädst.

## 6. Shell, Skalieren, Löschen (als Admin)

- **Shell:** Öffne einen `web`-Pod und klicke auf **Terminal / Exec**. Tippe `hostname`, die Antwort ist der Pod-Name. Das entspricht `kubectl exec -it <pod> -- sh`.
- **Skalieren:** Öffne das Deployment `web`, klicke auf **Scale**, stelle mit `+` fünf Replicas ein und klicke auf **Apply**. Unten erscheint „Scaling web…“ mit einem **Cancel**-Knopf. Nach wenigen Sekunden steht dort „Scaled web“. Prüfe: `kubectl -n shop get deploy web` zeigt 5/5.
- **Löschen:** Das Papierkorb-Symbol an einem Pod löscht ihn. Das Deployment startet sofort einen neuen.

Stelle `web` danach wieder auf drei Replicas: `kubectl -n shop scale deploy web --replicas=3`.

## 7. Mit dem Nur-Lese-Token anmelden

Melde dich ab (Symbol oben rechts) und mit diesem Token neu an:

```bash
kubectl -n default create token viewer
```

Was du jetzt siehst:

- Am Pod gibt es nur noch **Show Logs** und **View YAML**. Terminal, Bearbeiten und Löschen fehlen.
- **Nodes** zeigt „No data to be shown“.
- **Configuration → Secrets** zeigt „Error: No permissions“.

Die Oberfläche blendet nur aus, was die Rechte nicht erlauben. Die eigentliche Sperre sitzt in der Kubernetes-API. Das prüfst du in einem dritten Terminal gegen Headlamp, ohne Browser:

```bash
VT=$(kubectl -n default create token viewer)
POD=$(kubectl -n shop get pod -l app=web -o jsonpath='{.items[0].metadata.name}')
for p in api/v1/namespaces/shop/pods api/v1/namespaces/shop/secrets api/v1/nodes; do
  echo "$p: $(curl -s -o /dev/null -w '%{http_code}' -H "Authorization: Bearer $VT" localhost:8080/clusters/main/$p)"
done
echo "Pod löschen: $(curl -s -o /dev/null -w '%{http_code}' -X DELETE -H "Authorization: Bearer $VT" localhost:8080/clusters/main/api/v1/namespaces/shop/pods/$POD)"
echo "Ohne Token: $(curl -s -o /dev/null -w '%{http_code}' localhost:8080/clusters/main/api/v1/namespaces/shop/pods)"
echo "Falscher Token: $(curl -s -o /dev/null -w '%{http_code}' -H 'Authorization: Bearer abc' localhost:8080/clusters/main/api/v1/namespaces/shop/pods)"
```

Erwartet: Pods `200`, Secrets `403`, Nodes `403`, Pod löschen `403`, ohne Token `403`, falscher Token `401`.

## Aufräumen

Beende den Port-Forward mit `Ctrl-C`.

```bash
kind delete cluster --name headlamp --kubeconfig $KUBECONFIG
```

## Was nicht Teil dieser Übung ist

- Anmeldung über OIDC (Single Sign-on), wie sie das Projekt für Teams beschreibt.
- Betrieb hinter einem Ingress mit TLS.
- Die Desktop-App von Headlamp.
