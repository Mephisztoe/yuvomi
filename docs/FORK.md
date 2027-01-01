# Der Fork „nebulus“

Dieser Fork ist das Original [`ulsklyc/yuvomi`](https://github.com/ulsklyc/yuvomi) plus zwei kleine
Ergänzungen. Diese Datei gehört nur zum Fork.

| | |
|---|---|
| Arbeitsbranch | `nebulus` |
| Stand | v2.104.0 vom Original, zusammengeführt am 1.1.2027 |
| Image | `ghcr.io/mephisztoe/yuvomi-fork:<version>-ext` |
| Läuft auf | nebulus, `~/yuvomi` |

## Was der Fork ändert

**1. Freigegebene Erweiterungsmodule am Wandtablett.** Im Original sieht ein gekoppeltes Display nie
Erweiterungsmodule. Mit `DISPLAY_EXTENSION_MODULES=buecherei` in der `.env` darf es einzelne Module
**lesen**. Mehrere Ids werden mit Komma getrennt. Ohne die Variable verhält sich alles wie im Original.
Was das Tablett im Modul tun darf, entscheidet dessen Backend, bei der Bücherei mit
`ALLOW_DISPLAY_EXTEND`.

**2. Image-Build in GitHub Actions.** Vite/Rolldown stürzt auf der alten CPU von nebulus mit „Illegal
instruction“ ab. Nur der Build ist betroffen, nicht der Betrieb.

| Datei | Inhalt |
|---|---|
| `server/display-scopes.js` | Liest die Variable, erlaubt das Lesen der Moduldateien |
| `server/authorize/catalog.ts` | Gibt dem Display `read` auf die freigegebenen Module |
| `public/shell/router/nav-items.ts` | Zeigt die Module in der Leiste des Displays |
| `public/shell/router/render-page.ts` | Unterdrückt dort das Band „nur lesen“ |
| `test/fork/display-extension-modules.test.js` | Tests für den Server-Teil |
| `.github/workflows/fork-image.yml` | Baut das Image bei jedem Push auf `nebulus` |
| `docs/FORK.md` | Diese Datei |

Änderungen an Dateien des Originals sind mit `Fork:` oder `FORK-ERWEITERUNG` kommentiert.

## Auf eine neue Version aktualisieren

Im Beispiel v2.110.0. Vorher die Release-Notes lesen. Verfolgt werden Releases, nicht `main`.

### 1. Zusammenführen

```bash
git switch nebulus && git pull --ff-only
git remote add upstream https://github.com/ulsklyc/yuvomi.git   # nur beim ersten Mal
git fetch upstream tag v2.110.0 --no-tags
git switch -c update-2.110.0
git merge v2.110.0
git diff --stat v2.110.0          # erwartet: nur die sieben Dateien oben
```

Merge statt Rebase, damit kein Force-Push nötig wird. Hat das Original eine der vier Codedateien
verschoben, müssen die Fork-Zeilen mit umziehen. Mit `git diff v2.104.0 f5f8d54e1` lassen sie sich ansehen.

Unter Windows vor dem Auschecken `git config core.autocrlf false` und `git config core.eol lf`
setzen, sonst landen die Dateien mit CRLF auf der Platte.

### 2. Testen

```bash
npm ci
npm run build
node --test test/fork/display-extension-modules.test.js
npm run test:display-account
npm run test:extension-permissions
npm run test:module-readonly-ui
```

Der Fork-Test prüft **nicht** die beiden Dateien unter `public/`. Deshalb zusätzlich im Browser mit
einem gekoppelten Display: Mit der Variable ist „Bücherei“ sichtbar, die Seite öffnet ohne Band „nur
lesen“. Ohne die Variable fehlt der Eintrag.

Bekannt und unkritisch (Stand 2.104.0): `test:layer-boundary` scheitert unter Windows an Backslashes in
Pfaden. `npm run typecheck` meldet fehlende Typangaben in den Fork-Dateien.

### 3. Image bauen

```bash
git switch nebulus
git merge --ff-only update-2.110.0
git push origin nebulus
```

- Keine Tags pushen. Ein `v*`-Tag würde den Veröffentlichungs-Workflow des Originals auslösen.
- Jeder Push auf `nebulus` baut neu und überschreibt das Tag der aktuellen Version, auch bei reinen
  Änderungen an der Dokumentation.

### 4. Generalprobe auf nebulus

Eine Kopie des neuesten Backups aus `~/yuvomi/backups` mit dem neuen Image starten, mit
`network_mode: none`, `BACKUP_ENABLED=false` und Kopien der Ordner `documents` und `modules`. Ohne
Netzwerk kann die Kopie nichts mit Nextcloud oder der Bücherei abgleichen. Der Modulordner muss
beschreibbar sein, sonst beendet sich der Container beim Start.

### 5. Backup und Umstellung

Nicht während des nächtlichen Backups, es beginnt um 3:30 **UTC**.

```bash
docker pull ghcr.io/mephisztoe/yuvomi-fork:2.110.0-ext
cd ~/yuvomi
docker compose stop
(umask 077; tar -C ~ -czf ~/yuvomi-vor-2.110.0.tgz yuvomi)
tar -tzf ~/yuvomi-vor-2.110.0.tgz | grep -E 'yuvomi\.db$|\.env$|docker-compose'
# In docker-compose.yml nur das Image-Tag ändern
docker compose up -d --no-build
docker compose logs -f
```

- Das Archiv enthält die `.env` mit Zugangsdaten. Die Datenbank ist verschlüsselt und ohne den
  Schlüssel aus der `.env` wertlos.
- Meldet `docker pull` „denied“, ist eine alte Anmeldung gespeichert. Das Image ist öffentlich,
  `docker logout ghcr.io` genügt.

### 6. Rückweg

Migrationen gehen nur vorwärts, das alte Image allein reicht also nicht:

```bash
cd ~/yuvomi && docker compose down
cd ~ && mv yuvomi yuvomi-fehlgeschlagen
tar -C ~ -xzf ~/yuvomi-vor-2.110.0.tgz
cd yuvomi && docker compose up -d --no-build
```

Alles seit dem Backup Eingetragene geht dabei verloren.
