# Recherche der Betriebsdaten

Aufgabe: Für jeden Betrieb in `recherche/batch-N.tsv` (Spalten: id, Name, Ort, Branche, getrennt durch Tabulator) die öffentlichen Geschäftsdaten recherchieren und in `details/dN.json` speichern. N ist die Batch-Nummer aus dem Auftrag.

## Quellen (nur öffentlich erreichbare Seiten)
Firmenwebsite mit Impressum, Gelbe Seiten, Das Örtliche, Das Telefonbuch, Branchenverzeichnisse, IHK-Seiten. Kein LinkedIn, kein Handelsregister-Portal, keine sozialen Netzwerke, kein Auslesen geschützter Bereiche.

## Felder je Betrieb
- `adr`: Straße und Hausnummer, PLZ Ort des Betriebssitzes oder Standorts, wie im Impressum oder Branchenbuch.
- `web`: Adresse der Firmenwebsite, nur wenn sie mit https:// beginnt und eindeutig zum Betrieb gehört.
- `tel`: Geschäftliche Festnetznummer der Firma. Keine privaten Nummern, keine Handynummern von Einzelpersonen.
- `gf`: Name der vertretungsberechtigten Person laut Impressum, Format „Vorname Nachname (Funktion)“, zum Beispiel „Max Mustermann (Geschäftsführer)“. Nur Name und Funktion, sonst nichts über die Person. Mehrere Personen mit Komma trennen, höchstens drei.
- `info`: Ein sachlicher Satz über den Betrieb, zum Beispiel Leistungen, Gründungsjahr oder Standorte, nur wenn die Quelle es nennt. Höchstens 200 Zeichen.
- `ds`: Datum der Recherche, JJJJ-MM-TT.
- `q`: Kurze Quelle, zum Beispiel die Domain.

## Regeln
- Ein Wert kommt nur hinein, wenn er sicher zum richtigen Betrieb gehört (Name und Ort passen). Bei Zweifeln, bei Namensgleichheit mit anderen Firmen oder bei widersprüchlichen Angaben das Feld leer lassen (leerer String). Nichts raten, nichts aus dem Gedächtnis ergänzen.
- Keine Geburtsdaten, keine privaten Adressen, keine Familienangaben, keine Einschätzungen zu Personen.
- Wenn zu einem Betrieb nichts Belastbares zu finden ist, trotzdem einen Eintrag mit leeren Feldern und `ds` anlegen.
- Auf Seiten, die sich nicht abrufen lassen, nicht mit anderen Mitteln umgehen, sondern die nächste Quelle nehmen.

## Format
`details/dN.json` ist ein JSON-Objekt, der Schlüssel ist die id aus der TSV-Datei:
```json
{ "b4": { "adr": "Roderstr. 25, 85055 Ingolstadt", "web": "https://www.beispiel.de", "tel": "0841 123456", "gf": "Max Mustermann (Geschäftsführer)", "info": "Gegründet 1903, Haustechnik.", "ds": "2026-12-03", "q": "beispiel.de/impressum" } }
```
Prüfe, dass die Datei gültiges JSON ist und alle ids der TSV-Datei enthält.

## Speichern
Committe nur `details/dN.json` auf den Zweig main mit der Nachricht „Betriebsdaten Batch N“. Vor dem Push `git pull --rebase` ausführen. Schlägt der Push fehl, bis zu dreimal wiederholen. Keine anderen Dateien ändern.
