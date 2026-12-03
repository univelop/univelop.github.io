---
layout: title
title: Release Version 2.9.0
nav_order: 45
parent: Changelog
---

## <span style="color:#0b5394">**Bausteine**</span>

### <span style="color:#0b5394">**Druckvorlage und XML: Pflichtfelder vor dem Erzeugen prüfen**</span>

Die Bausteine Druckvorlage und XML haben die neue Einstellung „Pflichtfelder vor dem Erzeugen prüfen“. Ist sie aktiv, wird der Datensatz beim Klick auf den Baustein wie beim Workflow-Button geprüft: Fehlende Pflichtfelder werden im selben Dialog angezeigt und markiert, bevor das Dokument erzeugt wird.

## <span style="color:#0b5394">**Workflows**</span>

### <span style="color:#0b5394">**Neue Formel: removeMapValue**</span>

Mit der Formel `removeMapValue(map, key)` entfernt ihr einen Schlüssel aus einer Map. Sie ist das Gegenstück zu `setMapValue` und gibt eine Kopie der Map ohne den Schlüssel zurück. Fehlt der Schlüssel oder ist der Wert keine Map, bleibt der Wert unverändert.

![remove map value](/assets/changelog/2-9/remove-map-value.png)

## <span style="color:#0b5394">**Verschiedenes**</span>

### <span style="color:#0b5394">**Kostencenter: Lizenzen und Abonnement selbst verwalten**</span>

Lizenzen reduzieren oder ein Abonnement kündigen erledigt ihr jetzt schnell und einfach selbst, jederzeit im Kostencenter. Die Änderung greift zum Ende des aktuellen Abrechnungszeitraums, bis dahin nutzt ihr alles wie gewohnt weiter. Und falls ihr es euch anders überlegt: Eine geplante Reduzierung oder Kündigung könnt ihr bis dahin ganz einfach wieder zurücknehmen.

![cost center manage licenses](/assets/changelog/2-9/cost-center-manage-licenses.png)

## <span style="color:#0b5394">**Weitere Änderungen**</span>

-   Dropdown-Baustein: In der Listenvorschau wird kein leeres Icon mehr angezeigt, wenn keine Option ausgewählt ist.
-   API v2: Ist bei einer Liste die Option Sekundärschlüssel aktiv, aber kein Schlüssel befüllt, legt ein Upsert jetzt einen neuen Datensatz an, statt einen beliebigen bestehenden zu aktualisieren. Ein PATCH über Sekundärschlüssel liefert in diesem Fall 404.
