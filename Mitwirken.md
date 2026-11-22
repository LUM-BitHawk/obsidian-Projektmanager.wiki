Obsidian-Agent ist Open Source. Der Quellcode kann von allen mit Vorschlägen ergänzt werden: Fehlermeldungen, Ideen, Übersetzungen und Code sind willkommen.

- [Wege mitzuwirken](#wege-mitzuwirken)
- [Entwicklungsumgebung](#entwicklungsumgebung)
- [Projektaufbau](#projektaufbau)
- [Richtlinien für Code](#richtlinien-für-code)
- [Neue Funktion: Beispiel](#neue-funktion-beispiel)
- [Übersetzungen](#übersetzungen)
- [Testen](#testen)
- [Pakete bauen](#pakete-bauen)
- [Release](#release)
- [Lizenz](#lizenz)

---

## Wege mitzuwirken

| Beitrag | Wie |
|---|---|
| Fehler melden | Issue mit Betriebssystem, Version (`VERSION`), Schritten zum Nachstellen und Auszug aus dem Protokoll |
| Idee vorschlagen | Issue mit Anwendungsfall: Was willst du erreichen, und wie arbeitest du heute? |
| Übersetzung verbessern | Pull Request auf `i18n/<sprache>.json` oder `i18n/vorlagen/<sprache>/` |
| Neue Sprache | siehe [Übersetzungen](#übersetzungen) |
| Code | Fork, Branch, Pull Request mit kurzer Beschreibung und Test |

Bitte keine echten Projektdaten in Issues oder Screenshots, sondern Beispieldaten.

---

## Entwicklungsumgebung

```bash
git clone https://github.com/LUM-BitHawk/obsidian-Projektmanager.git
cd obsidian-Projektmanager/obsidian-agent        # Ordner mit agent.py
python3 -m venv .venv
source .venv/bin/activate                         # Windows: .venv\Scripts\activate
pip install -r requirements.txt pyflakes
mkdir -p /tmp/test-vault
python agent.py sprache de
python -c "import agent; c=agent.load_config(); c['vault_path']='/tmp/test-vault'; agent.save_config(c)"
python app.py
```

Tipp: Für die Entwicklung einen eigenen Test-Vault und einen anderen Port verwenden (`"port": 5080` in `config.json`), damit die installierte Version weiterläuft.

---

## Projektaufbau

```
obsidian-agent/
├── agent.py              Kernlogik (Klasse Agent) und CLI
├── app.py                Flask-Routen
├── pm_daten.py           Fachdaten HERMES/SAFe, Statuswerte, Vorlagen-Metadaten
├── i18n.py               Sprachklasse, t(), N_()
├── i18n/
│   ├── de.json … ro.json Texte, Ordner, Dateinamen, Installer-Texte
│   └── vorlagen/<sprache>/*.md
├── templates/            Jinja2
├── static/               CSS, datum.js
├── windows/              PowerShell-Skripte, NSIS
├── mac/                  Bash-Skripte, App-Starter, postinstall
├── build/                build_pkg.py, mkpkg (Rust, BOM-Erzeugung)
├── tools/                uebersetzungen_pruefen.py
└── docs/                 Anleitungen in 6 Sprachen
```

Architektur und Datenflüsse: [Architektur und Funktionsweise](Architektur-und-Funktionsweise).

---

## Richtlinien für Code

- **Der Vault ist die Wahrheit.** Jede Änderung schreibt zuerst Markdown und indexiert danach. Keine Daten, die nur in der Datenbank existieren (ausser Historie).
- **Nie löschen, nie überschreiben.** Bestehende Dateien werden höchstens im Frontmatter gezielt ergänzt (`set_frontmatter`). Neue Dateien über `_unique()`.
- **Sprachneutrale Daten.** Frontmatter-Kennungen bleiben deutsch und identisch in allen Sprachen. Sichtbare Texte immer über `t()` bzw. `N_()`.
- **Python 3.9 kompatibel.** Keine verschachtelten gleichen Anführungszeichen in f-Strings, keine `match`-Anweisungen.
- **Nur Flask als Abhängigkeit.** Neue Pakete nur mit gutem Grund.
- **Pfade prüfen.** Alles, was aus Formularen kommt, über `abs_in_vault()`.
- Code und Kommentare auf Deutsch, Namen ohne Umlaute.
- Vor dem Pull Request: `pyflakes *.py` ohne Meldungen.

---

## Neue Funktion: Beispiel

Ein neuer Notiztyp *Lessons Learned* mit eigener Vorlage:

1. **Vorlage** `i18n/vorlagen/de/lessons.md` anlegen (Frontmatter mit `typ: lessons`), dann je Sprache übersetzen.
2. **Metadaten** in `pm_daten.py`:
   ```python
   VORLAGEN["lessons"] = (N_("Lessons Learned"), "steuerung", None)
   HERMES_DOKU["lessons"] = N_("Lessons Learned")
   ```
3. **Dateinamen** in jeder `i18n/<sprache>.json` unter `vorlagen`:
   ```json
   "lessons": ["Vorlage_Lessons_Learned.md", "Lessons_Learned_{date}_{titel_}"]
   ```
4. **Übersetzung** des neuen Texts `"Lessons Learned"` in jeder Sprachdatei unter `texte`.
5. Prüfen: `python tools/uebersetzungen_pruefen.py`

Danach erscheint der Typ automatisch unter *HERMES > Dokument anlegen* und *Dokumente*.

---

## Übersetzungen

**So funktioniert es:** Der deutsche Text ist der Schlüssel. `i18n/en.json` enthält z.B.

```json
"texte": {
  "Neues Projekt": "New project",
  "{n} offene Tasks": "{n} open tasks"
}
```

Platzhalter in `{}` müssen erhalten bleiben, ebenso `#entscheid`, `#risiko`, `#blocker`.

**Vollständigkeit prüfen:**
```bash
python tools/uebersetzungen_pruefen.py
python tools/uebersetzungen_pruefen.py --fehlend fr      # fehlende Texte für Französisch ausgeben
```

**Neue Sprache hinzufügen** (Beispiel Portugiesisch `pt`):
1. `SPRACHEN` in `i18n.py` ergänzen: `"pt": "Português"`
2. `i18n/pt.json` aus `en.json` kopieren und übersetzen: `_meta` (Datumsformat, Wochentage), `ordner`, `struktur`, `unterordner`, `dateien`, `vorlagen`, `texte`, `installer`
3. `i18n/vorlagen/pt/` mit allen 19 Vorlagen
4. Sprache in `tools/uebersetzungen_pruefen.py` aufnehmen
5. Installer: `!insertmacro MUI_LANGUAGE "Portuguese"` und `LangString`-Einträge in `windows/installer.nsi`; `welcome_pt.html` und `pt` in `build/build_pkg.py`
6. Anleitung `docs/Guia_pt.md`

**Fachbegriffe:** Für Französisch und Italienisch gelten die HERMES-Begriffe der Bundesverwaltung (z.B. *mandant*, *comité de pilotage*, *committente*). SAFe-Begriffe wie *Planning Interval*, *ART*, *Inspect & Adapt* bleiben englisch.

---

## Testen

Manueller Ablauf mit Testclient, ohne Browser:

```python
import agent, app
c = app.app.test_client()
assert c.get("/").status_code == 200
c.post("/projekte/neu", data={"name": "Test", "methode": "hermes_klassisch"})
ms = app.AGENT.meilensteine("Test")
assert len(ms) == 6
c.post("/pm/meilenstein/freigeben", data={"pfad": ms[0]["pfad"], "entscheid_notiz": "1"})
assert app.AGENT.hermes_status("Test")["fortschritt"][0] == 1
```

Vor einem Release prüfen:

- [ ] Alle Seiten in allen 6 Sprachen liefern Status 200
- [ ] Projekt mit jeder Methode anlegen, Meilenstein freigeben, PI mit Objectives, Risiko → Task, Entscheid
- [ ] `#entscheid`, `#risiko`, `#blocker` in einer Notiz → erscheinen nach Sync
- [ ] Update über einen bestehenden Vault: keine bestehende Datei verändert
- [ ] `tools/uebersetzungen_pruefen.py` ohne Fehlende
- [ ] `pyflakes` ohne Meldungen

---

## Pakete bauen

### Windows-Installer

Benötigt NSIS 3 (`apt install nsis` unter Linux oder NSIS für Windows).

```bash
mkdir -p dist/win && cp -r . dist/win/app && rm -rf dist/win/app/mac dist/win/app/tools dist/win/app/build
makensis -DVERSION=2.0.0 -DQUELLE=$PWD/dist/win/app \
         -DAUSGABE=$PWD/dist/Obsidian-Agent-Setup-2.0.0.exe dist/win/app/windows/installer.nsi
cd dist && zip Obsidian-Agent-2.0.0-Windows.zip Obsidian-Agent-Setup-2.0.0.exe
sha256sum Obsidian-Agent-Setup-2.0.0.exe > SHA256.txt
```

Signieren (optional, empfohlen): mit einem Code-Signing-Zertifikat oder Azure Trusted Signing über `signtool sign /fd SHA256 /tr <Zeitstempel-URL> /td SHA256 …`.

### macOS-Paket

Läuft auf Linux und macOS. Benötigt `cpio`, Python 3 und das Hilfsprogramm `mkpkg` (Rust) für die BOM-Datei:

```bash
cd build/mkpkg && cargo build --release && cd ../..
python3 build/build_pkg.py 2.0.0 dist/Obsidian-Agent-2.0.0.pkg build/mkpkg/target/release/mkpkg
build/mkpkg/target/release/mkpkg pruefen dist/Obsidian-Agent-2.0.0.pkg    # Paket gegenlesen
```

`mkpkg` nutzt eine korrigierte Fassung der Crate `apple-bom` (`build/mkpkg/vendor/apple-bom`). Auf einem Mac geht es alternativ mit `pkgbuild` und `productbuild`. Für ein Paket ohne Gatekeeper-Warnung: `productsign` mit einem *Developer ID Installer*-Zertifikat und anschliessend `xcrun notarytool submit`.

---

## Release

1. Version in `VERSION` erhöhen (Semantic Versioning: `2.1.0` für neue Funktionen, `2.0.1` für Korrekturen)
2. Testliste oben abarbeiten
3. Pakete bauen
4. GitHub *Releases > Draft a new release*: Tag `v2.1.0`, Änderungen beschreiben, `Obsidian-Agent-2.1.0-Windows.zip`, `Obsidian-Agent-2.1.0.pkg` und `SHA256.txt` anhängen

---

## Lizenz

Obsidian-Agent steht unter der **MIT-Lizenz** (Datei `LICENSE` im Repository). Du darfst den Quellcode frei nutzen, ändern, weitergeben und auch kommerziell einsetzen, solange der Copyright-Hinweis erhalten bleibt. Mit einem Beitrag erklärst du dich einverstanden, dass er unter derselben Lizenz veröffentlicht wird.
