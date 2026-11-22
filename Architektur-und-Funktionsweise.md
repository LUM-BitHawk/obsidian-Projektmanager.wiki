Wie Komponenten, Datenflüsse und Schnittstellen ineinandergreifen.

- [Überblick](#überblick)
- [Komponenten](#komponenten)
- [Datenfluss: Sync](#datenfluss-sync)
- [Datenfluss: Aktion in der Oberfläche](#datenfluss-aktion-in-der-oberfläche)
- [Datenmodell im Vault](#datenmodell-im-vault)
- [Datenbank](#datenbank)
- [HTTP-Schnittstellen](#http-schnittstellen)
- [Python-API](#python-api)
- [HERMES- und SAFe-Logik](#hermes--und-safe-logik)
- [Mehrsprachigkeit](#mehrsprachigkeit)
- [Zeitsteuerung](#zeitsteuerung)
- [Sicherheit](#sicherheit)
- [Installer und Pakete](#installer-und-pakete)

---

## Überblick

```mermaid
flowchart LR
    subgraph Rechner["Dein Rechner"]
        B["Browser<br/>127.0.0.1:5055"] <-->|HTTP, Formulare| F["app.py<br/>Flask + Jinja2"]
        F --> A["agent.py<br/>Kernlogik"]
        A <-->|lesen / schreiben| V[("Obsidian-Vault<br/>Markdown-Dateien")]
        A <-->|Index| D[("planer.db<br/>SQLite")]
        A --> P["pm_daten.py<br/>HERMES / SAFe"]
        A --> I["i18n.py + i18n/<br/>6 Sprachen"]
        S["Planer<br/>Aufgabenplanung / launchd / cron"] -->|04:00 agent.py sync| A
        O["Obsidian<br/>Desktop + Handy"] <-->|bearbeitet| V
    end
    B -. obsidian:// Links .-> O
```

**Leitlinie:** Der Vault ist die einzige Wahrheit. Die Datenbank wird bei jedem Sync aus dem Vault neu aufgebaut und dient nur als schneller Index, für die Tageshistorie und das Sync-Protokoll. Löscht man `planer.db`, geht ausser der Historie nichts verloren.

---

## Komponenten

| Datei / Ordner | Aufgabe |
|---|---|
| `agent.py` | Klasse `Agent`: Konfiguration, Vault-Zugriff, Sync, Index, Tasks, Projekte, HERMES, SAFe, Risiken, Entscheide, Jour Fixe, Planer-Notizen, CLI |
| `app.py` | Flask-Anwendung: Routen, Formular-Verarbeitung, Meldungen, Kontext für die Templates (`t()`, Datumsfilter) |
| `pm_daten.py` | Fachdaten: Methoden, Phasen, Meilensteine mit Prüfpunkten, Statuswerte, ROAM, Vorlagen-Metadaten. Reine Daten, keine Logik |
| `i18n.py` | Klasse `Sprache`: `t()` für Texte, Ordnernamen, Dateinamen, Datumsformat, Markdown-Vorlagen je Sprache |
| `i18n/<sprache>.json` | Übersetzungen (Schlüssel = deutscher Text), Ordner, Dateinamen, Installer-Texte |
| `i18n/vorlagen/<sprache>/` | 19 Markdown-Vorlagen je Sprache (Notizen, Projektübersicht, readme) |
| `templates/` | Jinja2-Seiten; `_macros.html` mit Task-Tabelle, Formularen, Auswahlfeldern |
| `static/` | `style.css` (hell/dunkel), `datum.js` (Datumsfelder im Format der Sprache) |
| `windows/` | `install.ps1`, `start.ps1`, `uninstall.ps1`, `installer.nsi` (NSIS), Icon |
| `mac/` | `install.command`, `start.command`, `uninstall.command`, App-Starter, `postinstall`, Begrüssungstexte |
| `hintergrund.pyw` | Start der Oberfläche ohne Konsolenfenster unter Windows |
| `build/build_pkg.py` | Baut das macOS-Paket ohne Mac-Werkzeuge |
| `tools/uebersetzungen_pruefen.py` | Prüft, ob jede Sprache alle Texte enthält |

Abhängigkeiten zur Laufzeit: nur **Flask** (`requirements.txt`). SQLite, JSON, `re`, `threading` stammen aus der Python-Standardbibliothek.

---

## Datenfluss: Sync

Ausgelöst durch *Jetzt aktualisieren*, den täglichen Lauf oder `python agent.py sync`.

```mermaid
sequenceDiagram
    participant T as Auslöser
    participant A as Agent.sync()
    participant V as Vault
    participant D as planer.db
    T->>A: sync("manuell" | "geplant")
    A->>V: ensure_basics(): Basisordner und fehlende Vorlagen anlegen
    A->>D: tasks.aktiv = 0, notizen und marker leeren
    loop jede *.md (ohne .obsidian, .trash, .git)
        A->>V: Datei lesen, Frontmatter parsen
        A->>D: notizen (Volltext + Frontmatter als JSON)
        A->>D: tasks (bei Task_*.md oder typ: task)
        A->>D: marker (#entscheid, #risiko, #blocker)
    end
    A->>D: inaktive Tasks löschen, Tagesübersicht schreiben
    A->>V: Planer/Heute.md + Archiv/Tagesuebersicht_<Datum>.md
    A->>V: Planer/PM-Cockpit.md + Planer/Entscheid-Log.md (nur wenn PM-Daten vorhanden)
    A->>D: sync_log
```

Ein Sync über einige hundert Notizen dauert typischerweise unter 100 ms. Eine defekte Datei stoppt den Sync nicht; sie wird übersprungen und im Protokoll gemeldet.

**Erkennung beim Einlesen** (`Agent._index_file`):

| Regel | Ergebnis |
|---|---|
| Datei im Vorlagen-Ordner | `typ = vorlage`, keine Tasks, keine Markierungen |
| Name beginnt mit `Task_` oder `typ: task` | Eintrag in `tasks`; Status aus `status`, sonst aus Checkboxen |
| ohne `typ` im Team- bzw. Jour-Fixe-Ordner | `typ = person` bzw. `jourfixe` |
| `projekt` fehlt | aus dem Pfad abgeleitet (`<Projektordner>/<Projekt>/…`) |
| Zeile mit `#entscheid`, `#risiko`, `#blocker` | Eintrag in `marker`; Code-Blöcke, Inline-Code und Planer-Notizen ausgenommen |

---

## Datenfluss: Aktion in der Oberfläche

Beispiel *Meilenstein freigeben*:

```mermaid
sequenceDiagram
    participant B as Browser
    participant F as app.py
    participant A as Agent
    participant V as Vault
    participant D as planer.db
    B->>F: POST /pm/meilenstein/freigeben (pfad, datum, entscheid_durch, bemerkung)
    F->>A: meilenstein_freigeben(...)
    A->>V: Entscheid-Notiz aus Vorlage schreiben
    A->>V: Frontmatter des Meilensteins: status, ist, entscheid
    A->>D: beide Dateien sofort neu indexieren
    F-->>B: Redirect mit Meldung (Post/Redirect/Get)
```

Jede schreibende Aktion ändert zuerst die Markdown-Datei und indexiert danach nur die betroffene Datei. So ist die Oberfläche sofort aktuell, ohne vollen Sync.

---

## Datenmodell im Vault

### Ordner

```
<Vault>/
├── Projekte/<Projekt>/                 projekt_ordner
│   ├── _Projekt_<Projekt>.md           typ: projekt, methode
│   ├── 01_Projektauftrag/ … 99_Archiv/ projekt_struktur (Rolle → Ordner)
│   ├── 03_Steuerung/Meilensteine/      typ: meilenstein
│   ├── 03_Steuerung/PI/<PI>/           typ: pi, pi_objective, retro, art_sync, inspect_adapt, .canvas
│   └── 04_Risiken_und_Entscheide/      Risiken/ (typ: risiko), Entscheide/ (typ: entscheid)
├── Tasks/                              Tasks ohne Projekt
├── JourFixe/<Serie>/                   typ: jourfixe, Pendenzen/ (typ: task + jourfixe)
├── Team/                               typ: person
├── Planer/                             generiert: Heute, PM-Cockpit, Entscheid-Log, Archiv/
├── _Vorlagen/                          Vorlagen, in Obsidian anpassbar
└── SAFe/<PI>/                          PIs ohne Projekt
```

### Frontmatter

Feldnamen und Werte sind **sprachneutral** (deutsche Kennungen) und in allen Sprachen identisch. Sichtbare Bezeichnungen übersetzt die Oberfläche.

| typ | Felder |
|---|---|
| `projekt` | `titel`, `kunde`, `methode` (`hermes_klassisch`, `hermes_agil`, `safe`, `hermes_safe` oder leer), `status`, `erstellt` |
| `task` | `titel`, `projekt`, `start`, `ende`, `status` (`offen`, `in_arbeit`, `wartend`, `erledigt`), `prioritaet` (`hoch`, `mittel`, `niedrig`), `verantwortlich`, `erledigt_am`, `jourfixe` |
| `meilenstein` | `ms_id`, `projekt`, `methode`, `phase` (`initialisierung`, `konzept`, `realisierung`, `einfuehrung`, `umsetzung`, `abschluss`), `reihenfolge`, `kern`, `plan`, `ist`, `status` (`geplant`, `gefaehrdet`, `verschoben`, `erreicht`, `freigegeben`, `entfallen`), `entscheid_durch`, `entscheid` |
| `risiko` | `projekt`, `pi`, `wahrscheinlichkeit`, `auswirkung`, `roam` (`offen`, `owned`, `mitigated`, `accepted`, `resolved`), `verantwortlich`, `faellig`, `task` |
| `entscheid` | `projekt`, `datum`, `gremium`, `entscheid_durch`, `status` (`beantragt`, `entschieden`, `zurueckgestellt`, `abgelehnt`), `meilenstein`, `pi` |
| `pi` | `projekt`, `art`, `start`, `ende`, `iterationen`, `iteration_wochen`, `status` (`planung`, `laufend`, `abgeschlossen`) |
| `pi_objective` | `pi`, `team`, `committed` (`ja`/`nein`), `bv_geplant`, `bv_ist`, `status` |
| `person` | `kuerzel`, `rolle`, `team`, `organisation`, `email`, `telefon`, `einfluss`, `interesse`, `vertretung` |
| `jourfixe` | `serie`, `datum`, `projekt`, `moderation`, `teilnehmer`, `naechster_termin` |
| weitere | `projektmanagementplan`, `statusbericht`, `aenderungsantrag`, `projektausschuss`, `schlussbeurteilung`, `retro`, `art_sync`, `inspect_adapt`, `meeting` |

Datumswerte werden als `JJJJ-MM-TT` geschrieben und auch als `TT.MM.JJJJ` oder `TT/MM/JJJJ` gelesen.

---

## Datenbank

SQLite, Datei `planer.db`. Wird beim Start angelegt und bei älteren Versionen automatisch migriert.

```mermaid
erDiagram
    notizen {
        TEXT pfad PK
        TEXT titel
        TEXT typ
        TEXT projekt
        TEXT tags
        TEXT geaendert
        TEXT inhalt "Volltext für die Suche"
        TEXT meta "Frontmatter als JSON"
    }
    tasks {
        TEXT pfad PK
        TEXT titel
        TEXT projekt
        TEXT start
        TEXT ende
        TEXT status
        TEXT prioritaet
        TEXT verantwortlich
        INT checks_total
        INT checks_done
        TEXT erledigt_am
        TEXT jourfixe
        INT aktiv
    }
    marker {
        TEXT pfad PK
        INT zeile PK
        TEXT tag PK
        TEXT text
        TEXT projekt
        TEXT datum
    }
    tagesuebersicht {
        TEXT datum PK
        TEXT pfad PK
        TEXT kategorie "heute | ueberfaellig | geplant | erledigt"
        TEXT status
    }
    sync_log {
        INT id PK
        TEXT zeitpunkt
        TEXT art "manuell | geplant"
        INT dateien
        INT dauer_ms
    }
    notizen ||--o| tasks : "pfad"
    notizen ||--o{ marker : "pfad"
    tasks ||--o{ tagesuebersicht : "Snapshot je Tag"
```

Meilensteine, Risiken, Entscheide, PIs und Objectives stehen in `notizen` mit ihrem Frontmatter in `meta`; `Agent.eintraege(typ)` liest sie von dort. Nur Tasks und Tagesübersicht haben eigene Tabellen, weil dort Historie und schnelle Gruppierung gebraucht werden.

---

## HTTP-Schnittstellen

Die Oberfläche ist eine klassische Server-Anwendung: Seiten per `GET`, Änderungen per Formular-`POST` mit anschliessendem Redirect. Alle Routen sind nur über `127.0.0.1` erreichbar.

### Seiten (GET)

| Route | Seite | Parameter |
|---|---|---|
| `/` | Heute | |
| `/tasks` | Tasks | `projekt` |
| `/projekte` | Projekte | |
| `/pm` | Cockpit | |
| `/pm/hermes` | HERMES | `projekt` |
| `/pm/safe` | SAFe | `pi` |
| `/pm/risiken` | Risiken | `projekt`, `pi` |
| `/pm/entscheide` | Entscheid-Log | `projekt`, `quelle` (`entscheid`, `adr`, `notiz`) |
| `/jourfixe` | Jour Fixe | `serie`, `erledigte=1` |
| `/dokumente` | Dokumente aus Vorlage | `projekt`, `vorlage` |
| `/team` | Team und Stakeholder | |
| `/suche` | Suche | `q` |
| `/einstellungen` | Einstellungen (auch POST) | |

### Aktionen (POST, Formularfelder)

| Route | Wirkung | Felder |
|---|---|---|
| `/sync` | Vault einlesen | |
| `/tasks/neu` | Task anlegen | `titel`, `start`, `ende`, `projekt`, `prioritaet`, `verantwortlich`, `beschreibung`, `checkliste`, `unterordner` |
| `/tasks/status` | Status setzen | `pfad`, `status` |
| `/tasks/verschieben` | Start/Ende verschieben | `pfad`, `tage` |
| `/projekte/neu` | Projekt anlegen oder ergänzen | `name`, `kunde`, `beschreibung`, `methode` |
| `/projekte/ergaenzen` | Fehlende Ordner in allen Projekten | |
| `/pm/methode` | Methode setzen | `projekt`, `methode` |
| `/pm/meilenstein/neu` | Zusätzlicher Meilenstein | `projekt`, `titel`, `phase`, `plan`, `entscheid_durch` |
| `/pm/meilenstein/freigeben` | Freigabe + Entscheid | `pfad`, `datum`, `entscheid_durch`, `bemerkung`, `entscheid_notiz` |
| `/pm/dokument` | HERMES-/SAFe-Dokument | `typ`, `titel`, `projekt`, `pi`, `team`, `iteration` |
| `/pm/pi/neu` | Planning Interval | `titel`, `art`, `start`, `ende`, `iterationen`, `iteration_wochen`, `projekt`, `teams` |
| `/pm/objective/neu` | PI Objective | `pi`, `titel`, `team`, `bv_geplant`, `committed`, `beschreibung` |
| `/pm/ia` | Inspect & Adapt anlegen | `pi` |
| `/pm/board` | ART Planning Board anlegen | `pi` |
| `/pm/risiko/neu` | Risiko | `titel`, `wahrscheinlichkeit`, `auswirkung`, `roam`, `faellig`, `projekt`, `pi`, `verantwortlich`, `beschreibung`, `massnahme` |
| `/pm/risiko/task` | Massnahme als Task | `pfad`, `start`, `ende`, `verantwortlich` |
| `/pm/entscheid/neu` | Entscheid | `titel`, `datum`, `status`, `gremium`, `entscheid_durch`, `projekt`, `pi`, `antrag`, `entscheid` |
| `/feld` | Einzelnes Frontmatter-Feld ändern | `pfad`, `feld`, `wert` |
| `/jourfixe/sitzung` | Sitzung anlegen | `serie` oder `serie_neu`, `datum`, `turnus`, `naechster_termin`, `moderation`, `projekt`, `teilnehmer`, `agenda` |
| `/jourfixe/pendenz` | Pendenz anlegen | `serie`, `titel`, `verantwortlich`, `ende`, `prioritaet`, `projekt`, `beschreibung` |
| `/team/neu` | Person anlegen | `titel`, `kuerzel`, `rolle`, `team`, `organisation`, `email`, `telefon`, `einfluss`, `interesse`, `vertretung` |
| `/dokumente/neu` | Notiz aus Vorlage | `vorlage`, `titel`, `projekt`, `unterordner` |

`/feld` ändert nur freigegebene Felder je Typ und prüft die Werte:

| typ | änderbare Felder |
|---|---|
| `meilenstein` | `status`, `plan`, `ist`, `entscheid_durch` |
| `risiko` | `roam`, `wahrscheinlichkeit`, `auswirkung`, `verantwortlich`, `faellig` |
| `entscheid`, `pi` | `status` |
| `pi_objective` | `status`, `bv_geplant`, `bv_ist` (0 bis 10), `committed` |

### JSON

| Route | Antwort |
|---|---|
| `GET /api/projektordner?projekt=<Name>` | `{"ordner": [{"pfad": "03_Steuerung/Meilensteine", "name": "Meilensteine", "tiefe": 1}, …], "standard": "<task_standard_ordner>"}` |

Beispiel:
```bash
curl "http://127.0.0.1:5055/api/projektordner?projekt=Kundenportal%202027"
curl -X POST -d "titel=Offerte einholen&projekt=Kundenportal 2027&ende=2026-12-01" http://127.0.0.1:5055/tasks/neu
```

### Links nach Obsidian

Jeder Titel ist ein `obsidian://open?path=<absoluter Pfad>`-Link. Mit `obsidian_vault_name` in `config.json` wird stattdessen `obsidian://open?vault=<Name>&file=<Pfad>` erzeugt.

---

## Python-API

Die wichtigsten Methoden der Klasse `Agent`:

| Bereich | Methoden |
|---|---|
| Sync | `sync(art)`, `sync_log()`, `geplanter_sync_faellig()`, `starte_scheduler()` |
| Projekte | `projekte()`, `projekt_anlegen(name, kunde, beschreibung, methode)`, `projekt_methode(name)`, `projekt_methode_setzen()`, `projekte_ergaenzen()` |
| Tasks | `tasks(projekt)`, `task_anlegen(...)`, `task_status_setzen(pfad, status)`, `task_verschieben(pfad, tage)` |
| HERMES | `hermes_status(projekt)`, `meilensteine(projekt)`, `meilensteine_faellig()`, `meilenstein_anlegen(d)`, `meilenstein_freigeben(pfad, ...)` |
| SAFe | `pis()`, `pi_anlegen(d)`, `pi_details(name)`, `objectives(pi)`, `objective_anlegen(d)`, `predictability(objs)`, `ia_anlegen(pi)`, `pi_board_anlegen(pi)` |
| Risiken | `risiken(projekt, pi)`, `risiko_anlegen(d)`, `risiko_matrix(rr)`, `risiko_zu_task(pfad, ...)` |
| Entscheide | `entscheide(projekt, quelle)`, `entscheid_anlegen(d)`, `marker(tag, projekt)` |
| Dokumente | `pm_dokument_anlegen(typ, titel, projekt, extra)`, `vorlagen_liste()`, `aus_vorlage_anlegen(...)` |
| Sonstiges | `pm_cockpit()`, `team()`, `jf_*()`, `suche(q)`, `feld_setzen(pfad, feld, wert)` |

---

## HERMES- und SAFe-Logik

**Aktuelle Phase:** Die Meilensteine eines Projekts werden nach Phase sortiert. Die Phase des ersten **Kern-Meilensteins** (`kern: ja`), der nicht `erreicht`, `freigegeben` oder `entfallen` ist, gilt als aktuelle Phase. Sind alle erledigt, ist das Projekt abgeschlossen. Zusätzliche Meilensteine zählen für die Phase nicht mit.

**Ampel im Cockpit:**
- rot: überfälliger Meilenstein oder offenes Risiko mit Score ≥ 6
- orange: offene Risiken oder `#blocker`
- grün: sonst

**Risiko-Score:** Wahrscheinlichkeit × Auswirkung mit niedrig = 1, mittel = 2, hoch = 3. Score 6 oder 9 rot, 3 oder 4 orange, 2 gelb, 1 grün.

**Iterationen:** `iterationen` Abschnitte zu je `iteration_wochen` Wochen ab `start`; der letzte heisst `IP`.

**Predictability:**

```
Predictability = Σ bv_ist (alle Objectives, sofern bewertet) / Σ bv_geplant (nur committed) × 100
```

---

## Mehrsprachigkeit

```mermaid
flowchart LR
    C["Code und Templates<br/>t('Deutscher Text')"] --> S["Sprache.t()"]
    S -->|de| D["Text unverändert"]
    S -->|en, fr, it, es, ro| J["i18n/&lt;sprache&gt;.json → texte"]
    J -->|fehlt| D
    V["Notiz anlegen"] --> W["_Vorlagen/ im Vault"]
    W -->|nicht vorhanden| X["i18n/vorlagen/&lt;sprache&gt;/*.md"]
```

- **Deutsch ist Mastersprache.** Texte stehen im Code auf Deutsch und dienen als Schlüssel. Fehlt eine Übersetzung, erscheint der deutsche Text.
- `N_("…")` markiert Texte in Datenstrukturen (`pm_daten.py`), die erst bei der Anzeige übersetzt werden.
- Ordner- und Dateinamen kommen aus `ordner`, `struktur`, `unterordner`, `dateien` und `vorlagen` der Sprachdatei. Sie werden **bei der ersten Einrichtung** in `config.json` übernommen und bleiben danach fest.
- Datumsformat und Wochentage stehen in `_meta`.
- Frontmatter-Kennungen und die Tags `#entscheid`, `#risiko`, `#blocker` sind sprachneutral.
- Installer-Texte stehen im Abschnitt `installer` der Sprachdatei und werden von PowerShell bzw. Bash gelesen.

---

## Zeitsteuerung

| System | Oberfläche | Täglicher Sync |
|---|---|---|
| Windows | Aufgabe *Obsidian-Agent Weboberflaeche* (bei Anmeldung, `pythonw.exe hintergrund.pyw`); Fallback: Verknüpfung im Autostart-Ordner | Aufgabe *Obsidian-Agent Tages-Sync*, `StartWhenAvailable` holt verpasste Läufe nach |
| macOS | LaunchAgent `ch.obsidian-agent.gui` (`RunAtLoad`, `KeepAlive` bei Fehler) | LaunchAgent `ch.obsidian-agent.sync`, `StartCalendarInterval`; launchd holt Läufe nach dem Ruhezustand nach |
| Linux | systemd-Benutzerdienst oder manuell | cron |
| alle | | Zusätzlich prüft ein Hintergrund-Thread in `app.py` jede Minute, ob der geplante Lauf fällig ist |

---

## Sicherheit

- Die Oberfläche bindet ausschliesslich an `127.0.0.1` und ist im Netzwerk nicht erreichbar. Es gibt keine Anmeldung; jeder Prozess des eigenen Benutzers kann sie aufrufen.
- Alle Pfade aus Formularen werden geprüft (`abs_in_vault`): Zugriffe ausserhalb des Vaults werden abgewiesen.
- `/feld` ändert nur freigegebene Felder mit gültigen Werten.
- Es werden nie Notizen gelöscht. Neue Dateien erhalten bei Namenskonflikten einen Zähler (`_2`, `_3`).
- Keine Telemetrie, keine externen Aufrufe zur Laufzeit. Netzwerkzugriff gibt es nur bei der Installation (`pip`, optional `winget`).

---

## Installer und Pakete

**Windows (`windows/installer.nsi`, NSIS 3):** Installation pro Benutzer nach `%LOCALAPPDATA%\Programs\Obsidian-Agent`, Sprachwahl, Startmenü- und Desktop-Verknüpfung, Eintrag in *Apps* (HKCU). Danach ruft der Installer `windows\install.ps1 -Sprache <code>` auf. `config.json`, `planer.db` und `.venv` bleiben bei Updates erhalten.

**macOS (`build/build_pkg.py`):** Flat Package, das auf Linux gebaut wird:

```mermaid
flowchart LR
    R["root/Obsidian-Agent.app"] --> P["Payload<br/>cpio odc + gzip"]
    R --> B["Bom<br/>mkpkg (apple-bom)"]
    S["scripts/postinstall"] --> SC["Scripts<br/>cpio + gzip"]
    P & B & SC & PI["PackageInfo"] --> K["obsidian-agent.pkg/"]
    K & D["Distribution"] & RS["Resources/*.lproj/welcome.html"] --> X["xar-Archiv<br/>Obsidian-Agent-2.0.0.pkg"]
```

Die App ist ein Bash-Starter: Er kopiert die Programmdateien beim ersten Start oder nach einem Update nach `~/Library/Application Support/Obsidian-Agent`, richtet sie bei Bedarf ein und öffnet die Oberfläche. `postinstall` führt die Einrichtung direkt nach der Installation für die angemeldete Person aus.

Details zum Bauen: [Mitwirken](Mitwirken#pakete-bauen).
