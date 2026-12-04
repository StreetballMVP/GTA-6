# AGENTS.md — GTA VI: Vice Horizon

> Dauerhafte Checkliste für dieses Projekt. **Immer zuerst diese Datei lesen.**
> Ziel: spielbare Open-World-Action-Slice im GTA-Stil für **Samsung Galaxy A05s**
> (Godot 4, **Compatibility / OpenGL**, 720p-Ziel, 60 fps Budget).
> Kein echtes Rockstar-GTA, keine AAA-Produktion: eigenständiges Fan-Projekt.

## 0. Harte Regeln

- [x] Engine: **Godot 4.x**, Renderer **GL Compatibility** (kein Vulkan/Forward+).
- [x] Zielgerät: Galaxy A05s (Mali-G57, 4 GB RAM). Keine 4K-Texturen, kein SSAO/SSIL/Glow.
- [x] Sichtweite: `Camera3D.far = 180.0` + Nebel + `visibility_range_end`.
- [x] Stadt **modular** aus Blöcken/Instanzen aufbauen, keine riesige Map-Datei.
- [x] Auto-Save alle **10 s** nach `user://savegame.json` (atomar, JSON).
- [x] Modelle aus `res://models/` einbinden, **Dateien > 20 MB ignorieren**.
- [x] Fehlende Assets prozedural in GDScript erzeugen (Mesh/Material/Textur).
- [x] Keine externen Plugins, keine Runtime-Downloads im Spiel.
- [x] Alles auf Deutsch (UI), Code/Kommentare Deutsch/Englisch gemischt erlaubt.
- [x] Keine lokale APK bauen (kein Android SDK/Java vorhanden) → GitHub Actions.

## 1. Build-/Test-Kommandos

```powershell
# Projekt öffnen (Godot-Pfad eintragen!)
& "C:\PFAD\ZU\DEINER\godot.exe" --path "D:\04 - Jan\Englisch\The Giver\GTA 6" --editor

# Nur Syntax prüfen (alle Skripte)
& "C:\PFAD\ZU\DEINER\godot.exe" --headless --path "D:\04 - Jan\Englisch\The Giver\GTA 6" --check-only --script res://scripts/gameplay/player.gd

# Import + Projektprüfung
& "C:\PFAD\ZU\DEINER\godot.exe" --headless --path "D:\04 - Jan\Englisch\The Giver\GTA 6" --import
& "C:\PFAD\ZU\DEINER\godot.exe" --headless --path "D:\04 - Jan\Englisch\The Giver\GTA 6" --editor --quit

# Android-Export (nach Installation der Export-Templates + Android SDK)
& "C:\PFAD\ZU\DEINER\godot.exe" --headless --path . --export-debug "Android" build/gta6.apk
```

CI: `.github/workflows/build_apk.yml` (manuell startbar, lädt APK als Artifact).

## 2. Architektur

```
project.godot
scenes/            MainMenu, Intro, Game, Player, Vehicle, HUD, Phone, MapScreen, PauseMenu
scripts/autoload/  game_state, world_clock, model_library, scene_router, police_system, story_director, sfx
scripts/world/     world_builder, house_builder, interior_builder, prop_factory, traffic_system, weather_system
scripts/gameplay/  player, vehicle, vehicle_damage_system, npc, interaction, basketball
scripts/ui/        main_menu, intro, hud, phone, map_screen, pause_menu
art/               icon.png, splash.png, icon.svg, splash.svg
models/            vorhandene lokale Assets (nur lesen!)
```

Autoloads (Reihenfolge wichtig): `GameState`, `WorldClock`, `ModelLibrary`, `Sfx`,
`PoliceSystem`, `StoryDirector`, `SceneRouter`.

## 3. Feature-Checkliste (Ist-Stand)

### Welt & Technik
- [x] Modularer Stadtgenerator (Grid, Straßen, Blocks, Skyline, Neon)
- [x] Haus nach Grundriss (Flur, Bad, Waschraum, Gaming, Schlafzimmer, Küche, Gym, Garage)
- [x] Hecke 1,90 m, Glasfront, Pool + 3 Liegen, Basketballplatz, Garagentor
- [x] Strand, Meer, Wellen-Shader, Schwimmen/Tauchen, Sumpf, Berge, Dörfer
- [x] Flughafen + Runway, Militärbasis, NBA-Arena, Strip Club, Shops
- [x] Zug auf Schiene, begehbare Innenräume via Pocket-Rooms
- [x] Tag/Nacht (20 min / 15 min), Schlafen = Zeitraffer
- [x] Wetter: Sonne, Regen, Gewitter, Nebel, nasse Straßen, Regenschirme
- [x] Wasser-, Feuer- und Rauchsystem (prozedural)
- [x] Auto-Save 10 s, JSON, Bank/Bargeld getrennt

### Gameplay
- [x] Spieler Jason/Lucia/Taylor wechselbar, 3rd/1st Person
- [x] Fahrzeuge: Auto, Tesla, Bike, Boot, Jetski, Heli, Flugzeug, Jet, Panzer (Arcade-Physik)
- [x] Tacho, Hupe, Bremsspuren, Dreck, Alarmanlage, Schlüssel
- [x] Crash-System: Dellen, Scheiben, abfallende Teile, Rauch, Feuer, Explosion
- [x] Waffen: Fäuste, Messer, Pistole, Revolver, AK, Sniper, RPG; Munition; Drive-By
- [x] Kofferraum für große Waffen/Leichen, NPC-Panik, Polizei rufen
- [x] Polizei 1–6 Sterne, Schießen ab 3, Gedächtnis (Outfit/Auto), Flucht
- [x] 1v1-Basketball bis 21 + NBA-Arena-Spiele + Shot-Meter + Moves
- [x] Smartphone: Kamera/Galerie, WhatsApp, Instagram, Lieferando, Taxi, NBA, Karte, Wert-Scan, Apple Pay
- [x] Map mit Zoom, Markern (inkl. Strip Club), Spielerpfeil
- [x] Story-Kapitel, Zufallsereignisse, 10 Easter-Egg-Werbetafeln
- [x] Intro-Kamerafahrt mit Skip, Main Menu, Pause, HUD, Touch-Steuerung
- [x] Shops/Club/Airport/Train/Militär als interaktive Aktivitäten
- [x] Fitness/Ernährung: Fast Food vs. Gym, sichtbare Körperform

### Bewusst begrenzt (Vertical Slice)
- [ ] Echte AAA-Animationen/Charakter-Rigs (prozedurale Platzhalter)
- [ ] Vollständige Sprachausgabe/Musiklizenz (prozedurale SFX)
- [ ] Multiplayer/Online-Hub (nur lokaler Platzhalter-Button)
- [ ] 1:1-Nachbau von Vice City (eigene, inspirierte Stadt)
- [ ] Fotorealistische Grafik (Mobile-Compatibility-Stil)

## 4. Asset-Regeln

- Vorhandene Modelle: `models/<name>/source/*.glb` bzw. Texturen in `models/<name>/textures/`.
- `ModelLibrary` scannt `res://models/` rekursiv, lädt nur `.glb` **< 20 MB**.
- Große Dateien (cyberpunk-city 94 MB, plane 29 MB) werden **nicht** geladen.
- Texturen (JPEG/PNG) werden als Materialien genutzt (Tesla-Lack, Waffen, Court, Heli).
- Fallback: `PropFactory` baut Fahrzeuge, Waffen, Möbel, Bäume, NPCs prozedural.
- Keine `.obj`/`.fbx`-Direktimporte (Godot 4 kann FBX nicht nativ; Blender fehlt lokal).

## 5. Performance-Leitlinien

- Max. ~40 Fahrzeuge, ~30 NPCs, ~120 Gebäude gleichzeitig aktiv.
- MultiMesh für Fenster, Laternen, Hecken, Palmen.
- CPUParticles3D statt GPUParticles3D (Compatibility-sicher).
- Keine Echtzeit-Schatten von Punktlichtern; nur DirectionalLight + max. 6 OmniLights.
- `scaling_3d/scale = 0.72`, MSAA aus, Nebel statt Weitsicht.
- Objekte außerhalb 180 m: `visibility_range_end`, Traffic-Despawn.

## 6. Definition of Done

1. Projekt startet ohne Parserfehler in Godot 4.4.
2. Main Menu → Intro (Skip) → Game läuft.
3. Joystick, Kamera, Interagieren, Auto fahren, Schießen, Handy, Karte funktionieren.
4. Haus, Pool, Court, Club, Arena, Airport betretbar.
5. Speichern/Laden überlebt Neustart.
6. CI erzeugt eine installierbare Debug-APK (`arm64-v8a`).

## 7. Timer

Build-Fenster: **60 Minuten** ab Start (04.12.2026, 18:16 lokal).
Bei Zeitdruck gilt: lauffähige Slice > unfertige Feature-Liste.

---

## STATUS 2026-12-04 19:05 (Express-Build)

### Implementiert (Code vorhanden)
- Autoloads: GameState (Geld/Bank/Health/Hunger/Fitness/Waffen/Outfit/Story/Easter Eggs/Fotos/Save), WorldClock (20 min Tag, 15 min Nacht, Wetter, Schlaf), ModelLibrary (GLB-Scan < 20 MB, Texturen), Sfx (prozedurale Sounds), PoliceSystem (1-6 Sterne, Cops, Gedaechtnis), StoryDirector (8 Kapitel, Zufallsevents, 10 Eggs), SceneRouter (Fade).
- Welt: WorldBuilder (Stadt, Strassen, Strand, Meer, Sumpf, Berge, Dorf, Flughafen, Arena, Club, Shops, Militaer, Zug, Billboards), HouseBuilder (Grundriss, Glasfront, Pool + 3 Liegen, Court, Garage, IKEA-Moebel, 1,90 m Hecke), PocketInterior (Club/Strip, Flughafen, Arena, Shops, Zug), TrafficSystem, WeatherSystem (Regen, Sturm, Blitz, Nebel, nasse Strassen, Schirme).
- Gameplay: Player (Third/First Person, Kampf, Fahrzeuge, Schwimmen, Sitzen), Vehicle (Auto/Bike/Boot/Heli/Flugzeug/Jet/Panzer/Zug), VehicleDamageSystem (Dellen, Glas, Rauch, Feuer, Explosion), NPC (Passanten, Bettler, Promis, Panik, Ragdoll), BasketballGame (Wurf-Meter, 1v1 bis 21, NBA Cup/All-Star/Finals), Interaction.
- UI: HUD (Leben, Geld, Sterne, Waffe, Minimap, Joystick, Touch-Buttons), PhoneUI (Kamera, Galerie, WhatsApp, Instagram, Lieferando, Taxi, NBA, Karte, Scan, Apple Pay), MapScreen (zoom-/ziehbar, Strip Club markiert), PauseMenu, MainMenu, Intro-Flyover.
- Build: export_presets.cfg (Android, arm64-v8a), .github/workflows/build_apk.yml, PNG-Icons + Splash.

### Bekannte Grenzen / Platzhalter
- Kein lokaler APK-Build moeglich (kein Android SDK/Java). APK entsteht ueber GitHub Actions.
- Godot-Pfad des Users ist ein Platzhalter; Validierung nutzt portable Godot 4.4.1.
- Blender nicht installiert; keine FBX/OBJ-Konvertierung. Grosse GLB-Dateien (>20 MB) werden bewusst ignoriert.
- Fahrzeug-/Waffenmodelle sind prozedural (Boxen/Zylinder), keine AAA-Assets.
- Einige Tiefen wie Zug-Interieur, Club-Show und NBA-Modus sind vereinfachte Arcade-Umsetzungen.
