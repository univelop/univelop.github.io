---
layout: title
title: KI Spracherkennung
parent: Erweiterte Bausteine
grand_parent: Bausteine
nav_order: 33
redirect_from:
    - /docs/record-spec-settings/grand-child-expanded/chatgpt.html
---

Mit dem Baustein _KI Spracherkennung_ kann ein Datensatz anhand einer Sprach- oder Texteingabe automatisch ausgefüllt werden. Die KI ordnet die Inhalte der Eingabe den passenden Bausteinen im aktuellen Datensatz zu und trägt sie dort ein.
Der Baustein kann nur in Arbeitsbereichen hinzugefügt werden, in denen die KI-Features aktiviert sind. (Melde dich bei [support@univelop.de](mailto:support@univelop.de), um diese aktivieren zu lassen.)

## Einstellungen

Allgemeine Einstellungen wie Sichtbarkeit und Berechtigungen werden unter [Allgemeine Baustein-Einstellungen](/docs/bricks/common-settings) beschrieben.

1. <span style="color:#0b5394">**Integration**</span>  
   Wähle hier unter _API-Anbindung_ eine **OpenAI-Integration** aus, die du in den Arbeitsbereich-Einstellungen unter [Integrationen](/docs/workspace-settings/integrations) erstellen und konfigurieren kannst. Auswählbar sind nur erfolgreich getestete OpenAI-Integrationen, sowohl eigene als auch die von Univelop verwaltete Integration („Univelop OpenAI“). Über die Integration wird festgelegt, welches KI-Modell die Eingabe verarbeitet.  
   Ist keine Integration ausgewählt, zeigt der Baustein im Datensatz nur den Hinweis „Bitte setze alle Einstellungen.“ an.

Welche Bausteine die KI ausfüllt, wird über die Tooltips bzw. KI-Beschreibungen der einzelnen Bausteine im Datensatz gesteuert (siehe Einrichtung).

## Einrichtung

Die KI berücksichtigt nur Bausteine, die einen **Tooltip** oder eine **KI-Beschreibung** haben. Ist beides gesetzt, wird die KI-Beschreibung verwendet. Der Text dient der KI als Erklärung, was in den jeweiligen Baustein eingetragen werden soll.

Darin sollte kurz und klar beschrieben werden, was eingetragen werden soll. Beispiele:

- Bei einem _Datensatz_-Baustein für Artikel kann erklärt werden, welchem Muster die Artikelnummer folgt.
- Bei zwei ähnlich benannten Bausteinen sollten die Texte deutlich unterscheidbar formuliert sein.

### Unterstützte Bausteine

Folgende Bausteine können von der KI ausgefüllt werden:

- Textfeld, Nummer, Schalter, Datum
- Zeitspanne, Timer
- Drop-Down, Mehrfach-Auswahl, Segment Auswahl
- Adresse, Abmessungen
- Benutzer, Telefon, E-Mail
- Datensatz, Datensätze, Datensatz-Liste (inklusive der passenden Bausteine in der Unterliste)
- Datensatz sperren, Status, Fortschritt

Nicht unterstützt werden u. a. _Dynamische Datensatz-Auswahl_, _Eingebetteter Datensatz_ und _Geo-Location_.

## Funktionsweise

Im Datensatz besteht der Baustein aus einem Textfeld mit einem Mikrofon- und einem Senden-Button.

1. Der Benutzer spricht über den Mikrofon-Button oder tippt einen Text ein. Die Spracheingabe wird von einer KI in Text umgewandelt und an das Textfeld angehängt. Der Text kann vor dem Senden noch bearbeitet werden.
2. Beim Senden erhält die KI die Eingabe, den aktuellen Datensatz, die Tooltips bzw. KI-Beschreibungen der Bausteine sowie bis zu 10 weitere Datensätze der Liste als Beispiele.
3. Die Antwort der KI wird ohne Rückfrage in die Bausteine übernommen und der Datensatz wird gespeichert. Bereits ausgefüllte Felder können dabei überschrieben werden. Befüllt werden nur Bausteine, die der Benutzer bearbeiten darf.
4. Anschließend bewertet der Benutzer das Ergebnis mit Daumen hoch oder runter. Bis zur Bewertung ist der Baustein gesperrt, auch nach einem Neuladen.

**Tipps für gute Eingaben:**
- Nummern oder IDs verwenden statt Umschreibungen (z. B. `13/BE128431-01` statt „Ein roter Eimer mit 5l").
- Keine Abkürzungen oder umgangssprachliche Formulierungen verwenden.
- Mehr Details führen zu besseren Ergebnissen, solange sie sich auf den Datensatz beschränken.

### Beispiel: Zeiterfassung

| Baustein | Tooltip |
| --- | --- |
| Datum | Trage hier das Datum deiner Arbeitszeit ein. |
| Zeitspanne | Trage hier die Start- und Enduhrzeit ein. Achte darauf, dass sich Arbeitszeiten nicht überschneiden. |
| Mitarbeiter | Trage dich selbst ein. |
| Projekt | Trage das Projekt ein, für welches du die Zeit erfassen möchtest. |
| Art | Trage die Kategorie ein, in welche sich die Arbeit einordnen lässt. |

Mögliche Eingaben:
- „Ich habe heute am Projekt ABC für die Firma XY von 12 bis 18 Uhr gearbeitet"
- „Projekt ABC, Firma XY, 12-18 Uhr, Mitarbeiter Max Mustermann"

## Hinweise

- Der Baustein speichert keinen eigenen Wert. Die Eingabe dient nur zum Ausfüllen der anderen Bausteine.
- Die Sprache der Spracheingabe wird automatisch erkannt; eine Sprachauswahl gibt es nicht.
- Jede Anfrage an die KI verbraucht KI-Credits. Die Umwandlung der Sprache in Text verbraucht keine Credits.
- Der Baustein ist in geteilten Listen nicht verfügbar.
- Die Tooltips bzw. KI-Beschreibungen der Bausteine sind entscheidend für die Qualität der Ergebnisse.

## Verwandte Bausteine

- [KI Bilderkennung](/docs/bricks/advanced/gpt-image-scanner) — Für die Befüllung eines Datensatzes aus einem Bild
- [Frag KI](/docs/workflows/advanced/ask-ai) — Workflow-Schritt für einzelne KI-Anfragen
- [AI Agent (Komponente)](/docs/tiles/ai-agent-tile) — Für einen KI-Assistenten mit Zugriff auf Tools
