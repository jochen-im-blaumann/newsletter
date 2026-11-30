# Der kubectl-Adventskalender: explain, diff, events, wait

Getestet gegen Kubernetes 1.37.0 (kind, lokal) mit kubectl 1.36.1.

Vier Türchen, vier eingebaute kubectl-Befehle. Du brauchst keine Plugins.

## Voraussetzungen

- Docker
- [`kind`](https://kind.sigs.k8s.io/)
- `kubectl` ab Version 1.31

## Vorbereitung

```bash
kind create cluster --name advent --image kindest/node:v1.37.0 \
  --kubeconfig ~/.kube/config.advent
export KUBECONFIG=~/.kube/config.advent
kubectl wait --for=condition=Ready node --all --timeout=120s
```

Die eigene Kubeconfig-Datei sorgt dafür, dass deine `~/.kube/config` unangetastet bleibt.

Dann die App ausrollen, ein Deployment mit zwei Replicas:

```bash
kubectl apply -f 01-shop.yaml
kubectl rollout status deployment/shop --timeout=120s
```

---

## Türchen 1: kubectl explain

Die Beschreibung zu einem Feld:

```bash
kubectl explain deployment.spec.strategy
```

Alle Unterfelder als Baum:

```bash
kubectl explain deployment.spec.strategy --recursive
```

Du weißt nur noch ungefähr, wie das Feld hieß? Durchsuche den Baum:

```bash
kubectl explain pod.spec --recursive | grep -i grace
```

Und lass es dir erklären:

```bash
kubectl explain pod.spec.terminationGracePeriodSeconds
```

**Aufgabe:** Wo stellst du ein, wie viele Pods bei einem Update gleichzeitig fehlen dürfen, und was ist der Standardwert?

---

## Türchen 2: kubectl diff

Direkt nach dem Ausrollen gibt es keinen Unterschied. Es erscheint keine Ausgabe, der Exit-Code ist 0:

```bash
kubectl diff -f 01-shop.yaml; echo "Exit-Code: $?"
```

Jetzt ändert jemand von Hand etwas am Cluster:

```bash
kubectl scale deployment shop --replicas=5
kubectl diff -f 01-shop.yaml; echo "Exit-Code: $?"
```

Du siehst unter anderem:

```bash
-  replicas: 5
+  replicas: 2
```

`-` ist der Stand im Cluster, `+` der Stand nach `kubectl apply`. Der Exit-Code ist 1. Prüf nach, dass `diff` nichts geändert hat (es sind noch 5):

```bash
kubectl get deployment shop -o jsonpath='{.spec.replicas}{"\n"}'
```

Zurück auf den Stand der Datei:

```bash
kubectl apply -f 01-shop.yaml
```

Du kannst eine Änderung auch prüfen, ohne die Datei anzufassen:

```bash
sed 's/nginx:1.29-alpine/nginx:1.28-alpine/' 01-shop.yaml | kubectl diff -f -
```

Hinweis für echte Cluster: `diff` fragt den API-Server mit einem Probelauf (Dry Run). Dafür brauchst du die Rechte, das Objekt auch zu ändern.

---

## Türchen 3: kubectl events

Ein Pod mit einem Image, das es nicht gibt:

```bash
kubectl apply -f 02-kaputt.yaml
sleep 30
kubectl events --for pod/wichtel
```

Nur die Warnungen:

```bash
kubectl events --for pod/wichtel --types=Warning
```

Alle Warnungen im ganzen Cluster:

```bash
kubectl events -A --types=Warning
```

In einem frischen Cluster stehen dort auch ein paar Meldungen vom Hochfahren, etwa `FailedScheduling`, solange der Node noch nicht bereit war.

Events werden standardmäßig nur eine Stunde aufgehoben. Mit `--watch` siehst du neue Meldungen live (Ende mit `Strg+C`).

---

## Türchen 4: kubectl wait

Der Pod `wichtel` wird nie fertig. `wait` endet nach der angegebenen Zeit mit einem Fehler:

```bash
kubectl wait --for=condition=Ready pod/wichtel --timeout=20s
```

```bash
error: timed out waiting for the condition on pods/wichtel
```

Repariere das Image und warte erneut:

```bash
kubectl set image pod/wichtel wichtel=nginx:1.29-alpine
kubectl wait --for=condition=Ready pod/wichtel --timeout=90s
```

Warten, bis etwas weg ist:

```bash
kubectl delete pod wichtel --wait=false
kubectl wait --for=delete pod/wichtel --timeout=60s
```

Warten, bis etwas da ist. Die ConfigMap wird hier im Hintergrund nach 10 Sekunden angelegt:

```bash
(sleep 10; kubectl create configmap geschenk --from-literal=inhalt=lebkuchen) &
kubectl wait --for=create configmap/geschenk --timeout=60s
```

### Die Falle

Stell das laufende Deployment auf ein kaputtes Image um und warte auf `Available`:

```bash
kubectl set image deployment/shop shop=nginx:gibt-es-nicht
kubectl wait --for=condition=Available deployment/shop --timeout=30s
```

```bash
deployment.apps/shop condition met
```

Der Befehl meldet Erfolg, obwohl das Update hängt:

```bash
kubectl get pods
kubectl rollout status deployment/shop --timeout=20s
```

```bash
Waiting for deployment "shop" rollout to finish: 1 out of 2 new replicas have been updated...
error: timed out waiting for the condition
```

`Available` heißt nur, dass genug Pods laufen, und das tun noch die alten. Für Updates nimmst du `rollout status`.

Zurück zum funktionierenden Stand:

```bash
kubectl apply -f 01-shop.yaml
kubectl rollout status deployment/shop --timeout=60s
```

---

## Lösung zur Aufgabe aus Türchen 1

```bash
kubectl explain deployment.spec.strategy.rollingUpdate.maxUnavailable
```

Das Feld heißt `maxUnavailable`, der Standardwert ist `25%`.

---

## Aufräumen

```bash
kind delete cluster --name advent --kubeconfig ~/.kube/config.advent
unset KUBECONFIG
```
