# Prämienshop RA Feldkirch

Einfache Bestellseite für das Prämienmodell: Mitglieder tauschen ihre gesammelten Punkte gegen Artikel ein und schicken die Bestellung per E-Mail ab.

**Zum Shop:** https://ork-v.github.io/Praemienmodell/

## So funktioniert es

1. Vorname, Nachname, Dienstnummer und die verfügbaren Punkte lt. Mail eintragen.
2. Artikel auswählen, bei Schuhen und Bekleidung mit Größe. Die Restpunkte werden laufend berechnet, zu teure Artikel sind gesperrt.
3. Auf „Senden“ klicken. Das E-Mail-Programm öffnet sich mit der fertigen Bestellung.
4. Die E-Mail dort abschicken. Erst dann ist die Bestellung unterwegs.

Öffnet sich keine E-Mail, lässt sich der Bestelltext auf der Seite kopieren.

## Gut zu wissen

- Die Punkte trägt jedes Mitglied selbst ein. Der Shop prüft sie nicht, sie müssen beim Bearbeiten der Bestellung abgeglichen werden.
- Es gibt keine Datenbank. Die Eingaben bleiben im Browser, bis der Tab geschlossen wird, und stehen sonst nur in der E-Mail.

## Artikel ändern

Alles steht in der Datei `index.html`, im Abschnitt **HIER ANPASSEN**:

| Was | Wo |
|---|---|
| Empfänger der Bestellungen | `EMPFAENGER` |
| Höchste Punktezahl im Startformular | `MAX_PUNKTE` |
| Punkte eines Artikels | `punkte:` beim Artikel |
| Name oder Zusatztext | `name:` und `info:` |
| Größen | `groesse:`, weglassen wenn keine nötig ist |
| Kategorie im Filter | `gruppe:` |
| Artikel entfernen | die ganze Zeile löschen |
| Reihenfolge ändern | die Zeilen verschieben |

Beispiel:

```js
{id:"a7", name:"Leatherman Raptor Rescue", info:"Farbe: schwarz", punkte:120, gruppe:"Werkzeug und Diagnostik"},
```

- Die Artikelnummern ergeben sich automatisch aus der Reihenfolge.
- Mit `punkte:null` wird ein Artikel angezeigt, ist aber nicht bestellbar.
- Die `id` nicht ändern, sie verbindet den Artikel mit seinem Bild.
- Für einen neuen Artikel eine eigene `id` vergeben und das Bild unter derselben `id` bei `BILDER` eintragen (als Data-URI).

## Veröffentlichung

Die Seite läuft über GitHub Pages (Branch `main`, Ordner `/`). Jede Änderung auf `main` ist nach wenigen Minuten online. Wird das Repository umbenannt, ändert sich auch die Adresse des Shops.
