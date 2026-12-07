---
title: Credits
nav_order: 17
layout: title
---

Credits sind die Verrechnungseinheit für bestimmte Aktionen in Univelop. Jede Lizenz beinhaltet ein monatlich inkludiertes Credit-Kontingent. Der aktuelle Verbrauch kann im [Kosten-Center](/docs/workspace-settings/billing) der Arbeitsbereich-Einstellungen eingesehen werden.

{: .hint }
Das Kosten-Center steht nur in der produktiven Umgebung (APP) zur Verfügung, nicht in NEXT.

## Credit-Verbrauch

Folgende Aktionen verbrauchen Credits:

| Aktion | Beschreibung |
|---|---|
| **API-Aufrufe** | Jeder Aufruf über die REST-API (V1 oder V2) |
| **Kalenderfreigaben** | Abrufe von Kalenderfreigaben durch externe Kalender |
| **Workflow-Ausführungen** | Ausführung von Workflows auf dem Server |
| **KI-Anfragen** | Nutzung der Bausteine [KI Spracherkennung](/docs/bricks/advanced/gpt) und [KI Bilderkennung](/docs/bricks/advanced/gpt-image-scanner), des Workflow-Schritts [Frag ChatGPT](/docs/workflows/advanced/ask-ai) und des [AI Agent](/docs/tiles/ai-agent-tile). Die Kosten je Modell stehen unter [ChatGPT](/docs/workspace-settings/chatgpt#kosten). |
| **Volltextsuche** | Volltextsuche-Abfragen über Algolia |
| **Sitzungen** | Benutzer-Sitzungen |

## Monatliches Kontingent

Das monatlich inkludierte Credit-Kontingent hängt vom Lizenztyp ab:

| Lizenz | Credits/Monat |
|---|---|
| Admin | 1000 |
| Pro | 500 |
| Light / Light+ | 100 |
| External | 0 |

{: .hint }
Regel-Workflows verbrauchen keine Credits.
