## Häufige Fragen

**Brauche ich den Agent, um meinen Vault zu nutzen?**
Nein. Alles sind normale Markdown-Dateien. Ohne Agent funktioniert der Vault wie vorher; du verlierst nur die Oberfläche und die automatischen Übersichten.

**Ändert der Agent bestehende Notizen?**
Er löscht und benennt nie etwas um. Geändert werden nur Felder, die du in der Oberfläche bewusst setzt (z.B. Status eines Tasks oder Plandatum eines Meilensteins), und die generierten Notizen in `Planer/`.

**Läuft der Agent im Netzwerk oder in der Cloud?**
Nein. Die Oberfläche ist nur unter `127.0.0.1` auf deinem eigenen Rechner erreichbar. Es gibt kein Konto und keine Telemetrie.

**Funktioniert das mit Obsidian Sync, iCloud oder OneDrive?**
Ja, der Agent liest nur die Dateien im Vault-Ordner. Auf dem Mac braucht der Hintergrund-Sync für iCloud-Ordner den Festplattenvollzugriff (siehe unten).

**Kann ich mehrere Vaults verwalten?**
Eine Installation verwaltet einen Vault. Für einen zweiten Vault den Programmordner kopieren, in `config.json` einen anderen `vault_path` und `port` eintragen und `app.py` aus dieser Kopie starten.

**Kann das Team gemeinsam damit arbeiten?**
Der Vault kann geteilt werden (z.B. über Obsidian Sync oder ein Git-Repository); jede Person betreibt ihren eigenen Agent darauf. Die Oberfläche selbst ist bewusst nicht im Netzwerk erreichbar.

**Warum sind die Felder im Frontmatter deutsch, obwohl ich Englisch eingestellt habe?**
Damit ein Vault zwischen Sprachen austauschbar bleibt und Dataview-Abfragen überall funktionieren. Die Oberfläche zeigt die Werte übersetzt an.

**Ich habe die Sprache gewechselt, aber die Ordner heissen noch gleich.**
Das ist Absicht. Ordnernamen werden bei der ersten Einrichtung festgelegt, damit Links und Verweise nicht brechen. Bei Bedarf in `config.json` und im Vault von Hand umbenennen.

**Kann ich die Prüfpunkte der HERMES-Meilensteine anpassen?**
Ja. Für ein einzelnes Projekt direkt in der Meilenstein-Notiz. Für alle künftigen Projekte die Vorlage `_Vorlagen/Vorlage_Meilenstein.md` anpassen; die Prüfpunkte selbst stehen in `pm_daten.py`.

**Brauche ich Dataview?**
Für die Oberfläche nicht. Dataview zeigt die Tabellen in Projektübersicht, PI-Notiz und Inspect & Adapt innerhalb von Obsidian an.

---

## Fehlerbehebung

| Problem | Ursache und Lösung |
|---|---|
| `127.0.0.1:5055` lädt nicht | Agent läuft nicht. Windows: Startmenü > *Obsidian-Agent*. macOS: App öffnen. Protokoll prüfen: Windows `%LOCALAPPDATA%\obsidian-agent\gui.log`, macOS `~/Library/Logs/obsidian-agent/gui.log` |
| Windows: „Der Computer wurde durch Windows geschützt“ | Installer ist nicht signiert: *Weitere Informationen* > *Trotzdem ausführen* |
| macOS: Paket „kann nicht geöffnet werden“ | Rechtsklick > *Öffnen* oder *Systemeinstellungen > Datenschutz & Sicherheit > Dennoch öffnen* |
| Python wurde nicht gefunden | Windows: Python 3.10+ von python.org mit *Add python.exe to PATH* installieren, Installer erneut starten. macOS: Python 3.9+ installieren, App öffnen |
| „Installation von Flask fehlgeschlagen“ | Internetverbindung oder Proxy prüfen. Mit Proxy: `set HTTPS_PROXY=http://proxy:8080` (Windows) bzw. `export HTTPS_PROXY=…` und Einrichtung erneut starten |
| „Vault-Ordner nicht gefunden“ | *Einstellungen* > Pfad korrigieren. Laufwerk verbunden? Ordner umbenannt? |
| macOS: Tages-Sync läuft nicht | Festplattenvollzugriff für die Python-Datei aus `~/Library/Application Support/Obsidian-Agent/.venv/bin/python` (realer Pfad wird bei der Einrichtung angezeigt) |
| Windows: Tages-Sync läuft nicht | *Aufgabenplanung* öffnen, Aufgabe *Obsidian-Agent Tages-Sync* prüfen. Firmenrichtlinien verbieten evtl. eigene Aufgaben; dann startet der Agent über den Autostart-Ordner und synchronisiert, solange die Oberfläche läuft |
| Port 5055 belegt | `port` in `config.json` ändern, Einrichtung erneut ausführen |
| Task erscheint nicht | Dateiname beginnt mit `Task_` oder Frontmatter enthält `typ: task`? Datum gültig? *Jetzt aktualisieren* klicken |
| `#entscheid` erscheint nicht | Tag steht in einem Code-Block oder in Backticks? Zeile enthält nach dem Tag Text? Sync ausgeführt? |
| Phase stimmt nicht | Die Phase ergibt sich aus dem ersten offenen **Kern**-Meilenstein. Status `erreicht`, `freigegeben` oder `entfallen` setzen |
| Dataview-Tabellen leer | Community-Plugin Dataview installieren und aktivieren |
| Datenbank defekt | Agent beenden, `planer.db` löschen, starten. Sie wird aus dem Vault neu aufgebaut (nur die Tageshistorie geht verloren) |

Weiterhin ein Problem? Issue eröffnen mit Betriebssystem, Version, Schritten und dem Protokollauszug.
