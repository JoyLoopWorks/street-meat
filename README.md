# Street Meat

[**Download Street Meat for Windows x64**](https://github.com/JoyLoopWorks/street-meat/releases) · [Report a bug](https://github.com/JoyLoopWorks/street-meat/issues/new)

Welcome to San Filet. Start a chase at the docks of Pier 07, lose the police in the city grid, or make your last stand against five waves of attackers. Street Meat is a third-person action game from JoyLoopWorks.

![Street Meat title screen overlooking Pier 07 in San Filet](san-filet.png)

## Play the Steam friends build

1. Sign in to Steam on Windows x64 and enable the Steam overlay. Everyone should use the same Street Meat version.
2. Open [Releases](https://github.com/JoyLoopWorks/street-meat/releases) and download the newest **Steam ZIP** under **Assets**. Skip GitHub’s automatic source archives.
3. Extract the entire ZIP to a new writable folder and open **Play Street Meat.exe**. The launcher uses .NET Framework 4.8.
4. Have everyone leave the game open at the title screen before sending invites.

This playtest uses Valve’s shared [Spacewar test AppID 480](https://partner.steamgames.com/doc/sdk/api/example). Steam may display **Spacewar**. An invitation cannot reliably launch Street Meat from Steam while the game is closed.

**Coming from the standalone alpha?** Download the Steam ZIP once and extract it separately. The older launcher only downloads standalone updates.

## Invite friends

- **Host** — Open **Friends → Friends only**. For custom rules, choose **Host Game → Steam lobby** first. In the ready room choose **Invite friends**.
- **Guest** — Accept the Steam invite with Street Meat already running, then confirm in **Friends**.
- **No overlay?** You can still use **Host Game** and **Join Game** by IP or play **Solo**.

## Population and healing

Choose **Desired NPC count** in Solo or Host Game. Sandbox and Deathmatch start with a target of 300. Up to 100 neutral NPCs are fully simulated, and additional walkers move in the background. In Final Stand this setting limits extra police dispatches.

Walk over blue-striped bandages to carry up to three. Press **B** or **D-pad Right** when wounded to heal up to 35 HP in two seconds. If you take damage during the wrap, you keep the bandage.

## Optional cheats

Open **Esc → Cheat Menu** in solo play. All Guns, Unlimited Ammo and Invulnerability start off.

## Updates

Start the game with **Play Street Meat.exe**. The launcher checks this repository for a newer Steam build, verifies the ZIP against GitHub’s SHA-256 digest and installs the update beside the original. Leave the launcher in its original folder. Steam alpha 2 and 3 can update directly to 1.0.4.

GitHub and Microsoft Store builds share a version number. For example, GitHub tag **v1.0.4** displays **1.0.4** in game. The corresponding Store build displays **1.0.4-win**. The Store handles its own updates, so availability can differ. Starting with 1.0.6, the GitHub and Microsoft Store playtests both support Steam invitations and lobbies through Spacewar (480). Use matching versions and sign in to Steam for these features. Earlier Store builds support direct IP only for multiplayer. The Store edition has no in-game text chat and receives updates from Microsoft.

If GitHub is unreachable, the launcher can still start the installed game. To skip the network check, run `& '.\Play Street Meat.exe' --offline` in PowerShell. Run `& .\StreetMeat.exe -- --steam` in PowerShell to play a specific folder without checking for updates.

## In San Filet

| Mode | Objective |
| --- | --- |
| Sandbox | Explore the city, try vehicles and see how the police respond. |
| Final Stand | Survive five increasingly large waves. |
| Deathmatch | Compete against other players for the most kills. |

Press **M** for the city map, hold **Tab** for the scoreboard and press **F** to interact. Open **Esc** for settings and the Field Guide.

## Feedback

Please include the release tag, game mode, what happened and how to reproduce it. Issues are public, so remove private details from screenshots and logs.

This repository hosts player downloads and release notes. Each release includes a SHA-256 checksum for verifying the download. Third-party notices are included with the game.
