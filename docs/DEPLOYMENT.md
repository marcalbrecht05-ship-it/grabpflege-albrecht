# Deployment

Diese Seite läuft als Docker-Container auf einem Hostinger-VPS, hinter dem
dort bereits laufenden Traefik-Reverse-Proxy (SSL, Domain-Routing). Seit dem
Workflow [`.github/workflows/deploy.yml`](../.github/workflows/deploy.yml)
geschieht das Deployment automatisch.

## Wie es funktioniert

Bei jedem Push auf `main` (und auch manuell auslösbar, siehe unten):

1. GitHub Actions verbindet sich per SSH mit dem VPS.
2. Das aktuell laufende Image wird als `grabpflege-albrecht-web:previous`
   gesichert (Sicherheitsnetz für den Rollback).
3. Der genaue Commit, der den Workflow ausgelöst hat, wird in ein temporäres
   Verzeichnis auf dem Server geklont.
4. Daraus wird ein neues Docker-Image gebaut. **Schlägt der Build fehl, bricht
   der Workflow sofort ab, die laufende Seite bleibt unverändert online.**
5. Der Container wird mit dem neuen Image neu gestartet
   (`docker compose up -d --force-recreate --no-build`).
6. Nach 20 Sekunden prüft der Workflow, ob `https://grabpflege-albrecht.de`
   antwortet. **Antwortet die Seite nicht (HTTP-Fehler oder Timeout), wird
   automatisch auf das vorherige Image zurückgerollt** und der Workflow endet
   rot (fehlgeschlagen), damit das sofort auffällt.
7. Das temporäre Klon-Verzeichnis wird gelöscht und nicht mehr benötigte,
   unbenannte (dangling) Docker-Images werden aufgeräumt. Fest benannte Images
   wie `:previous` oder `:backup-september` werden dabei nie angefasst.

Nichts an der bestehenden Server-Struktur (`/docker/grabpflege-albrecht` mit
`docker-compose.yml`, `Dockerfile`, `.env`) wird dabei verändert, der Workflow
nutzt sie nur.

## Manuell auslösen

Ohne einen neuen Commit zu pushen:

1. Auf GitHub zum Repository gehen → Tab **"Actions"**.
2. Links den Workflow **"Deploy to Hostinger VPS"** auswählen.
3. Rechts auf **"Run workflow"** klicken → Branch `main` bestätigen → **"Run workflow"**.

## Zurückrollen

Ein fehlgeschlagener Deploy rollt sich, wie oben beschrieben, automatisch
selbst zurück. Willst du stattdessen **manuell** auf eine ältere Version
zurück (z. B. weil ein bereits "erfolgreicher" Deploy sich im Nachhinein als
fehlerhaft herausstellt):

1. Per SSH oder Hostinger-Webterminal auf den Server.
2. Prüfen, welche Image-Tags es gibt: `docker images | grep grabpflege-albrecht-web`
3. Gewünschtes Image auf `:latest` umtaggen, z. B.:
   ```bash
   docker tag grabpflege-albrecht-web:previous grabpflege-albrecht-web:latest
   ```
4. Container neu starten:
   ```bash
   cd /docker/grabpflege-albrecht && docker compose up -d --force-recreate --no-build
   ```

## Secrets

Der Workflow braucht drei GitHub-Repository-Secrets (Settings → Secrets and
variables → Actions):

| Secret | Inhalt |
|---|---|
| `VPS_HOST` | IP-Adresse oder Hostname des Servers |
| `VPS_USER` | SSH-Benutzer (`root`) |
| `VPS_SSH_KEY` | Privater SSH-Schlüssel (`~/.ssh/grabpflege_deploy`), nur für dieses Deployment |

Der zugehörige öffentliche Schlüssel muss in `/root/.ssh/authorized_keys` auf
dem Server eingetragen sein.
