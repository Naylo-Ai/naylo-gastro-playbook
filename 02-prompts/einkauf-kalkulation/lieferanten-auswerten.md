# Lieferanten auswerten

**Wofür:** Herausfinden, welche Artikel teurer geworden sind, wo du zu viel zahlst und bei welchem Lieferanten sich Nachverhandeln lohnt.
**Du brauchst:** Rechnungen der letzten 3–6 Monate als PDF, Foto oder Tabelle (Excel, CSV).
**Zeit:** 10 Minuten statt eines Nachmittags

## Prompt

```
Du bist mein Einkaufs-Controller. Ich führe [NAME DEINES BETRIEBS], ein [ART].
Ich lade dir Rechnungen bzw. eine Tabelle meiner Einkäufe hoch, Zeitraum: [VON] bis [BIS].
Lieferanten: [z. B. Großhändler A, Bäcker B, Getränkehändler C]

Aufgabe:
1. Lies alle Positionen aus: Datum, Lieferant, Artikel, Menge, Einheit, Einzelpreis, Gesamtpreis.
   Vereinheitliche gleiche Artikel mit leicht unterschiedlichem Namen und sag mir, welche du zusammengelegt hast.
2. Top 10 Ausgaben nach Gesamtbetrag im Zeitraum, als Tabelle.
3. Preisentwicklung: alle Artikel, deren Einzelpreis um mehr als [10] % gestiegen ist, mit altem Preis, neuem Preis, Datum und Lieferant.
4. Gleicher Artikel bei verschiedenen Lieferanten: wo kaufe ich denselben Artikel unterschiedlich teuer ein?
5. Auffälligkeiten: doppelte Rechnungen, ungewöhnliche Mengen, Artikel mit Preis 0, unklare Positionen.
6. Am Ende: drei konkrete Handlungen mit geschätzter Ersparnis pro Monat, nur auf Basis der Zahlen aus meinen Rechnungen.

Wichtig:
- Rechne mit Nettopreisen, wenn sie auf der Rechnung stehen, und sag, wenn du Brutto annehmen musstest.
- Achte auf Einheiten (kg, Stück, Karton, Kolli). Vergleiche nur gleiche Einheiten und gleiche Packungsgrößen.
- Pfand, Leergut, Fracht und Rabatte gehören nicht in die Preisentwicklung. Weise sie getrennt aus.
- Ein Preissprung von mehr als 100 % ist fast immer ein Einheiten- oder Lesefehler (z. B. Stückpreis gegen Kartonpreis). Setz ihn nicht in die Preisentwicklung, sondern auf die Liste „Bitte prüfen".
- Saisonware (Beeren, Spargel, Kürbis) markierst du als saisonal, damit ich normale Schwankungen nicht für Preiserhöhungen halte.
- Erfinde keine Marktpreise. Wenn du etwas nicht sicher lesen kannst, schreib es in eine Liste „Bitte prüfen".
```

## Beispiel

Echte Einkaufsdaten von Restaurant Vierzehn, Juni bis Dezember 2026, Lieferant anonymisiert.

**Ergebnis (Auszug Preisentwicklung):**

| Artikel | Lieferant | Alt | Neu | Änderung |
| --- | --- | --- | --- | --- |
| Rote Zwiebeln, gewürfelt, 1 kg | Großhändler A | 3,49 € (Juni) | 5,49 € (Nov.) | +57 % |
| Vanillinzucker, 1 kg | Großhändler A | 6,29 € (Aug.) | 9,64 € (Okt.) | +53 % |

**Bitte prüfen (Auszug):**

| Artikel | Alt | Neu | Warum prüfen |
| --- | --- | --- | --- |
| Himbeeren 125 g | 0,40 € | 2,29 € | +473 %: vermutlich unterschiedliche Einheit, außerdem Saisonware |
| Pfand | 0,13 € | 0,84 € | Pfand gehört nicht in die Preisentwicklung |

> Handlung 1: Rote Zwiebeln und Vanillinzucker bei einem zweiten Lieferanten anfragen. Beide sind in fünf Monaten um mehr als die Hälfte teurer geworden.

## Tipp aus dem Betrieb

Bei Vierzehn werden alle Lieferantenrechnungen automatisch ausgelesen, bisher 172 Rechnungen mit über 2.000 Positionen. Ab 10 % Preisanstieg kommt eine Warnung. Den Anfang macht aber genau dieser Prompt: einmal im Monat Rechnungen rein, Auswertung raus.
