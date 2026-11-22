Diese Seite führt Schritt für Schritt von den Voraussetzungen bis zur fertigen Konfiguration.

- [1. Voraussetzungen](#1-voraussetzungen)
- [2. Installation unter Windows](#2-installation-unter-windows)
- [3. Installation unter macOS](#3-installation-unter-macos)
- [4. Installation unter Linux oder aus dem Quellcode](#4-installation-unter-linux-oder-aus-dem-quellcode)
- [5. Erste Einrichtung](#5-erste-einrichtung)
- [6. Konfiguration](#6-konfiguration)
- [7. Obsidian vorbereiten](#7-obsidian-vorbereiten)
- [8. Update, Umzug und Deinstallation](#8-update-umzug-und-deinstallation)

---

## 1. Voraussetzungen

| Komponente | Version | Hinweis |
|---|---|---|
| Betriebssystem | Windows 10/11, macOS 11 oder neuer, Linux | 64 Bit |
| Python | 3.10+ unter Windows, 3.9+ unter macOS/Linux | Windows-Installer richtet Python bei Bedarf über `winget` ein |
| Obsidian | aktuelle Version | Der Agent funktioniert auch, wenn Obsidian geschlossen ist |
| Dataview | Community-Plugin | Empfohlen, für die Tabellen in Projektübersicht und PI-Notiz |
| Browser | beliebig | Oberfläche unter `http://127.0.0.1:5055` |
| Internet | nur bei der Installation | Für Python und Flask (`pip install`) |

Rechte: **Keine Administratorrechte nötig.** Alles wird im Benutzerprofil installiert.

---

## 2. Installation unter Windows

![Setup-Assistent](https://raw.githubusercontent.com/LUM-BitHawk/obsidian-Projektmanager/main/obsidian-agent-readme/docs/screenshots/Setup-Assistent_Vorschau.png)

1. `Obsidian-Agent-2.0.0-Windows.zip` herunterladen und entpacken (Rechtsklick > *Alle extrahieren*).
2. Optional die Prüfsumme kontrollieren:
   ```powershell
   Get-FileHash .\Obsidian-Agent-Setup-2.0.0.exe -Algorithm SHA256
   ```
   Der Wert muss mit `SHA256.txt` übereinstimmen.
3. `Obsidian-Agent-Setup-2.0.0.exe` starten. Erscheint *Der Computer wurde durch Windows geschützt*: **Weitere Informationen** > **Trotzdem ausführen** (der Installer ist nicht signiert).
4. Sprache wählen, Zielordner bestätigen (Standard `%LOCALAPPDATA%\Programs\Obsidian-Agent`).
5. Nach dem Kopieren richtet ein Konsolenfenster automatisch ein:
   - Python suchen, sonst `winget install Python.Python.3.12`
   - Python-Umgebung `.venv` anlegen und `pip install -r requirements.txt`
   - Ordner des Obsidian-Vaults im Dialog wählen
   - Aufgabe **Obsidian-Agent Weboberflaeche**: startet die Oberfläche bei jeder Anmeldung im Hintergrund
   - Aufgabe **Obsidian-Agent Tages-Sync**: täglich 04:00, verpasste Läufe werden nachgeholt
   - Browser öffnen
6. Später öffnen über Startmenü oder Desktop-Verknüpfung **Obsidian-Agent**.

Ohne Installer (manuell):
```powershell
cd C:\Pfad\obsidian-agent
powershell -ExecutionPolicy Bypass -File windows\install.ps1 -Sprache de
```

Protokoll: `%LOCALAPPDATA%\obsidian-agent\gui.log`

---

## 3. Installation unter macOS

1. `Obsidian-Agent-2.0.0.pkg` per **Rechtsklick > Öffnen** starten (nicht notarisiert). Unter neueren macOS-Versionen: *Systemeinstellungen > Datenschutz & Sicherheit > Dennoch öffnen*.
2. Den Schritten folgen. Die App landet unter `/Programme/Obsidian-Agent.app`.
3. Am Ende fragt ein Dialog nach dem Vault. Die Sprache folgt der Systemsprache.
4. Fehlt Python 3.9+, erscheint ein Hinweis. Python von python.org installieren und die App **Obsidian-Agent** öffnen; die Einrichtung läuft dann im Terminal.

Was dabei passiert:

| Schritt | Ort |
|---|---|
| Programmdateien und `.venv` | `~/Library/Application Support/Obsidian-Agent` |
| Oberfläche beim Anmelden | `~/Library/LaunchAgents/ch.obsidian-agent.gui.plist` |
| Täglicher Sync 04:00 | `~/Library/LaunchAgents/ch.obsidian-agent.sync.plist` |
| Protokolle | `~/Library/Logs/obsidian-agent/` |

**Festplattenvollzugriff:** Liegt der Vault in *Dokumente*, *Schreibtisch* oder *iCloud Drive*, blockiert macOS den Hintergrund-Sync. Die Einrichtung zeigt die Python-Datei an, die du unter *Systemeinstellungen > Datenschutz & Sicherheit > Festplattenvollzugriff* hinzufügen musst.

Manuell ohne Paket:
```bash
cd obsidian-agent
./mac/install.command --sprache de
```

---

## 4. Installation unter Linux oder aus dem Quellcode

```bash
git clone https://github.com/LUM-BitHawk/obsidian-Projektmanager.git
cd obsidian-Projektmanager            # bzw. den entpackten Ordner obsidian-agent
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python agent.py sprache de      # de, en, fr, it, es, ro
.venv/bin/python app.py                   # öffnet http://127.0.0.1:5055
```
Oder kurz: `./start.sh`

Täglicher Sync per Cron (`crontab -e`):
```cron
0 4 * * * cd /pfad/obsidian-agent && .venv/bin/python agent.py sync --geplant
```

Als systemd-Benutzerdienst (`~/.config/systemd/user/obsidian-agent.service`):
```ini
[Unit]
Description=Obsidian-Agent

[Service]
WorkingDirectory=%h/obsidian-agent
Environment=OBSIDIAN_AGENT_NO_BROWSER=1
ExecStart=%h/obsidian-agent/.venv/bin/python app.py
Restart=on-failure

[Install]
WantedBy=default.target
```
```bash
systemctl --user enable --now obsidian-agent
```

---

## 5. Erste Einrichtung

1. Oberfläche öffnen: `http://127.0.0.1:5055`
2. **Einstellungen:** Sprache und Pfad zum Vault prüfen, *Speichern und einlesen*.
3. Der Agent legt im Vault an (Namen je nach Sprache):
   ```
   Projekte/   Tasks/   JourFixe/   Team/   Planer/   _Vorlagen/
   ```
4. **Projekte > Neues Projekt:** Name und Methode wählen, z.B. *HERMES klassisch*.
5. **HERMES:** Plandaten der Meilensteine setzen.
6. Optional **Team und Stakeholder** erfassen, damit Tasks Personen zugeordnet werden.

---

## 6. Konfiguration

Alle Einstellungen stehen in `config.json` im Programmordner. Die meisten lassen sich unter *Einstellungen* ändern.

| Schlüssel | Standard | Bedeutung |
|---|---|---|
| `vault_path` | `~/Documents/Obsidian` | Pfad zum Obsidian-Vault |
| `sprache` | `de` | `de`, `en`, `fr`, `it`, `es`, `ro` |
| `db_path` | `planer.db` | SQLite-Datenbank, relativ zum Programmordner oder absolut |
| `port` | `5055` | Port der Oberfläche (nur 127.0.0.1) |
| `sync_zeit` | `04:00` | Uhrzeit des täglichen Syncs |
| `demnaechst_tage` | `7` | Zeitraum für „Demnächst“ |
| `meilenstein_tage` | `14` | Vorschau der Meilensteine in Heute und Cockpit |
| `task_standard_ordner` | leer | Vorgewählter Unterordner für Tasks im Projekt |
| `projekt_ordner` | `Projekte` | leer = Projekte direkt im Vault-Root |
| `task_ordner`, `notiz_ordner`, `vorlagen_ordner`, `planer_ordner`, `team_ordner`, `jourfixe_ordner`, `safe_ordner` | je nach Sprache | Ordnernamen im Vault |
| `projekt_struktur` | je nach Sprache | Ordner je Projekt, Rolle → Name, z.B. `"steuerung": "03_Steuerung"` |
| `unterordner` | je nach Sprache | z.B. `"meilensteine": "Meilensteine"` |
| `obsidian_vault_name` | nicht gesetzt | Optional: Links als `obsidian://open?vault=<Name>&file=…` statt mit absolutem Pfad |

Beispiel:
```json
{
  "vault_path": "D:/Obsidian/PMO",
  "sprache": "de",
  "port": 5055,
  "sync_zeit": "05:30",
  "meilenstein_tage": 21,
  "projekt_struktur": {
    "auftrag": "01_Projektauftrag", "planung": "02_Planung", "steuerung": "03_Steuerung",
    "risiken": "04_Risiken_und_Entscheide", "meetings": "05_Meetings",
    "ergebnisse": "06_Ergebnisse", "stakeholder": "07_Stakeholder", "archiv": "99_Archiv"
  }
}
```

Nach einer Änderung von `port` oder `sync_zeit` die Einrichtung erneut ausführen (Windows: `windows\install.ps1`, macOS: `mac/install.command`), damit die geplanten Aufgaben angepasst werden.

> Die Ordnernamen werden bei der ersten Einrichtung aus der gewählten Sprache übernommen und bleiben danach fest. Ein Sprachwechsel ändert Oberfläche und neue Vorlagen, benennt aber keine bestehenden Ordner um.

---

## 7. Obsidian vorbereiten

1. *Einstellungen > Community-Plugins* aktivieren, **Dataview** installieren und aktivieren.
2. Optional: **Tasks**, **Templater**, **Kanban**.
3. Optional das Kern-Plugin *Vorlagen* auf den Ordner `_Vorlagen` zeigen lassen. Die Platzhalter `{{title}}` und `{{date}}` sind kompatibel.

---

## 8. Update, Umzug und Deinstallation

| Aktion | Windows | macOS |
|---|---|---|
| Update | Neue Setup-Datei darüber installieren | Neues Paket installieren, App einmal öffnen |
| Deinstallation | *Einstellungen > Apps > Obsidian-Agent* | `~/Library/Application Support/Obsidian-Agent/mac/uninstall.command`, danach App in den Papierkorb |
| Sicherung | `config.json` und `planer.db` landen automatisch in `obsidian-agent-backup_<Datum>` auf dem Desktop | gleich |

**Umzug auf einen anderen Rechner:** neu installieren und `config.json` sowie optional `planer.db` aus der Sicherung in den Programmordner kopieren. Die Datenbank ist optional, sie wird aus dem Vault neu aufgebaut; ohne sie geht nur die Tageshistorie verloren.

**Der Vault wird bei keiner dieser Aktionen verändert oder gelöscht.**
