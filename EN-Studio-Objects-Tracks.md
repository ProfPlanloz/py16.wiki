[Deutsch](DE-Studio-Objekte-Strecken) · [English](EN-Studio-Objects-Tracks) · [Wiki / Home](Home)

# Studio: objects, spawn points and Mode 7 tracks

Object Studio (since 1.8) and Mode 7 Studio (since 1.9) produce metadata in addition to graphics. They edit copies of imported maps; original map changes are not automatically synchronized.

## Object Studio

1. Choose **Demo**, **Use current layers**, **Use current tilemap** or **Open map**.
2. Choose **Place object** and type, then click the map. Use **Select / move** to select and drag. Optionally enable 8×8 snapping, zoom and layer visibility.
3. Edit ID, type, X/Y, W/H and JSON properties. **Apply changes** commits, **Discard** cancels. IDs must be unique, max. 64 ASCII characters, starting with letter/underscore; objects cannot be outside the map.
4. **Save object project** saves `.p16objects` with an embedded map copy; **Object data JSON** exports metadata and **Save map copy** exports graphics as `.p16layers`.

| Types | Use (defined by the game) |
| --- | --- |
| `player_spawn`, `enemy_spawn`, `npc` | Starting positions and characters |
| `door`, `item`, `trigger` | Interaction, collecting, events |
| `checkpoint`, `waypoint`, `custom` | Paths and custom logic |

X/Y are top-left world pixel coordinates, W/H are positive pixel sizes. Up to 2048 objects. Example object in exported `objects` list:

```json
{"id":"exit_east","type":"door","x":496,"y":160,"w":16,"h":24,"properties":{"target":"next_level"}}
```

## Mode 7 Studio

1. Import demo (64×64 tiles) or ground layer from a tilemap/layer project. Max. 128×128 native cells; only selected layer is copied.
2. **Paint surface** labels `road`, `grass`, `sand`, `wall`, `boost`, `ice`, `water`. **Paint graphic tile as well** optionally paints graphics too. Surface classification does not change sprite flags.
3. **Place race point** places `race_start`, `checkpoint` or `waypoint`. Position in world pixels, radius 1–128 pixels, heading in degrees (0 right, 90 down, clockwise). Set checkpoint/waypoint order; up to 512 points.
4. **Native validation** checks graphics budget and compatibility, warns about missing points, for example; it does not check whether the track is drivable or closed.
5. **Save track** saves `.p16track`; **Export track assets** creates `track_assets/` containing `ground.p16tilemap`, `ground.p16tileset`, `ground.png` and `track.json`.
6. In Native export assign graphics to the layer indicated by `ground_layer`. Game code must separately read `track.json` and implement race logic. It is not automatically embedded in the cartridge.

A game can read `surface_rows[y // 8][x // 8]` after bounds checking and converting positions to integers. Convert headings to radians for `py16.mode7` and check conventions. [Racing game](EN-Mode7-Racer) · [Studio README](https://github.com/ProfPlanloz/py16_studio/blob/main/README.md)
