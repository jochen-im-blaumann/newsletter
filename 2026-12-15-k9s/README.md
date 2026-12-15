# k9s: dein Cluster im Terminal

Getestet mit k9s 0.60.0, kind und Kubernetes 1.37.0.

Du brauchst: kind, kubectl, eine Bash.

## Installation

k9s läuft nur auf deinem Rechner. Im Cluster wird nichts installiert.

```bash
# macOS oder Linux mit Homebrew
brew install derailed/k9s/k9s

# Windows
winget install k9s
```

Linux ohne Homebrew (amd64):

```bash
curl -LO https://github.com/derailed/k9s/releases/download/v0.60.0/k9s_Linux_amd64.tar.gz
mkdir -p ~/.local/bin && tar -xzf k9s_Linux_amd64.tar.gz -C ~/.local/bin k9s
k9s version
```

## Vorbereitung

Die Übung nutzt eine eigene Kubeconfig. Deine Datei in `~/.kube` bleibt unverändert.

```bash
mkdir -p ~/k9s-uebung && cd ~/k9s-uebung
export KUBECONFIG=$PWD/kubeconfig
kind create cluster --name k9s --kubeconfig $KUBECONFIG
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

## 1. Umsehen

```bash
k9s -n shop
```

| Taste | Wirkung |
|---|---|
| Pfeiltasten | Zeile wählen |
| `/` | filtern, z. B. `/worker` und Enter |
| `esc` | zurück |
| `:` | Ansicht wechseln, z. B. `:deploy`, `:svc`, `:pods` |
| `0` | alle Namespaces |
| `?` | Hilfe zur aktuellen Ansicht |
| `:q` | k9s beenden |

## 2. Den Fehler finden

1. Gib `/worker` ein und drücke Enter.
2. Drücke `l`. Die Logs zeigen: `FEHLER: DB_HOST ist nicht gesetzt`.
3. Zurück mit `esc`. Mit `d` siehst du dasselbe wie mit `kubectl describe`.
4. Noch einmal `esc`, um den Filter zu löschen. Wähle den `api`-Pod und drücke `d`. Unten bei den Events steht, warum er nicht startet.

## 3. Beheben

Öffne in einem zweiten Terminal (dort wieder `export KUBECONFIG=~/k9s-uebung/kubeconfig`):

```bash
kubectl -n shop set env deployment/worker DB_HOST=db
```

In k9s kannst du zusehen: Der alte Pod verschwindet, der neue wird `Running`.


## 4. Shell, Skalieren, Löschen

1. `:pods`, dann `/web`, Enter, dann `s`: Du bist in einer Shell im Container. Mit `exit` geht es zurück.
2. `:deploy`, Zeile `web` wählen, dann `s`: In dieser Ansicht heißt `s` Skalieren. Stelle 5 Replicas ein.
3. `:pods`, einen `web`-Pod wählen, dann `Ctrl-D`: k9s fragt nach. Vorausgewählt ist `Cancel`.

## 5. Überblick

`:xray deploy` zeigt als Baum, welche Pods, Container und ServiceAccounts zu welchem Deployment gehören.

## 6. Nur gucken

Beende k9s und starte es schreibgeschützt:

```bash
k9s -n shop --readonly
```

Oben steht jetzt `[R]`. `Ctrl-D` und `s` tun nichts mehr, in der Hilfe (`?`) fehlen Löschen, Editieren und Shell.

Das ist ein Schutz vor Vertippern, keine Zugriffsrechte. Wer etwas darf, entscheidet weiterhin RBAC.

## Aufräumen

```bash
kind delete cluster --name k9s --kubeconfig $KUBECONFIG
unset KUBECONFIG
cd ~ && rm -rf ~/k9s-uebung
```
