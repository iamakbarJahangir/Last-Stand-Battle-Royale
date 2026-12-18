<div align="center">

<img src="docs/cover.jpg" alt="Last Stand – Offline Multiplayer Battle Royale for Android" width="100%">

# Last Stand – Offline Multiplayer Battle Royale

**A 3D battle royale for Android phones. Play with friends over a hotspot or Wi-Fi, no internet needed.**

![Unity](https://img.shields.io/badge/Unity%206-000000?style=flat-square&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=csharp&logoColor=white)
![Android](https://img.shields.io/badge/Android%208.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)
![Mirror](https://img.shields.io/badge/Networking-Mirror-1E88E5?style=flat-square)
![URP](https://img.shields.io/badge/Graphics-URP-555555?style=flat-square)

![Players](https://img.shields.io/badge/Players-1--4-2EA043?style=flat-square)
![Modes](https://img.shields.io/badge/Modes-Solo%20%C2%B7%20Duo%20%C2%B7%20Squad-2EA043?style=flat-square)
![AI Bots](https://img.shields.io/badge/AI%20Bots-Easy%20%C2%B7%20Medium%20%C2%B7%20Hard-F0883E?style=flat-square)

</div>

---

## Overview

Last Stand is a third-person battle royale built in **Unity 6** for Android. One phone hosts the match and up to three friends join it over a **mobile hotspot or local Wi-Fi**, so no internet, router or game server is needed. Empty slots are filled with **AI bots**, so every match is full.

## Screenshots

<p align="center">
  <img src="docs/screens/gameplay-team.jpg" alt="In a match: players alive, team status and next zone timer" width="100%">
  <br><sub><b>In a match</b> – players alive, your team and the next safe zone at the top</sub>
</p>

<table>
  <tr>
    <td width="50%"><img src="docs/screens/main-menu.jpg" alt="Main menu"><br><sub><b>Main menu</b> – host a match or join a friend</sub></td>
    <td width="50%"><img src="docs/screens/lobby.jpg" alt="Match lobby"><br><sub><b>Lobby</b> – see who joined, get ready and try your weapons</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screens/gameplay-forest.jpg" alt="Forest map with the safe zone wall"><br><sub><b>The map</b> – an optimised forest with the safe zone wall behind the trees</sub></td>
    <td width="50%"><img src="docs/screens/settings.jpg" alt="Settings panel"><br><sub><b>Settings</b> – controls, sound and AI difficulty</sub></td>
  </tr>
</table>

## Features

| Feature | Details |
|---|---|
| **Offline multiplayer** | 1–4 players over LAN or hotspot with automatic host discovery |
| **Game modes** | Solo, Duo and Squad, with friendly fire turned off for teammates |
| **AI bots** | Fill empty slots, search for enemies, fight and follow the safe zone (Easy / Medium / Hard) |
| **Shrinking safe zone** | Staged circle that damages players outside it every second |
| **Loot system** | Ammo and health power-ups across the map, with new loot every 2 minutes |
| **Awareness ring** | Shows the direction of gunfire (up to 200 m) and footsteps (up to 80 m) |
| **Team HUD** | Players alive, teammates alive and next-zone countdown |
| **Auto heal** | Health slowly returns after 60 seconds without damage |
| **Safe lobby** | Walk around and test weapons before the match; no damage in the lobby |
| **Mobile performance** | Low-end phones are detected and run a steady 45 FPS with lighter graphics; others run at 60 FPS |

## Technical highlights

- **Server-authoritative networking (Mirror):** the host decides damage, deaths, loot and the winner, and syncs aim and shots to every client.
- **Custom network discovery:** phones on the same hotspot find the host's match automatically.
- **Bot AI:** a planner and brain per bot (`LSBotPlanner`, `LSBotBrain`) for target search, combat and zone movement.
- **Match flow:** `LSMatchManager` handles teams, spawning, bots and loot; `MatchTracker` tracks who is alive and who wins.
- **Data-driven rules:** game modes and settings live in ScriptableObjects (`GameModeRulesSO`, `PlayerProfileSO`).
- **Performance work:** `LSPerformanceBootstrap` sets frame rate and resolution scaling per device, `CharacterPropCulling` and an optimised forest renderer keep draw calls low.

## Code structure

This repository contains the game's C# scripts. Third-party assets (character controller, UI pack, environment art) are not included because they belong to their owners.

```
Assets/Scripts/
  Game/      Match flow, players, bots, safe zone, health, networking, performance
  UI/        Menus, lobby, HUD, settings, awareness ring, match results
  Network/   Custom LAN / hotspot discovery
  Data/      ScriptableObjects for player profile and music
```

## Controls

**On the phone:** joystick to move, drag to look, and buttons to shoot, jump, crouch, roll and sprint.

**In the Unity editor:** W A S D to move, mouse to look and aim, Shift to run, Space to jump, C / Z / Ctrl to crouch, prone and roll, R to reload, Tab for inventory and F to pick up.

## Built with

- **Unity 6** and **C#**, Universal Render Pipeline (URP)
- **Mirror** for networking over LAN and hotspot
- Android build: ARM64, IL2CPP

---

<div align="center">

**Akbar Jahangir** · Unity Mobile Game Developer

[LinkedIn](https://www.linkedin.com/in/akbarjahangir) · [YouTube](https://www.youtube.com/@akbarjahangirdev) · [Portfolio](https://claude.ai/artifact/E46KJeiCwfFj1VmHad8PPD) · [Email](mailto:jahangirakbar015@gmail.com)

</div>
