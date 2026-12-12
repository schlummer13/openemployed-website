# openemployed.de

Webseite und komplettes Online-Handbuch von [OpenEmployed](https://github.com/schlummer13/openemployed): selbst gehostete Buchhaltung, Rechnungen, Lohn, Terminkalender, Niederlassungen, Open Banking und Steuern für Einzelunternehmen (inkl. Kleinunternehmer § 19 UStG), Freiberufler, GbR, UG und GmbH.

Die Seite ist rein statisch: HTML und CSS, ohne externe Schriften, Skripte oder Tracker (strikte CSP ohne Inline-Skripte oder Inline-Styles).

| Datei / Route | Zweck |
|---|---|
| `index.html` (`/`) | Startseite mit Funktionsübersicht, Handbuch-Einstieg, Entwickler-Vorstellung & FAQ |
| `handbuch.html` (`/handbuch`) | Zentrale Handbuch- & Tutorial-Übersicht inkl. Begriffs-Glossar |
| `tutorial-erste-schritte.html` (`/tutorial-erste-schritte`) | Kapitel 01: Installation, Ersteinrichtung, alle 5 Rechtsformen, § 19 UStG, EÜR & Ist-Versteuerung |
| `tutorial-kalender-rechnungen.html` (`/tutorial-kalender-rechnungen`) | Kapitel 02: Terminkalender (1-Klick- & Sammelrechnung), Vertrieb, XRechnung/ZUGFeRD, Peppol & Documenso |
| `tutorial-niederlassungen.html` (`/tutorial-niederlassungen`) | Kapitel 03: Mehrere Niederlassungen unter einer Firma, Standort-Controlling & Standort-BWA |
| `tutorial-buchhaltung-banking.html` (`/tutorial-buchhaltung-banking`) | Kapitel 04: SKR03/SKR04, Belegpostfach & lokale KI, Open Banking (N26, Revolut, Qonto), Wise, FinTS, SEPA & DATEV |
| `tutorial-lohn-personal.html` (`/tutorial-lohn-personal`) | Kapitel 05: Lohnabrechnung (BMF-PAP), Midijob/Dienstwagen/Pfändung, automatische SV-Werte (ITSG-XML/Feed), Stempeluhr & Personal |
| `tutorial-steuern-gobd.html` (`/tutorial-steuern-gobd`) | Kapitel 06: UStVA (Soll/Ist § 20 UStG), ELSTER, Ertragsteuern, Rust-Ledger Hash-Kette, S3 Object Lock & GoBD-Export Z3 |
| `tutorial-automatisierung-betrieb.html` (`/tutorial-automatisierung-betrieb`) | Kapitel 07: Hintergrundjobs, Workflow-Baukasten & Python-Sandbox, REST-API, Rollen/2FA, Backups & Updates |
| `ueber-mich.html` (`/ueber-mich`) | Über den Entwickler Florian Fenzl (`floriancode.de`), Portrait & Motivation hinter OpenEmployed |
| `style.css`, `bilder/` | Designsystem (Light/Dark Mode), Screenshots, Logo & Entwickler-Portrait |
| `.htaccess` | Apache: HTTPS ohne www, URLs ohne `.html`, strenge Sicherheits-Header (CSP), Caching |
| `sitemap.xml`, `robots.txt`, `llms.txt` | Suchmaschinen-Indexierung und strukturierte Übersicht für KI-Assistenten/LLMs |

**Veröffentlichen:** Den Inhalt des Repos auf den Webspace laden (Apache mit `mod_rewrite`). `README.md` und `.git` werden über die `.htaccess` gesperrt.
