[Deutsch](DE-Inventar-Handel) · [English](EN-Inventory-Trade) · [Wiki / Home](Home)

# Inventar, Gegenstände und Handel

Das [RPG-Beispiel](DE-Quest-RPG) speichert Gegenstände in einem Dictionary, etwa `{'herb': 1, 'potion': 2}`. Die IDs sind unabhängig von der sichtbaren Sprache. `field(default_factory=dict)` sorgt für ein eigenes Inventar pro Spielfigur.

## Transaktionen

| Vorgang | Vorbedingung | Änderung |
| --- | --- | --- |
| Kraut sammeln | Quest aktiv, auf Krautfeld, noch kein Kraut | `herb = 1` |
| Quest abschließen | Auftrag aktiv, Kraut vorhanden | Kraut entfernen, +5 Münzen |
| Trank kaufen | Neben Händler, mindestens 4 Münzen | −4 Münzen, +1 Trank |
| Trank benutzen | Nicht neben NPC, Trankbestand > 0 | −1 Trank |

Prüfe alle Vorbedingungen, bevor du Werte änderst. Fehlgeschlagene Käufe verändern weder Kontostand noch Inventar. Der Trank zeigt nur den Verbrauch; Trefferpunkte und Heilung sind eine Erweiterungsaufgabe. Es gibt keinen Verkaufsdialog und keinen dauerhaften Speicher im Beispiel.

## Ausbauen

Erstelle eine Artikeltabelle mit Preis, lokalisiertem Namen und Effekt. Begrenze Stapelgrößen, prüfe beim Laden nichtnegative Ganzzahlen und speichere ausschließlich Daten, nicht ausführbare Ausdrücke. Verwende [Spielzustand und Speichern](DE-Spielzustand) als ergänzendes Muster (anderes Projekt). Teste exakt vier Münzen, zu wenig Münzen und wiederholte Questerfüllung.
