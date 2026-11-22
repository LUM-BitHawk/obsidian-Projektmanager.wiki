# Obsidian-Agent Wiki

**Projektmanagement mit Obsidian nach HERMES 2022 und SAFe.** Obsidian-Agent ist ein Open-Source-Werkzeug, das deinen Obsidian-Vault in ein Projekt-Cockpit verwandelt: Projekte, HERMES-Phasen und Freigaben, SAFe Planning Intervals, Risiken nach ROAM, ein Entscheid-Log, Jour Fixes und eine tägliche Übersicht. Es läuft lokal auf deinem Rechner, die Oberfläche öffnest du im Browser unter `http://127.0.0.1:5055`.

Der Quellcode ist offen und kann von allen mit Vorschlägen ergänzt werden, sei es als Idee, Fehlermeldung, Übersetzung oder Pull Request. Wie das geht, steht unter [Mitwirken](Mitwirken).

![Cockpit](https://raw.githubusercontent.com/LUM-BitHawk/obsidian-Projektmanager/main/obsidian-agent-readme/docs/screenshots/cockpit.png)

## Grundprinzip

> **Die Markdown-Dateien im Vault sind die einzige Wahrheit.**
> Der Agent legt Notizen an und liest den Vault ein. Die SQLite-Datenbank ist nur ein Index, der jederzeit neu aufgebaut werden kann. Du arbeitest weiter in Obsidian, auf dem Laptop oder dem Handy.

## Wo finde ich was?

| Seite | Für wen | Inhalt |
|---|---|---|
| [Installation und Einrichtung](Installation-und-Einrichtung) | Alle | Voraussetzungen, Setup unter Windows, macOS und Linux, Konfiguration, Update, Deinstallation |
| [Nutzung und Beispiele](Nutzung-und-Beispiele) | Projektleitung, PMO, RTE | Anwendungsfälle für HERMES und SAFe, Markierungen, Kommandozeile, Dataview-Abfragen |
| [Architektur und Funktionsweise](Architektur-und-Funktionsweise) | Entwickler, Admins | Komponenten, Datenfluss, Datenbank, HTTP-Schnittstellen, Datenformat, Mehrsprachigkeit |
| [Mitwirken](Mitwirken) | Mitwirkende | Entwicklungsumgebung, Übersetzungen, Pakete bauen, Richtlinien |
| [FAQ und Fehlerbehebung](FAQ-und-Fehlerbehebung) | Alle | Häufige Fragen und Lösungen |

## Auf einen Blick

| | |
|---|---|
| **Methoden** | HERMES klassisch, HERMES agil, SAFe, HERMES agil + SAFe, ohne Methode |
| **Plattformen** | Windows 10/11, macOS 11+, Linux |
| **Voraussetzung** | Python 3.10+ (Windows), 3.9+ (macOS/Linux), Obsidian; empfohlen das Community-Plugin Dataview |
| **Sprachen** | Deutsch, English, Français, Italiano, Español, Română |
| **Technik** | Python, Flask, SQLite, Jinja2, reines HTML/CSS/JS ohne Build-Schritt |
| **Daten** | Lokal; kein Konto, keine Cloud, keine Telemetrie |
| **Version** | 2.0.0 |

## Anleitungen in allen Sprachen

[Deutsch](https://github.com/LUM-BitHawk/obsidian-Projektmanager/blob/main/obsidian-agent-readme/docs/Anleitung_de.md) · [English](https://github.com/LUM-BitHawk/obsidian-Projektmanager/blob/main/obsidian-agent-readme/docs/Guide_en.md) · [Français](https://github.com/LUM-BitHawk/obsidian-Projektmanager/blob/main/obsidian-agent-readme/docs/Guide_fr.md) · [Italiano](https://github.com/LUM-BitHawk/obsidian-Projektmanager/blob/main/obsidian-agent-readme/docs/Guida_it.md) · [Español](https://github.com/LUM-BitHawk/obsidian-Projektmanager/blob/main/obsidian-agent-readme/docs/Guia_es.md) · [Română](https://github.com/LUM-BitHawk/obsidian-Projektmanager/blob/main/obsidian-agent-readme/docs/Ghid_ro.md)

