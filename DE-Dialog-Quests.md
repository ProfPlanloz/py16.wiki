[Deutsch](DE-Dialog-Quests) · [English](EN-Dialogue-Quests) · [Wiki / Home](Home)

# Dialoge und Quest-Systeme

In [Das Kräuter-Abenteuer](DE-Quest-RPG) wird ein Quest-Zustandsautomat eingesetzt. Ein NPC ist an einer festen Rasterposition; `near()` erlaubt Interaktion nur bei Manhattan-Distanz 1. Diagonale Nachbarschaft zählt nicht. `btnp('z')` löst genau einen Interaktionsversuch pro neuem Tastendruck aus.

| Zustand | Voraussetzung | Aktion | Folgezustand |
| --- | --- | --- | --- |
| `new` | Neben G | Auftrag erklären | `active` |
| `active` | Kraut fehlt | Hinweis anzeigen | `active` |
| `active` | Kraut vorhanden | Entfernen, 5 Münzen vergeben | `done` |
| `done` | Neben G | Dank anzeigen | `done` |

Die Belohnung ist an den Zustandswechsel gebunden. Das verhindert mehrfaches Kassieren. Das Kraut kann erst nach Annahme der Quest gesammelt werden. Dialogtexte sind kurze Statusmeldungen, kein verzweigter Dialogbaum. Bei größeren Spielen verwende stabile NPC-IDs, Übersetzungsschlüssel und eine Liste möglicher Antwortaktionen. Halte Logik unabhängig von `draw()`.

## Übung

Erweitere die Quest um eine zweite Stufe (z. B. Übergabe an einen zweiten NPC). Teste vor und nach jedem Übergang die Gegenstände, die Münzen und den Zustand. Ein NPC muss auch nach der Quest ansprechbar bleiben. Für längere Texte setze Zeilenumbrüche oder begrenze die sichtbare Textlänge.

Weiter: [Inventar und Handel](DE-Inventar-Handel), [Lokalisierung](DE-Lokalisierung).
