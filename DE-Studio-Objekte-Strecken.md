[Deutsch](DE-Studio-Objekte-Strecken) · [English](EN-Studio-Objects-Tracks) · [Wiki / Home](Home)

# Studio: Objekte, Spawnpunkte und Mode-7-Strecken

Object Studio (seit 1.8) und Mode 7 Studio (seit 1.9) erzeugen Metadaten zusätzlich zur Grafik. Sie bearbeiten Kopien der importierten Maps; Änderungen an der ursprünglichen Map werden nicht automatisch synchronisiert.

## Object Studio

1. **Demo**, **Use current layers**, **Use current tilemap** oder **Open map** wählen.
2. **Place object** und Typ auswählen; in Karte klicken. Mit **Select / move** auswählen und ziehen. Optional 8×8-Snapping, Zoom und Layer-Sichtbarkeit nutzen.
3. ID, Typ, X/Y, W/H und JSON-Properties bearbeiten. **Apply changes** übernimmt, **Discard** verwirft. IDs eindeutig, max. 64 ASCII-Zeichen, Start Buchstabe/Unterstrich; keine Objekte außerhalb der Map.
4. **Save object project** speichert `.p16objects` mit eingebetteter Map-Kopie; **Object data JSON** liefert Metadaten und **Save map copy** die Grafik als `.p16layers`.

| Typen | Verwendung (vom Spiel festgelegt) |
| --- | --- |
| `player_spawn`, `enemy_spawn`, `npc` | Startpositionen und Figuren |
| `door`, `item`, `trigger` | Interaktion, Sammeln, Ereignisse |
| `checkpoint`, `waypoint`, `custom` | Pfade und eigene Logik |

X/Y beziehen sich auf die obere linke Ecke in Weltpixeln, W/H auf positive Pixelmaße. Bis zu 2048 Objekte. Beispiel für ein Objekt in der exportierten `objects`-Liste:

```json
{"id":"exit_east","type":"door","x":496,"y":160,"w":16,"h":24,"properties":{"target":"next_level"}}
```

## Mode 7 Studio

1. Demo (64×64 Tiles) oder Ground-Layer aus Tilemap/Layerprojekt importieren. Maximal 128×128 native Zellen; nur der gewählte Layer wird kopiert.
2. **Paint surface** markiert `road`, `grass`, `sand`, `wall`, `boost`, `ice`, `water`. **Paint graphic tile as well** kann gleichzeitig Grafik setzen. Oberflächenklassifikation verändert keine Sprite-Flags.
3. **Place race point** setzt `race_start`, `checkpoint` oder `waypoint`. Position in Weltpixeln, Radius 1–128 Pixel, Heading in Grad (0 rechts, 90 unten, im Uhrzeigersinn). Reihenfolge der Checkpoints/Wegpunkte festlegen; bis zu 512 Punkte.
4. **Native validation** prüft Grafikbudget und Kompatibilität, warnt z. B. bei fehlenden Punkten; prüft nicht, ob die Strecke befahrbar oder geschlossen ist.
5. **Save track** speichert `.p16track`; **Export track assets** erzeugt `track_assets/` mit `ground.p16tilemap`, `ground.p16tileset`, `ground.png` und `track.json`.
6. Grafik im Native export dem in `ground_layer` angegebenen Layer zuordnen. Das Spiel muss `track.json` getrennt lesen und die Rennlogik selbst implementieren. Es wird nicht automatisch in die Cartridge eingebettet.

Ein Oberflächenwert kann im Spiel mit `surface_rows[y // 8][x // 8]` abgefragt werden, nachdem Grenzen geprüft und Positionen zu Ganzzahlen konvertiert wurden. Winkel für `py16.mode7` in Radiant umrechnen und die Konvention prüfen. [Rennspiel](DE-Mode7-Rennen) · [Studio-README](https://github.com/ProfPlanloz/py16_studio/blob/main/README.md)
