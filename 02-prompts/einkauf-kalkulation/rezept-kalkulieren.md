# Rezept kalkulieren und Verkaufspreis prüfen

**Wofür:** Den Wareneinsatz pro Portion ausrechnen und prüfen, ob dein Verkaufspreis noch passt.
**Du brauchst:** das Rezept mit Mengen, deine aktuellen Einkaufspreise, deinen Ziel-Wareneinsatz.
**Zeit:** 5 Minuten pro Gericht

## Prompt

```
Kalkuliere ein Gericht für [NAME DEINES BETRIEBS].

Gericht: [NAME]
Portionen, die das Rezept ergibt: [ANZAHL]
Zutaten mit Menge (bitte mit Einheit):
"""
[z. B. Linsen 500 g, Karotten 400 g, Kokosmilch 400 ml, ...]
"""
Meine Einkaufspreise (netto):
"""
[z. B. Linsen 2,80 €/kg, Karotten 1,20 €/kg, Kokosmilch 1,90 € pro 400-ml-Dose, ...]
"""
Ausbeute/Verlust: [z. B. Karotten 15 % Schälverlust, oder „keine Angabe"]
Ziel-Wareneinsatz: [z. B. 30 %]
Aktueller Verkaufspreis (brutto): [PREIS] €
Mehrwertsteuersatz für dieses Gericht: [SATZ, bitte selbst prüfen]

Aufgabe:
1. Tabelle: Zutat, Menge, Preis pro Einheit, Kosten im Rezept. Rechne Einheiten sauber um.
2. Wareneinsatz pro Portion (netto), inklusive Verlust, wenn angegeben.
3. Aktueller Wareneinsatz in % vom Netto-Verkaufspreis.
4. Empfohlener Brutto-Verkaufspreis für den Ziel-Wareneinsatz, gerundet auf einen sinnvollen Kartenpreis.
5. Die drei teuersten Zutaten und je eine Idee, wie man sie ohne Qualitätsverlust günstiger machen kann.
Zeig alle Rechenschritte. Wenn ein Preis fehlt, rechne nicht mit einer Schätzung, sondern frag nach.
```

## Beispiel

**Ergebnis (Auszug):**
Rechenbeispiel mit ausgedachten Preisen: Linsen-Curry, Kartenpreis 12,90 € brutto, Mehrwertsteuer im Beispiel 7 %.

> Wareneinsatz pro Portion: 4,20 € netto
> Aktueller Wareneinsatz: 34,8 % vom Netto-Verkaufspreis (12,06 €), Ziel: 30 %
> Empfohlener Kartenpreis: 14,90 € brutto (Wareneinsatz dann rund 30 %)

## Tipp aus dem Betrieb

Kalkuliere jedes Gericht neu, wenn bei einer der drei teuersten Zutaten der Einkaufspreis spürbar steigt. Bei Vierzehn fällt das über die Preiswarnung im Einkauf auf. Ohne System hilft eine feste Erinnerung einmal im Quartal.
