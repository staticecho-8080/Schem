# Nova Client (Fabric, Minecraft 1.21.4) - visuals only, no cheats

Full feature list + ideas: see FEATURES.md

Build: JDK 21 + Gradle 8.11+ -> `gradle wrapper` (once) -> `./gradlew build`.
Jar: build/libs/nova-client-1.8.0.jar -> mods folder (needs Fabric Loader + Fabric API).

Keys: RSHIFT menu | G sky | B ambient particles | H HUD | J keystrokes | V theme | K knife | N next knife model (Shift+N = next finish) | F inspect (knife on + weapon in hand) | C zoom (hold, wheel = level) | U HUD editor
Settings are saved to config/nova-client.properties (menu close, key toggles, game exit).

## New in 1.8.0 - Knife rework
- **5 knives** (Player tab -> "Knife model", key **N**): **Butterfly**, **Karambit**, **Bayonet**, **Tanto**, **Kunai**. All procedural, no textures. Beveled blades with real edge / bevel / spine faces, fullers, tube handles with ribs / wraps / rivets, guards, finger rings.
- **Better lighting**: every face is flat-shaded with a light direction, has a specular glint, and a soft sheen sweeps over the blade (faster during inspect).
- **6 finishes** (new feature, "Knife finish", **Shift+N**): Theme, Steel, Fade (accent -> accent 2 along the blade), Gold, Blackout (glowing theme-colored edge), Chroma (animated rainbow).
- **Cleaner animations** (frame-rate independent): smooth draw, **3-hit swing combo** (diagonal slash, reverse slash, stab) with windup / strike / recover, camera sway, walk bob, sprint tilt, idle breathing. Switch "Knife sway" off for a static knife.
- **Slash trail** (toggle "Slash trail"): fading ribbon behind the blade while you swing (needs Perf off).
- **Own inspect per knife** (F): butterfly fan + flip, karambit finger spin, bayonet roll + flip catch, tanto slow display with a sweeping glint, kunai ring spin + throw flip. Switching model / finish plays the inspect right away.
- New config keys: `knifeModel`, `knifeFinish`, `knifeTrail`, `knifeSway`. Everything is visual only.
- Tuning: swing poses are `COMBO_W` / `COMBO_S` and the inspect timelines are in `inspectPose()` (`KnifeRenderer.java`).
- Not tested in-game yet: values are tuned by eye, so adjust the poses if a swing clips the camera.

## New in 1.6.0
- **2 anime catgirl skyboxes** (World tab -> Sky, or key G): **Neko Moon** (night: huge moon, catgirl silhouette on a rooftop, sakura petals, city skyline) and **Neko Dream** (pastel dusk: two cel-shaded chibi catgirls on a crescent moon, clouds, sparkles). 4096x2048, fixed colors (not theme-tinted), they turn slowly with the day like the other skies. The art is original and procedural: `tools/gen_neko.py <out_dir> [--preview]` (python3 + numpy + scipy + Pillow) regenerates both PNGs and writes `_prev_*.png` test views. Note: the sky list grew by two entries, so a saved `sky=` index from 1.5.0 for Cosmos..Starfall moves by 2.
- **Nova loading screen** (General tab: "Loading"): replaces the look of the screens shown while joining - connecting to a server, loading terrain, preparing a singleplayer world. Themed gradient + aurora + snow, Nova logo, cat-ear spinner, progress bar, server name / "Singleplayer", elapsed time, rotating tips. The vanilla Cancel button stays on top and works. Implemented in `Loading.java` without mixins (Fabric screen events).

## New in 1.5.0
- **Hit FX**: sparks burst from the target on your own hits (Player tab, "Hit FX").
- **Kill FX**: when a target you hit in the last 4 s dies: spark burst, rising soul sparks, expanding rings, short edge flash ("Kill FX").
- **Totem pop FX**: green / gold spiral burst + rings whenever a totem pops - yours or anyone else's ("Totem FX"). Needs the new `StatusMixin` (optional mixin, `require = 0`: if the signature differs on your build, only these two effects stay off).
- **Land star** (off by default): a glowing, slowly turning Star of David appears flat on the ground under you every time you land (bigger after longer falls). Toggle "Land star".
- **Star of David crosshair**: Crosshair style **Star** (size / gap / color sliders apply). "Star spin" toggles the rotation.
- All new options are saved in `config/nova-client.properties` (`hitFx`, `killFx`, `totemFx`, `landStar`, `starSpin`).

## New in 1.4.0
- **5 new themed skyboxes** (World tab -> Sky, or key G): **Cosmos**, **Aurora Night**, **Twilight**, **Eclipse**, **Starfall**. They are built from high-res grayscale layers (nebula + stars 4096x2048, aurora / clouds / corona 2048x1024) that are **tinted with your theme colors at runtime** - every theme gets a matching sky, the particle color override applies too. Layers drift slowly, stars twinkle, and **shooting stars** cross the sky (toggle + rate in World / Custom). All sky textures now use linear filtering (sharper, no blocky stars).
- **Mace smash shockwave** (Player/World: "Mace FX"): attack with a mace while falling -> expanding ground rings, radiating cracks, translucent dome, flying debris, FOV punch and an edge flash. Size follows the fall distance (slider "Shockwave size"). Visual only, for your own hits.
- **Glass skin / glass armor** (Player: "Glass" = Off / Skin / Armor / Both, "Glass tint" = Theme / Clear): 8x-resolution glass textures (bright beveled rims, refraction outline, specular streaks, sky reflection, bubbles). Skin follows the theme (12 theme variants + clear); armor is glass in the color of its material (diamond = cyan, gold = amber, netherite = smoky ...). Only your own player, third person (F5). First-person arm stays normal.
- Safety: the two glass mixins live in the optional mixin config (`require = 0`) - if a signature differs on your build, only glass does nothing.
- Regenerating textures: the sky layers and glass PNGs are procedural; generator scripts are in `tools/` (python3 + numpy + scipy + Pillow): `gen_layers.py <out>` and `gen_glass.py <Theme.java> <out>`.

## New in 1.3.0
- **Stackable cosmetic slots**: wear one **Head** (Halo, Crown, Horns, Cat ears) + one **Back** (Cape, Angel/Dragon wings, Particle wings, Fox tail, Backpack) + one **FX** (Orbit, Cloud, Helix) at the same time. Click = wear / take off, **right click = color** (10 presets or theme). Per-cosmetic colors also work for the 3D models; exact hex via config (`cosColor.CAPE=FF8800`). Old single-cosmetic configs are migrated.
- **Ambient variants**: new **Rain** (long streaks) and **Leaves** (green -> yellow -> orange, flutter) modes, plus **Auto**: picks by biome, weather and time of day - rain while it rains, snow / blizzard in cold biomes, petals in cherry biomes, leaves in forests, fireflies at night (fade in/out smoothly), embers in the Nether. Biome changes are debounced (~1.5 s).
- **Smart** switch (World tab): also gates the manual modes - snow only in cold biomes, fireflies only at night, leaves only in forests, rain only while it rains, petals only in cherry / flower / meadow biomes. Off = old behavior.
- Decision logic is in `AmbientLogic.java` (plain Java, unit-tested: 42 cases for biomes / weather / day-night).

## New in 1.2.0
- **Ambient particles** (`Ambient.java`): snow, blizzard, embers, petals, fireflies floating around you (key B, menu: World). Snow fades out under roofs ("Outdoor only").
- **Menu snow** on title screen, Nova menu and HUD editor (Menu FX).
- **6 new cosmetics**: Cloud, Helix (particles) and Horns, Cat ears, Fox tail, Backpack (3D).
- **New menu**: tabs General / World / Player / Cosmetics / Themes / Custom, hover descriptions, right click = back, arrow keys + 1-6 switch tabs, auto-scales on small windows, remembers last tab.
- **Unified UI** (`Ui.java`): menu, HUD editor, toasts, title screen share one look. "Nova Menu" button on title + pause screen.
- **HUD editor**: snapping to center/edges (ALT = off), arrow-key nudge, hint bar. Keybinds widget shows your real (rebound) keys. Toasts de-duplicate and show a countdown.

## New in 1.1.0
- **Texture skyboxes**: Galaxy, Polar, Dusk (`assets/nova/textures/sky/*.png`, equirectangular 2:1, tileable - replace with your own).
- **Hotbar** with glow frame + sliding highlight + offhand, **Armor HUD**, **Effects HUD**.
- **HUD editor** (U / menu): drag = move, wheel = scale, right click = reset widget, R = reset all.
- **Menu tab "Custom"**: sliders (particle density/size, crosshair size/gap, zoom), hex colors, theme editor (theme "Custom").
- **Title logo**: Nova wordmark replaces the vanilla logo (`LogoMixin`).
- **Real 3D cosmetics**: Cosmetic = CAPE / ANGEL / DRAGON (own player, third person).
- **Extras**: zoom, custom crosshair + hit marker, hit/damage flash, toasts, UI click sounds, 1.7 sword block pose.
- **Post shaders**: Post FX = CHROMA (chromatic aberration) / BLOOM, real GLSL via the vanilla post-effect pipeline.

## Safety design
Core mixins (`nova.mixins.json`) are required. All newer mixins live in `nova-extras.mixins.json` with `required: false`
and `require = 0`: if a mapping/signature differs on your build, that single feature silently does nothing instead of crashing the game.
Check `logs/latest.log` for "Mixin ... failed" lines to see which one.

## Tuning
- 1.7 sword pose: constants at the top of `OldAnim.java`.
- Post shaders: `assets/nova/post_effect/*.json`, `assets/nova/shaders/post/*.fsh`.
