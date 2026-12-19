# 05 · Case Study: Restaurant Vierzehn, Lörrach

Restaurant, Café und Bar in Lörrach. Hier wird alles aus diesem Playbook im laufenden Betrieb eingesetzt, bevor es veröffentlicht wird.

[← Zurück zur Übersicht](../README.md)

**Stand: Dezember 2026**

## Die Zahlen

| Bereich | Ergebnis |
|---|---|
| Reservierungen | **1.433** Reservierungen seit Mai 2026, davon **84 %** online über das eigene Widget |
| Gäste-Kommunikation | **4.785** automatische Gäste-Mails |
| Feedback | **104** Gäste-Feedbacks, Schnitt **4,61 von 5** |
| Google-Bewertungen | **41** veröffentlichte KI-Antworten auf Google-Bewertungen |
| Einkauf | **172** Lieferantenrechnungen automatisch ausgelesen, **2.002** Positionen |
| Bots | **601** Bot-Antworten für zusammen **18,86 USD** |
| HACCP | **11** Temperaturfühler, über **360.000** Messwerte |

<!-- TODO: [X] Stunden pro Woche gespart – Wert von Patric eintragen, dann sichtbar machen -->

## Was dahinter steckt

### Reservierungen und Gäste-Mails
Gäste buchen über ein eigenes Reservierungs-Widget auf der Website. Die Gäste-Mails rund um die Reservierung gehen automatisch raus.

### Feedback und Google-Bewertungen
Nach dem Besuch können Gäste Feedback geben. Für Google-Bewertungen entwirft Claude eine Antwort im Ton des Hauses. Ein Mensch liest jede Antwort und veröffentlicht sie selbst. Der Prompt dafür ist der [Schnellstart dieses Playbooks](../02-prompts/gaeste/google-bewertung-beantworten.md).

### Lieferantenrechnungen
Rechnungen werden beim Eingang ausgelesen: Lieferant, Datum, Artikel, Menge, Preis. So werden Preisänderungen sichtbar, ohne dass jemand Zahlen abtippt. Unklare Positionen gehen zur Prüfung an einen Menschen.

### Bots
Interne Assistenten beantworten Fragen aus dem Team und übernehmen kleine Büroaufgaben. Die Zahl oben zeigt, wie wenig das an reinen KI-Kosten ausmacht.

### Temperaturüberwachung (HACCP)
Fühler in den Kühlgeräten und Räumen messen laufend die Temperatur und speichern jeden Wert. Bei Abweichungen kommt eine Meldung aufs Handy. Die Werte dienen als Nachweis für die Eigenkontrolle. Die Verantwortung für die Hygiene bleibt beim Betrieb.

## Was wir gelernt haben

- **Klein anfangen.** Eine Aufgabe nach der anderen, nicht alles auf einmal.
- **Ein Mensch gibt frei.** Nichts geht ungeprüft an Gäste. Das schafft Vertrauen im Team.
- **Daten sauber halten.** Keine Gästedaten in Prompts. Was automatisch läuft, läuft in eigenen Systemen mit klaren Zugriffsrechten.
- **Messen statt schätzen.** Alle Zahlen oben stammen aus den Systemen selbst, nicht aus Schätzungen.

## Für deinen Betrieb

Du willst so etwas auch? → [Erstgespräch buchen](https://naylo.ai/playbook)
