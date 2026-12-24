# Meowdventures 🐱

A 2D adventure game made in **Unity (C#)** that mixes **platforming levels** with **turn-based battles**, dialogue and an inventory. Released as a team project; I handled the programming.

## Systems I programmed

- **Turn-based combat**: state machine (`START → PLAYERTURN → ENEMYTURN → WON/LOST`) driven by coroutines, with a battle HUD and per-enemy encounters.
- **2D character controller** and player movement.
- **Dialogue system**: queued dialogue lines with a typewriter effect and trigger volumes.
- **Inventory UI** with item slots.
- **Save/load** of player data to disk.
- **Parallax backgrounds**, cinematics between levels and a level loader with animated transitions.
- **Audio manager** and a settings menu (volume through an Audio Mixer, resolution, fullscreen).

## Tech

Unity 2021.3 LTS · C# · 2D

---
Laura Gallego Fernández — [GitHub](https://github.com/penterrin) · [ArtStation](https://www.artstation.com/penterrin)
