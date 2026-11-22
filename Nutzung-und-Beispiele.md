Konkrete Anwendungsfälle aus dem Projektalltag, mit den passenden Klicks, Notizen und Befehlen.

- [Der Arbeitstag](#der-arbeitstag)
- [Fall 1: Neues HERMES-Projekt aufsetzen](#fall-1-neues-hermes-projekt-aufsetzen)
- [Fall 2: Phasenfreigabe im Projektausschuss](#fall-2-phasenfreigabe-im-projektausschuss)
- [Fall 3: Monatlicher Statusbericht](#fall-3-monatlicher-statusbericht)
- [Fall 4: SAFe Planning Interval](#fall-4-safe-planning-interval)
- [Fall 5: Risiken nach ROAM führen](#fall-5-risiken-nach-roam-führen)
- [Fall 6: Entscheide direkt im Protokoll festhalten](#fall-6-entscheide-direkt-im-protokoll-festhalten)
- [Fall 7: Jour Fixe mit Pendenzen](#fall-7-jour-fixe-mit-pendenzen)
- [Fall 8: Tasks direkt in Obsidian anlegen](#fall-8-tasks-direkt-in-obsidian-anlegen)
- [Eigene Vorlagen](#eigene-vorlagen)
- [Dataview-Abfragen](#dataview-abfragen)
- [Kommandozeile](#kommandozeile)

---

## Der Arbeitstag

| Wann | Wo | Was |
|---|---|---|
| Morgens | **Heute** | Heutige und überfällige Tasks, fällige Meilensteine, hohe Risiken. Abhaken mit ✓, verschieben mit *+1 Tag* |
| Unterwegs | Obsidian, `Planer/Heute.md` | Dieselbe Übersicht als Notiz, täglich um 04:00 erzeugt, auch auf dem Handy |
| Vor Sitzungen | **Cockpit** | Ampel je Projekt: Phase, nächster Meilenstein, PI, Risiken, Entscheide, Blocker |
| In Sitzungen | Obsidian | Protokoll schreiben, Entscheide mit `#entscheid` markieren |
| Danach | **Jetzt aktualisieren** | Vault sofort einlesen statt bis 04:00 zu warten |

![Heute](https://raw.githubusercontent.com/LUM-BitHawk/obsidian-Projektmanager/main/obsidian-agent-readme/docs/screenshots/heute.png)

---

## Fall 1: Neues HERMES-Projekt aufsetzen

1. **Projekte > Neues Projekt**: Name `Kundenportal 2027`, Methode *HERMES klassisch*.
2. Der Agent legt an:
   ```
   Projekte/Kundenportal 2027/
   ├── _Projekt_Kundenportal_2027.md
   ├── 01_Projektauftrag/ … 07_Stakeholder/, 99_Archiv/   (je mit readme)
   └── 03_Steuerung/Meilensteine/
       ├── MS_01_Projektinitialisierungsfreigabe.md
       ├── MS_02_Durchführungsfreigabe.md
       ├── MS_03_Phasenfreigabe_Realisierung.md
       ├── MS_04_Phasenfreigabe_Einführung.md
       ├── MS_05_Phasenfreigabe_Abschluss.md
       └── MS_06_Projektabschluss.md
   ```
3. **HERMES**: Plandaten je Meilenstein setzen.
4. Zusätzliche Meilensteine aus dem Szenario ergänzen, z.B. *Lösungsarchitektur* in der Phase Konzept.
5. **HERMES > Dokument anlegen > Projektmanagementplan**: kommt vorbefüllt mit der Meilensteintabelle.

Gleiches per Kommandozeile:
```bash
python agent.py projekt "Kundenportal 2027" --methode hermes_klassisch
```

---

## Fall 2: Phasenfreigabe im Projektausschuss

1. In Obsidian den Meilenstein öffnen und die Prüfpunkte abhaken:
   ```markdown
   ## Prüfpunkte für die Freigabe
   - [x] Studie: Situationsanalyse, Lösungsvarianten und Variantenwahl
   - [x] Durchführungsauftrag: Ziele, Abgrenzung, Kosten, Termine, Nutzen
   - [x] Projektmanagementplan (Vorgehen, Organisation, Planung, Hilfsmittel)
   - [ ] Schutzbedarfsanalyse (ISDS) durchgeführt
   ```
2. **HERMES > Freigeben** beim Meilenstein: Datum, *Entscheid durch*, Auflagen eintragen, *im Entscheid-Log festhalten* aktiviert lassen.
3. Ergebnis:
   - Meilenstein: `status: freigegeben`, `ist: 2026-11-20`, Link auf den Entscheid
   - Neue Notiz `04_Risiken_und_Entscheide/Entscheide/Entscheid_2026-11-20_Durchführungsfreigabe_erteilt.md`
   - Die aktuelle Phase springt auf *Konzept*

![HERMES](https://raw.githubusercontent.com/LUM-BitHawk/obsidian-Projektmanager/main/obsidian-agent-readme/docs/screenshots/hermes.png)

---

## Fall 3: Monatlicher Statusbericht

**HERMES > Dokument anlegen > Projektstatusbericht**, Titel `November 2026`. Der Bericht enthält automatisch:

```markdown
# Projektstatusbericht: November 2026
**Stand:** 2026-11-30 · **Aktuelle Phase:** Konzept

## Meilensteine
| Meilenstein | Phase | Plan | Ist | Status |
|---|---|---|---|---|
| Durchführungsfreigabe | Initialisierung | 15.11.2026 | 20.11.2026 | freigegeben |
| Phasenfreigabe Realisierung | Konzept | 30.11.2026 |  | geplant |

## Offene Risiken
| Risiko | Wahrscheinlichkeit | Auswirkung | ROAM | Verantwortlich |
|---|---|---|---|---|
| Lieferverzug Identity-Provider | hoch | hoch | Owned | Marco Bianchi |

## Entscheide der letzten 30 Tage
- 20.11.2026: Durchführungsfreigabe erteilt (Auftraggeber/in)
```
Du ergänzt nur noch Ampeln, Kommentare und Anträge.

---

## Fall 4: SAFe Planning Interval

1. Projekt mit Methode *SAFe* oder *HERMES agil + SAFe* anlegen.
2. **SAFe > Neues Planning Interval**: `2027-PI1`, Start, 5 Iterationen à 2 Wochen, Teams `Ingest, Analytics, Plattform`.
3. Ergebnis im Ordner `03_Steuerung/PI/2027-PI1/`:
   - `PI_2027-PI1.md` mit Iterationsplan (I1 bis I4 und IP)
   - `ART_Planning_Board_2027-PI1.canvas`: in Obsidian öffnen, Features als Karten in die Felder ziehen, Abhängigkeiten mit Pfeilen
4. **PI Objectives** je Team erfassen, Business Value 1 bis 10 durch die Business Owner.
5. Am PI-Ende den erreichten BV eintragen. Predictability = erreichter BV aller Objectives ÷ geplanter BV der committed Objectives.

   | Team | geplant (committed) | erreicht | Predictability |
   |---|---|---|---|
   | Ingest | 15 | 8 | 53 % |
   | Analytics | 8 | 10 | 125 % |

6. **Inspect & Adapt anlegen**: Notiz mit Predictability-Tabelle, Retrospektiven des PI und Vorlage für den Problem-Solving-Workshop.

![SAFe](https://raw.githubusercontent.com/LUM-BitHawk/obsidian-Projektmanager/main/obsidian-agent-readme/docs/screenshots/safe.png)

---

## Fall 5: Risiken nach ROAM führen

1. **Risiken > Neues Risiko**: Wahrscheinlichkeit, Auswirkung, Projekt oder PI, Massnahme.
2. Auf dem Board den ROAM-Status wechseln: Offen → Owned → Mitigated / Accepted → Resolved.
3. **Task erstellen** macht aus der Massnahme einen Task mit Priorität *hoch* und setzt ein offenes Risiko auf *Owned*.

Risikonotiz in Obsidian:
```yaml
---
typ: risiko
titel: Lieferverzug Identity-Provider
projekt: Kundenportal 2027
wahrscheinlichkeit: hoch
auswirkung: hoch
roam: owned
verantwortlich: Marco Bianchi
faellig: 2026-11-26
---
```

![Risiken](https://raw.githubusercontent.com/LUM-BitHawk/obsidian-Projektmanager/main/obsidian-agent-readme/docs/screenshots/risiken.png)

---

## Fall 6: Entscheide direkt im Protokoll festhalten

Du musst keine eigene Entscheid-Notiz anlegen. Eine Zeile mit Tag genügt, in jeder beliebigen Notiz:

```markdown
## Entscheide
- #entscheid Testumgebung wird ab Dezember extern betrieben.

## Risiken
- #risiko Lizenzkosten steigen 2027 um 15 % -> [[Laura Keller]] klärt mit dem Einkauf.

## Hindernisse
- #blocker Zugang zur Testumgebung fehlt seit zwei Wochen.
```

Nach dem Sync erscheinen die Zeilen unter **Entscheide**, **Risiken** und im **Cockpit** sowie in `Planer/Entscheid-Log.md` und `Planer/PM-Cockpit.md`.

Regeln:
- Die Tags sind in allen Sprachen gleich: `#entscheid`, `#risiko`, `#blocker`.
- Zeilen in Code-Blöcken und in `Inline-Code` werden ignoriert.
- Leere Zeilen wie `- #entscheid` (Platzhalter) werden ignoriert.
- `[[Links]]` werden in der Oberfläche lesbar dargestellt.

---

## Fall 7: Jour Fixe mit Pendenzen

1. **Jour Fixe > Neue Sitzung**: neue Serie `Projektteam Portal`, Turnus *wöchentlich*.
2. **Neue Pendenz**: `Testdaten anonymisieren`, verantwortlich `Sara Huber`. Ohne Fälligkeit gilt der nächste Termin der Serie.
3. Nächste Woche **Neue Sitzung**: Die Notiz enthält automatisch die Tabelle aller offenen Pendenzen.

Pendenzen sind normale Tasks mit dem Feld `jourfixe: Projektteam Portal` und erscheinen auch unter Heute, Tasks und bei der Person.

---

## Fall 8: Tasks direkt in Obsidian anlegen

Jede Datei `Task_*.md` oder Notiz mit `typ: task` irgendwo im Vault wird erkannt, auch wenn sie am Handy entsteht:

```markdown
---
typ: task
titel: Lizenzangebot prüfen
projekt: Kundenportal 2027
start: 2026-11-20
ende: 25.11.2026
status: offen
prioritaet: hoch
verantwortlich: LK
---
- [x] Angebot anfordern
- [ ] Vergleich erstellen
```

- Daten im Format `2026-11-25` oder `25.11.2026`
- `status`: `offen`, `in_arbeit`, `wartend`, `erledigt`. Fehlt er, gilt der Task als erledigt, wenn alle Checkboxen abgehakt sind.
- `verantwortlich`: Name oder Kürzel einer Person aus *Team und Stakeholder*, mehrere mit Komma

---

## Eigene Vorlagen

Lege in `_Vorlagen/` eine Datei an, z.B. `Vorlage_Lieferantengespraech.md`:

```markdown
---
typ: meeting
zielordner: 05_Meetings
titel: {{title}}
projekt: {{projekt}}
datum: {{date}}
---
# Lieferantengespräch: {{title}}

## Teilnehmende
-

## Vereinbarungen
- #entscheid
```

Unter **Dokumente** erscheint sie sofort; `zielordner` wählt den Ordner im Projekt vor. Platzhalter: `{{title}}`, `{{date}}`, `{{projekt}}`.

---

## Dataview-Abfragen

Die Felder sind in allen Sprachen gleich, die Abfragen funktionieren also in jedem Vault.

Alle überfälligen Meilensteine:
```dataview
TABLE projekt, phase, plan, status
WHERE typ = "meilenstein" AND plan < date(today) AND !contains(list("erreicht","freigegeben","entfallen"), status)
SORT plan ASC
```

Hohe offene Risiken über alle Projekte:
```dataview
TABLE projekt, roam, verantwortlich, faellig
WHERE typ = "risiko" AND auswirkung = "hoch" AND roam != "resolved"
```

Entscheide der letzten 30 Tage:
```dataview
TABLE datum, projekt, gremium
WHERE typ = "entscheid" AND date(datum) >= date(today) - dur(30 days)
SORT datum DESC
```

Alle `#blocker`-Zeilen:
```dataview
TABLE WITHOUT ID L.text AS "Blocker", file.link AS "Notiz"
FLATTEN file.lists AS L
WHERE contains(L.tags, "#blocker")
```

---

## Kommandozeile

```bash
python agent.py sync                 # Vault jetzt einlesen
python agent.py sync --geplant       # wie oben, zählt als geplanter Tageslauf
python agent.py heute                # heutige und überfällige Tasks
python agent.py projekt "Name" --methode hermes_agil   # hermes_klassisch | hermes_agil | safe | hermes_safe
python agent.py sprache en           # Sprache setzen
python app.py                        # Oberfläche starten
```

Umgebungsvariable `OBSIDIAN_AGENT_NO_BROWSER=1` verhindert, dass `app.py` beim Start den Browser öffnet (für Autostart und Dienste).

Python-Skripte können den Agent direkt nutzen:
```python
import agent

a = agent.Agent()
a.sync()
for m in a.meilensteine_faellig():
    print(m["projekt"], m["titel"], m["plan"], "überfällig" if m["ueberfaellig"] else "")

a.risiko_anlegen({"titel": "Lieferverzug", "projekt": "Kundenportal 2027",
                  "wahrscheinlichkeit": "hoch", "auswirkung": "hoch"})
```
