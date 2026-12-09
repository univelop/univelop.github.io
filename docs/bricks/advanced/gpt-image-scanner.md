---
layout: title
title: KI Bilderkennung
parent: Erweiterte Bausteine
grand_parent: Bausteine
nav_order: 34
redirect_from:
    - /docs/record-spec-settings/grand-child-expanded/chatgpt-image-scanner.html
---

Mit dem Baustein _KI Bilderkennung_ kann der Inhalt eines Bildes — z. B. die Kontaktdaten auf einer Visitenkarte oder eine Adresse aus einem Schreiben — automatisch in einen Datensatz übernommen werden.
Der Baustein kann nur in Arbeitsbereichen hinzugefügt werden, in denen die KI-Features aktiviert sind. (Melde dich bei [support@univelop.de](mailto:support@univelop.de), um diese aktivieren zu lassen.)

## Einstellungen

Allgemeine Einstellungen wie Sichtbarkeit und Berechtigungen werden unter [Allgemeine Baustein-Einstellungen](/docs/bricks/common-settings) beschrieben.

1. <span style="color:#0b5394">**Integration**</span>  
   Wähle hier unter _API-Anbindung_ eine **OpenAI-Integration** aus, die du in den Arbeitsbereich-Einstellungen unter [Integrationen](/docs/workspace-settings/integrations) erstellen und konfigurieren kannst. Auswählbar sind nur erfolgreich getestete OpenAI-Integrationen, sowohl eigene als auch die von Univelop verwaltete Integration („Univelop OpenAI“). Über die Integration wird festgelegt, welches KI-Modell das Bild auswertet.  
   Ist keine Integration ausgewählt, zeigt der Baustein im Datensatz nur den Hinweis „Bitte setze alle Einstellungen.“ an.
2. <span style="color:#0b5394">**Bestehende Datei überschreiben**</span>  
   Ist der Schalter aktiv, ersetzt ein neu hochgeladenes Bild das vorhandene Bild. Standardmäßig deaktiviert.
3. <span style="color:#0b5394">**Zoom verbieten**</span>  
   Verhindert, dass das Bild in der Ansicht vergrößert werden kann. Standardmäßig deaktiviert.
4. <span style="color:#0b5394">**Inhalt nicht duplizieren**</span>  
   Beim Duplizieren eines Datensatzes erhält der Baustein standardmäßig das vorherige Bild. Ist der Schalter aktiv, bleibt der Baustein im Duplikat leer.
5. <span style="color:#0b5394">**Größe**</span>  
   Legt unter _Größe und Anordnung im Ausdruck_ fest, wie groß das Bild im [PDF erstellen](/docs/bricks/advanced/print-out)-Baustein angezeigt wird. Zur Auswahl stehen **sehr klein** (2,5 cm), **klein** (5 cm), **mittel** (ca. 7,8 cm, Standard), **groß** (ca. 15,6 cm), **Skalieren** und **Verzerren**.
    - <span style="color:#0b5394">**Breite (cm)**</span> und <span style="color:#0b5394">**Höhe (cm)**</span>  
      Nur bei **Skalieren** oder **Verzerren** sichtbar. Erlaubt sind Werte größer 0 bis 50 cm. Bleibt eines der beiden Felder leer, wird das Seitenverhältnis des Bildes beibehalten.

Welche Bausteine aus dem Bild ausgefüllt werden, wird über die Tooltips bzw. KI-Beschreibungen der einzelnen Bausteine im Datensatz gesteuert (siehe Einrichtung).

## Einrichtung

Die KI berücksichtigt nur Bausteine, die einen **Tooltip** oder eine **KI-Beschreibung** haben. Ist beides gesetzt, wird die KI-Beschreibung verwendet. Der Text dient der KI als Erklärung, welche Information aus dem Bild in den jeweiligen Baustein gehört, z. B. „Trage hier die Telefonnummer von der Visitenkarte ein.“ Bei ähnlich benannten Bausteinen sollten die Texte deutlich unterscheidbar formuliert sein.

Die unterstützten Bausteine sind dieselben wie bei der [KI Spracherkennung](/docs/bricks/advanced/gpt#unterstützte-bausteine).

## Funktionsweise

1. Der Benutzer nimmt ein Foto auf oder lädt ein Bild hoch. Die Auswertung startet danach automatisch.
2. Die KI erhält das Bild, den aktuellen Datensatz, die Tooltips bzw. KI-Beschreibungen der Bausteine sowie bis zu 10 weitere Datensätze der Liste als Beispiele.
3. Die Antwort der KI wird ohne Rückfrage in die Bausteine übernommen und der Datensatz wird gespeichert. Bereits ausgefüllte Felder können dabei überschrieben werden. Befüllt werden nur Bausteine, die der Benutzer bearbeiten darf.
4. Anschließend bewertet der Benutzer das Ergebnis mit Daumen hoch oder runter. Bis zur Bewertung ist der Baustein gesperrt, auch nach einem Neuladen.

## Hinweise

- Es kann nur ein Bild pro Baustein hochgeladen werden. Das Bild bleibt im Baustein gespeichert.
- Unterstützte Formate sind JPG, JPEG, PNG, GIF, TIFF und HEIC (HEIC nicht im Browser).
- Jede Auswertung verbraucht KI-Credits.
- Die Qualität der Erkennung hängt von der Bildqualität und der Klarheit der Tooltips bzw. KI-Beschreibungen ab.
- Der Baustein ist in geteilten Listen nicht verfügbar.

## Verwandte Bausteine

- [KI Spracherkennung](/docs/bricks/advanced/gpt) — Für die Befüllung eines Datensatzes aus Sprache oder Text
- [Bild Upload](/docs/bricks/input/image-picker) — Für das Hochladen von Bildern ohne KI-Auswertung
- [Frag KI](/docs/workflows/advanced/ask-ai) — Workflow-Schritt für einzelne KI-Anfragen
