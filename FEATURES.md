# Nova Client 1.8.0 – Feature-Liste

*(Fabric, Minecraft 1.21.4, nur Optik – keine Cheats)*

## Alle Features (Stand 1.8.0)

### Knife-Rework (NEU 1.8.0)
- **5 Messer** (Taste **N**): Butterfly, Karambit, Bayonet, Tanto, Kunai – komplett prozedural, mit abgeschrägten Klingen (Schneide / Fase / Rücken), Rillen, Griffen mit Rippen / Wicklung / Nieten, Parierstange und Fingerring
- **Besseres Licht**: Flat-Shading mit Lichtrichtung, Glanzpunkt und einem Glanzstreifen, der über die Klinge wandert
- **6 Finishes** (Shift+N): Theme, Steel, Fade, Gold, Blackout, Chroma (Regenbogen animiert)
- **Sauberere Animationen** (framerate-unabhängig): weiches Ziehen, **3er-Schlagkombo** (Diagonal, Rückhand, Stich), Kamera-Sway, Lauf-Wippen, Sprint-Neigung, Atmen
- **Slash-Trail**: ausblendendes Band hinter der Klinge beim Schlagen
- **Eigene Inspect-Animation pro Messer** (F); Wechsel von Modell / Finish spielt sie direkt ab
- Menü (Player-Tab): Knife, Knife model, Knife finish, Slash trail, Knife sway

### HUD
- **Status-Leiste**: Ping, Server, FPS, Name, Uhrzeit
- **Music-Widget**: „Now Playing“ aus Windows (nur Anzeige, nur Windows)
- **Keybinds-Widget**: zeigt deine echten (umgebundenen) Tasten
- **Speed**, **Health/Food-Balken**, **Keystrokes (WASD)**
- **Armor-Widget** mit Haltbarkeit, **Effects-Widget** mit Restzeit
- **Neues HUD (1.7.0)**: einzelne runde Slot-Kacheln statt großer Platte, gleitende Akzent-Auswahl, Pick-up-Pop beim Aufsammeln, rotes Warnleuchten bei fast kaputtem Item, optionale Slot-Nummern, Offhand als eigenes Widget
- **Stat-Zeile (NEU)**: Rüstung / Leben / Hunger mit Zahlen, Sättigungs- und Absorptions-Linie, „Ghost“-Schaden-Spur, XP-Balken mit Level, Luft-Balken nur unter Wasser (ersetzt die Vanilla-Icons)
- **Inventar-Screen im Nova-Stil (NEU)**: Theme-Panel statt Vanilla-Textur, runde Slot-Kacheln, Info-Karte rechts (Rüstung, Leben, Hunger, Level, freie Slots, Totems/Perlen/Gapples), auch Kisten; Schalter „Inventory“
- **Item-Name-Label (NEU)**: gehaltenes Item mit Gesamtanzahl im Inventar; Hotbar, Offhand, Stats und Label sind einzeln im HUD-Editor verschiebbar
- **HUD-Editor** (U): verschieben, skalieren, Snapping an Mitte/Rand, Pfeiltasten-Feinjustierung, Reset pro Widget / alle
- **Toasts** (Benachrichtigungen mit Countdown), **UI-Klicksounds**

### Welt & Himmel
- **2 Anime-Catgirl-Skies (NEU 1.6.0)**: **Neko Moon** (Nacht, riesiger Mond, Catgirl-Silhouette auf einem Dach, Kirschblüten, Skyline) und **Neko Dream** (Pastell-Dämmerung, zwei Chibi-Catgirls auf einer Mondsichel, Wolken, Glitzer) – 4096x2048, eigene Illustrationen (`tools/gen_neko.py`)
- **16 Skies**: Vanilla, Aurora, Sunset, Nebula, Mono, Rainbow + Textur-Skyboxen Galaxy, Polar, Dusk + **5 neue Theme-Skies (NEU)**: Cosmos, Aurora Night, Twilight, Eclipse, Starfall – hochaufgelöst (bis 4096x2048), Farben kommen live aus deinem Theme, mit driftenden Schichten, funkelnden Sternen und **Sternschnuppen** (Schalter + Rate)
- **Ambient-Partikel**: Schnee, Blizzard, **Regen-Streifen (NEU)**, **Laub (NEU)**, Glut, Blütenblätter, Glühwürmchen; „Outdoor only“ blendet sie unter Dächern aus (Laub bleibt unter Bäumen sichtbar); Menge per Slider; eigene Farbe
- **Auto-Ambient (NEU)**: wählt selbst nach Biom, Wetter und Tageszeit – Regen bei Regen, Schnee/Blizzard in kalten Biomen, Blütenblätter in Cherry-Biomen, Laub im Wald, Glühwürmchen nachts (sanft ein-/ausgeblendet), Glut im Nether; Wechsel werden ~1,5 s entprellt (kein Flackern an Biomgrenzen)
- **Smart-Schalter (NEU)**: macht auch die manuellen Modi umgebungsabhängig – Schnee nur in kalten Biomen, Glühwürmchen nur nachts, Laub nur im Wald, Regen nur bei Regen (aus = altes Verhalten)
- **Overlay** (Farbfilter/Vignette) und **Post-FX-Shader**: Chromatic Aberration, Bloom
- **Hit-Flash**: Hitmarker, Randblitz bei Treffer, rote Vignette bei Schaden

### Spieler
- **Treffer-Effekte (NEU 1.5.0)**: **Hit-FX** (Funken bei deinen Treffern), **Kill-FX** (Burst + aufsteigende Funken + Ringe, wenn dein Ziel stirbt), **Totem-Pop-FX** (grün/goldener Burst bei jedem Totem-Pop) – je einzeln schaltbar
- **Davidstern beim Landen (NEU, Schalter)**: leuchtender, langsam rotierender Davidstern auf dem Boden unter dir bei jeder Landung
- **Davidstern-Crosshair (NEU)**: Crosshair-Stil „Star“, dreht sich (Schalter „Star spin“)
- **Mace-Shockwave (NEU)**: Fall-Treffer mit der Mace löst Bodenringe, Risse, Kuppel, Trümmer, FOV-Stoß und Randblitz aus (Größe per Slider)
- **Glas-Skin & Glas-Rüstung (NEU)**: echte Glasoptik in 8-facher Auflösung (Kantenglanz, Lichtstreifen, Spiegelung, Bläschen); Skin in Theme-Farben oder klar, Rüstung je nach Material
- **Aura**, **Trail** (Partikel / Ribbon / beides), **Jump- & Landing-Ringe**
- **5 Partikelformen**: Stern, Herz, Diamant, Punkt, Quadrat
- **Crosshair**: Cross, Plus, Dot, Circle (Größe, Lücke, Farbe)
- **Zoom** (C halten, Mausrad = Stufe, Cinematic-Kamera)
- **Knife-Skins** (K, 5 Modelle, 6 Finishes, siehe oben) mit Inspect (F), **1.7-Schwert-Pose**

### Cosmetics (13, stapelbar)
- **3 Slots gleichzeitig (NEU)**: **Head** (Halo, Crown, Horns, Cat Ears) + **Back** (Cape, Angel Wings, Dragon Wings, Wings, Fox Tail, Backpack) + **FX** (Orbit, Cloud, Helix) – pro Slot eins, alle Slots zusammen
- **Farbe pro Cosmetic (NEU)**: Rechtsklick auf die Kachel schaltet durch 10 Preset-Farben (oder Theme-Farben); 3D-Modelle und Partikel nutzen die Farbe; Hex-Farben per Config (`cosColor.CAPE=FF8800`)
- **3D-Modelle** (nur Third Person, nur bei dir): Cape, Angel Wings, Dragon Wings, Horns, Cat Ears, Fox Tail, Backpack
- **Partikel**: Halo, Orbit, Crown, Wings, Cloud, Helix
- „Clear all“-Kachel zum Ablegen; alte Configs (ein Cosmetic) werden automatisch in den passenden Slot übernommen

### Themes & Anpassung
- **13 Themes** (Aurora, Dracula, Nord, Gruvbox, Ember, Cyber, Mocha, Tokyo, Rose, Solar, Monokai, Ocean, Custom)
- **Custom-Theme-Editor** (Hex-Farben), Partikel-/Ambient-/Crosshair-Farbe
- **Slider**: Partikeldichte/-größe, Ambient-Menge, Crosshair, Zoom (Rechtsklick = Standardwert)
- **Perf-Modus**: weniger Partikel, kein Glow/Overlay/Post-FX
- Alles wird in `config/nova-client.properties` gespeichert

### Menü & UI (überarbeitet)
- **Loading-Screen (NEU 1.6.0)**: eigener Ladebildschirm beim Joinen von Welten und Servern (Verbinden, Terrain laden, Welt vorbereiten): Theme-Verlauf, Aurora, Schnee, Nova-Logo, Katzenohren-Spinner, Fortschrittsbalken, Servername, Zeit, Tipps; „Cancel“ bleibt nutzbar; Schalter „Loading“ im General-Tab
- **Neues Menü** (RSHIFT): Tabs General / World / Player / Cosmetics / Themes / Custom
- Hover-Beschreibungen, Rechtsklick = zurück, ←/→ und 1–6 wechseln Tabs, merkt sich den letzten Tab, skaliert sich auf kleinen Fenstern
- **Einheitliche UI** (`Ui.java`) für Menü, HUD-Editor, Toasts, Titelscreen
- **Menü-Schnee** auf Titelscreen, Menü, HUD-Editor
- **„Nova Menu“-Button** im Titel- und Pause-Screen
- **Nova-Logo** statt Minecraft-Logo auf dem Titelscreen

### Tasten
RSHIFT Menü · G Sky · **B Ambient** · H HUD · J Keys · V Theme · K Knife · **N Messer-Modell (Shift = Finish)** · F Inspect · C Zoom · U HUD-Editor

### Technik
- Sicherheits-Design: neuere Mixins sind `required: false` – bei anderer Signatur fällt nur das eine Feature aus, das Spiel crasht nicht
- DE + EN Übersetzung der Keybinds

---

## Mögliche neue Features

### Schnell machbar (klein)
1. **HUD-Widgets**: Koordinaten + Blickrichtung + Biom, CPS-Anzeige, Spielzeit, RAM, Combo-Zähler, Item-Zähler (z. B. Pfeile/Totems)
2. **Menü**: Suchfeld, „Auf Standard zurücksetzen“ pro Tab, Tastenbelegung direkt im Nova-Menü
3. **Reduced-Motion-Schalter** (Barrierefreiheit), Farbenblind-Themes, höherer Kontrast
4. **Treffer-Effekte**: Schadenszahlen (Kill- und Totem-Effekt sind seit 1.5.0 drin)

### Mittel
5. **Profile**: Presets speichern, Export/Import als Code zum Teilen
6. **Adaptive Performance**: Partikel automatisch reduzieren, wenn FPS einbrechen
7. **Eigener Hauptmenü-Hintergrund**: Panorama/Bild/Slideshow, Ladescreen im Nova-Style
8. **Themed Chat, Tab-Liste, Scoreboard, Pause-/Inventar-/Optionsmenüs**
9. **3D-Spielervorschau im Menü** mit angelegten Cosmetics
10. **Photo-Modus**: HUD aus, Orbit-Kamera um den eigenen Spieler, Screenshot-Hilfen
11. **Mehr Cosmetics**: Brille, Hüte, Schal, Heiligenschein-3D, Flügel-Varianten, Emotes
12. **Musik-Widget** für Linux (MPRIS) und macOS, Albumcover, Play/Pause-Buttons
13. **Eigene Cape-Textur** (PNG-Import), animierte Capes
14. **Update-Checker** (Modrinth) und Onboarding-Tour beim ersten Start
15. **Mehr Post-FX**: Vignette, Color-Grading (LUT), Tiefenunschärfe, Lens-Flare/God-Rays, Schnee-Ansammlung

### Groß
16. **Cosmetics für andere Spieler sichtbar** (braucht Server/Account-System, Netzwerk-Sync)
17. **Mod-Menu-Integration** + öffentliche API für andere Mods
18. **Mehr Versionen/Loader**: 1.21.5+, NeoForge, Quilt; CI-Build und Modrinth-Release
19. **Replay-Integration**, Item-Modell-Skins (weitere Messer, Schwerter), eigene Sound-Pakete

> Hinweis: Alles in dieser Liste bleibt rein visuell. Minimap, Freecam o. Ä. sind auf vielen Servern verboten – lieber weglassen oder optional machen.
