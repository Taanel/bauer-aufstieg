# Bauer-Aufstieg

Koop-Bossfight auf dem Schachbrett: Zwei Bauern kämpfen an einer Tastatur nacheinander gegen 5 Bosse und erbeuten deren Kräfte als Fähigkeiten. Entstanden beim Game Jam in Berlin am 14.11.2026. Der Jam ist vorbei, das Spiel ist von Anfang bis Ende spielbar. Eigenes Git-Repo `Taanel/bauer-aufstieg` (öffentlich), auch über GitHub Pages spielbar.

Diese Datei beschreibt den heutigen Stand. Die ursprüngliche Planung vom Jam-Tag (Zeitplan, Bau-Blöcke, Startwerte, Pitch, Prompts) steht in `JAM-SPEZIFIKATION.md`. Sie ist in vielem überholt, zum Beispiel 3 Runden statt 5 Bosse. Bei Unterschieden gelten `config.js` und der Code.

## Starten und testen

- `python3 server.py 8000`, dann http://localhost:8000. Auf dem Mac geht auch ein Doppelklick auf `Spiel starten.command` (Vollbild, freier Port ab 8000). Ein Server ist nötig, weil Browser `.glb`-Dateien nicht direkt von der Festplatte laden.
- Three.js liegt in `lib/three` (Import Map in `index.html`), damit GitHub Pages funktioniert. Kein Build-Tool, kein `npm install` nötig.
- Testen ohne sichtbares Fenster: `window.__game` in der Konsole (`state`, `players`, `enemies`, `getBoss()`, `showMap()` …).
- `modelcheck.html` ist die Testseite für Blender-Modelle: Taste A spielt die gefundenen Animationen ab, die Tasten 1–5 schalten die Maps durch.

## Aufbau

| Datei | Inhalt |
|---|---|
| `config.js` | alle Werte, Farben, Tasten, Runden, Maps |
| `main.js` | Szene, Spiel-Loop, Spieler, Bosse, Fähigkeiten, Effekte, Sound (nur WebAudio, keine Audiodateien) |
| `models.js` | lädt die Blender-Modelle, baut Ersatzfiguren, wenn etwas fehlt |
| `lang.js` | alle Texte auf Deutsch und Englisch (Taste L im Titel) |
| `index.html` | Bildschirme und Look als HTML/CSS über dem Canvas |

- Die Spiellogik ist 2D auf der Brettfläche (x, z): 1 Einheit = 1 Feld, Brett 8×8, Feldmitten von −3,5 bis 3,5. Alle Figuren ziehen von Feld zu Feld (`snap()`), nicht frei. Three.js zeigt nur an.
- Runden (`CONFIG.rounds`): Springer → Läufer → Turm → Dame → König. Dame und König wechseln zwischen mehreren Angriffsmustern (`CONFIG.patternMix`).
- Belohnungen: L-Sprung, Heilung, Sturmlauf, Sternstrahl. Kreuzstrahl ist noch im Code, wird aber nicht mehr vergeben. Jeder Spieler hat einen Fähigkeiten-Slot.
- Jede Runde hat eine eigene Map. Maps sind nur Optik. Alle 5 liegen als eigene Szenen in `assets/maps/9_BanCo_CacMan.glb` (`CONFIG.maps`, `CONFIG.mapPerRound`).
- Alle Figuren liegen in `assets/figuren/1_Tot.glb` und werden über ihren Namen gefunden (`CONFIG.modelNames`, z. B. `Tot_DongDoi` = Spieler, `*_KeDich` = Gegner). Eine eigene Datei pro Figur geht über `CONFIG.pieceFiles`.

## Regeln

- Der Besitzer ist Anfänger und spricht Deutsch: einfach erklären, Code auf Deutsch kommentieren.
- Eigene Spielidee, kein Nachbau eines bestehenden Spiels.
- Nach jeder Änderung muss das Spiel im Browser startbar und spielbar sein.
- Balancing-Werte stehen nur in `config.js`, jede Zeile mit deutschem Kommentar, damit der Designer sie ohne Code-Kenntnisse ändern kann.
- Jeder Boss-Angriff wird vorher auf dem Brett angezeigt. Ohne Vorwarnung kein Schaden.
- Fehlt ein Modell, muss das Spiel mit Ersatzfiguren trotzdem laufen.
- Neue Texte immer in beiden Sprachen in `lang.js`.
- Beim Jam bewusst weggelassen: mehr als ein Fähigkeiten-Slot, Ultimates, passive Fähigkeiten, Endlos-Modus, Online-Multiplayer, Gamepad, Handy-Steuerung, Einstellungsmenü, Speicherstände. Nur bauen, wenn der Besitzer es ausdrücklich möchte.

## Offen

Der Blender-Look ist nur nachgebaut (`CONFIG.materialFix`, `CONFIG.mapFix`), weil beim glTF-Export Knoten-Materialien, das Licht der Blender-Szene und brauchbare Spiel-Animationen verloren gehen. Der empfohlene Weg (Materialien in Blender zu Bild-Texturen backen, Animationen pro Figur als Actions, Zuordnung in `CONFIG.blenderAnims`) steht in `JAM-SPEZIFIKATION.md`, Abschnitt 12.
