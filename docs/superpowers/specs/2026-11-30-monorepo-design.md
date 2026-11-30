# Monorepo `blog-app` – Design

## Ziel und Warum
Frontend und Backend der Blog-App liegen heute in zwei GitHub-Repositories
(`milestone-blog-app`, `MyBlogApi`). Für die Bewerbungsmappe soll es **ein**
Repository `blog-app` geben, mit den Ordnern `frontend/` und `backend/` –
ein Link zeigt das ganze Projekt.

## Ziele
- Neues öffentliches Repository `MuzafferKocak/blog-app` mit `frontend/` und `backend/`.
- **Kompletter Commit-Verlauf beider Repositories bleibt erhalten** (74 + 87 Commits),
  Dateihistorie bleibt mit `git log --follow` verfolgbar.
- README im Hauptordner: kurze Projektvorstellung, Live-Links, Aufbau.
- Live-Adressen bleiben gleich (gleiche Vercel-Projekte, nur neu verbunden).
- Lokaler Ordner heißt am Ende `D:\Blog-App`.

## Nicht-Ziele
- Keine Code-Änderungen an der App.
- Alte Repositories werden **nicht gelöscht**, nur archiviert.
- Kein gemeinsames `package.json`/Workspace-Setup – beide Teile bleiben eigenständig.

## Gewählter Weg (Ansatz A)
| Ansatz | Vorteil | Nachteil |
|---|---|---|
| **A: Verschieben + Zusammenführen** (gewählt) | Dateihistorie über den Umzug hinweg verfolgbar | je ein zusätzlicher „Verschieben“-Commit |
| B: `git subtree add` | etwas kürzer | Dateihistorie reißt am Ordnerwechsel ab |

## Ablauf
1. **Ausgangslage prüfen:** beide Repositories auf `main`, aktuell, nichts Uncommittetes.
2. **Im Scratchpad (nicht im echten Ordner):** beide Repositories frisch klonen,
   jeweils alles in `frontend/` bzw. `backend/` verschieben und committen.
3. **Neues Repository bauen:** beide Verläufe mit `--allow-unrelated-histories` zusammenführen,
   README im Hauptordner ergänzen.
4. **Prüfen:** Der Inhalt von `frontend/` bzw. `backend/` muss exakt dem heutigen `main`
   der alten Repositories entsprechen (Vergleich per Git-Baum-Prüfsumme). Commit-Anzahl prüfen.
5. **Nachfrage beim Nutzer** → Repository `blog-app` auf GitHub anlegen und pushen.
6. **Lokal umstellen:** `.git`-Ordner von `frontend/` und `backend/` in einen Backup-Ordner
   verschieben, `D:\Block-App` wird das neue Repository (Dateien bleiben liegen,
   `node_modules` und `.env` bleiben). `git status` muss sauber sein.
7. **Vercel (Nutzer, mit Anleitung):** beide Projekte auf `blog-app` umstellen,
   Root Directory `frontend` bzw. `backend`. Danach Live-Seite testen.
8. **Alte Repositories (nach Nachfrage):** Hinweis auf `blog-app` ins README, dann archivieren.
   Links in den READMEs auf das neue Repository anpassen.
9. **Ordner umbenennen (Nutzer, am Schluss):** Server stoppen, VS Code schließen,
   `D:\Block-App` → `D:\Blog-App`, VS Code dort öffnen. Vorher kopiere ich meine Notizen
   an den neuen Ort.

## Risiken
- Vercel baut nach dem Umstellen bei jedem Push auf `main` beide Projekte – das ist ok.
- Bis Schritt 7 erledigt ist, deployen Pushes ins neue Repository nichts; die Live-Seiten
  laufen in der Zeit unverändert weiter.
- Backup der alten `.git`-Ordner bleibt liegen, bis alles läuft.

## Dem Umsetzer überlassen
Wortlaut der README im Hauptordner, Commit-Nachrichten.
