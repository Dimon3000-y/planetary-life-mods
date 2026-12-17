# Planetary Life — Mods

Mod shop repository for **Planetary Life Mod Manager**.

## How to install mods

1. Download Planetary Life Mod Manager v1.1.5 or newer: https://github.com/Dimon3000-y/planetary-life-mod-manager/releases/latest
2. Start the game, open **Mods → Mod shop**. The shop is already connected to `Dimon3000-y/planetary-life-mods` (fixed in the loader).
3. Press **Install** on any release you want — the mod is downloaded and hot-loaded immediately.

## Mod metadata localization

The mod manager's mod list shows a mod's name and description in the current game language. Mod authors can localize `name` and `description` in `mod.json` by using language maps: `{ "en": "...", "ru": "...", ... }`. Giant Worlds, Time speed and Civilizations Unlocked now include translations for all nine game languages.

## Releases

| Mod | Tag | Description |
|---|---|---|
| Time speed x50 / x100 | `time_speed_x50_x100-v1.0.0` | Adds x50 and x100 time speed buttons to the planet UI. |
| Civilizations Unlocked | `civilizations_unlocked-v1.1.0` | Lets a creature with a sapient brain found a city. |
| Giant Worlds | `giant_worlds-v1.6.2` | Very Big and Gigantic planets, moon sizes, multiple moons, gas giants with moons, realistic star/orbit scale, Kepler speeds, visible star from distant worlds, tall atmosphere, daylight fix, terrain limits ±10,000 m. Localized name and description. |

Each release asset is a `.zip` with a single mod folder (`mod.json` at its root). The mod manager shows localized installed-mod metadata in all nine game languages.
