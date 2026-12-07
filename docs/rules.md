---
title: Regeln
nav_order: 13
layout: title
---

Regeln ermöglichen ereignisbasierte Automatisierungen innerhalb einer Liste. Von einfachen Hinweismeldungen bis hin zur automatisierten Feldaktualisierung — Regeln reagieren auf bestimmte Ereignisse und führen einen Workflow aus.

Eine Regel besteht aus einem **Trigger** (dem auslösenden Ereignis) und einem **Regel-Workflow** (der Aktion, die bei Eintreten des Ereignisses ausgeführt wird).

## Verwaltung

1. Den [Komponenten-Designmodus](/docs/designmode/component) der gewünschten Liste öffnen
2. Im Tab [Erweitert](/docs/designmode/component/advanced) auf **Regeln verwalten** klicken
3. **Regel-Workflow erstellen** klicken
4. Auf **Trigger hinzufügen** am Start des Workflows klicken
5. Die gewünschte Trigger-Art auswählen
6. Workflow mit Schritten füllen

## Unterstützte Trigger

| Trigger | Auslöser | Bemerkung |
|---|---|---|
| **Datensatz geöffnet** | Ein Datensatz wird in der Benutzeroberfläche geöffnet | Nur lesende Workflow-Schritte zulässig |
| **Liste geöffnet** | Eine Liste wird in der Benutzeroberfläche geöffnet | Nur lesende Workflow-Schritte zulässig |
| **Datensatz erfüllt Bedingungen** | Ein Datensatz wird gespeichert und erfüllt die definierten Bedingungen, die er vorher nicht erfüllt hat | Zusätzlich steht der Schritt **Ändere Datensatz** zur Verfügung |

### Datensatz erfüllt Bedingungen

Der Trigger hat zwei Gruppen von Einstellungen:

1. **Filter** — Legt fest, für welche Datensätze der Trigger überhaupt gilt. Der Filter wird nur gegen den gespeicherten Zustand geprüft.
2. **Bedingungen** — Legen fest, wann der Trigger auslöst. Es muss mindestens eine Bedingung gesetzt sein, sonst wird der Trigger nicht ausgeführt.

Bei jedem Speichern wird verglichen, ob die Bedingungen **vor** der Änderung erfüllt waren und ob sie **jetzt** erfüllt sind. Ausgelöst wird nur beim Übergang von „nicht erfüllt“ zu „erfüllt“:

- Ein neuer Datensatz löst den Trigger aus, wenn er die Bedingungen schon beim ersten Speichern erfüllt — auch wenn das nur durch Standardwerte der Fall ist.
- Solange die Bedingungen erfüllt bleiben, lösen weitere Änderungen den Trigger nicht erneut aus, auch nicht Änderungen an anderen Bausteinen.
- Verlässt der Datensatz die Bedingungen und erfüllt sie später wieder (z. B. Status _Abgeschlossen_ → _Offen_ → _Abgeschlossen_), wird die Regel erneut ausgeführt.
- Bei mehreren Bedingungen zählt nur die Gesamtbedingung. Welcher Baustein sich geändert hat, spielt keine Rolle.
- Änderungen über Workflows (z. B. [Ändere einen Datensatz](/docs/workflows/record-editing/modify-record)), Importe und die API werden genauso behandelt wie Änderungen in der App.

{: .hint }
Datensätze, die die Bedingungen beim Anlegen oder Ändern der Regel bereits erfüllen, lösen den Trigger nicht nachträglich aus. Sie lösen erst aus, wenn sie die Bedingungen einmal verlassen und danach wieder erfüllen.

## Rahmenbedingungen

- Regel-Workflows verursachen **keinen Credit-Verbrauch**
- Lesende Trigger erlauben nur nicht-schreibende Workflow-Schritte
- Bei geteilten Listen können keine Regeln verwaltet werden. Eine Liste mit Regeln kann nicht freigegeben werden.
- Ein Regel-Workflow kann weitere Regeln auslösen. Nach 5 aufeinanderfolgenden Ausführungen wird abgebrochen und die Meldung „Der Regel-Workflow wurde zu oft hintereinander ausgeführt.“ angezeigt.
- Über den Schritt [Starte Workflow](/docs/workflows/structure/start-workflow) kann aus einem Regel-Workflow heraus ein normaler Workflow gestartet werden, in dem alle Schritte verfügbar sind

## Beispiele

- **Warnung bei altem Auftrag:** Trigger "Datensatz geöffnet" → Laufe weiter, wenn `params.record.datum <= subtractYears(now(),2)` → Zeige Nachricht mit Warnung
- **Datum bei Abschluss setzen:** Trigger "Datensatz erfüllt Bedingungen" mit Status = Abgeschlossen → Ändere Datensatz: Datum auf `now()` setzen
