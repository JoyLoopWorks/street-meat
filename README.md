# Street Meat

[**Download Street Meat for Windows x64**](https://github.com/JoyLoopWorks/street-meat/releases) · [Report a bug](https://github.com/JoyLoopWorks/street-meat/issues/new)

Welcome to San Filet. Start a chase at the docks of Pier 07, lose the police in the city grid, or make your last stand against five waves of attackers. Street Meat is a third-person action game from JoyLoopWorks.

![Street Meat title screen overlooking Pier 07 in San Filet](san-filet.png)

## Play the alpha

1. Open [Releases](https://github.com/JoyLoopWorks/street-meat/releases) and expand **Assets** for the version you want.
2. Download the Windows x64 ZIP whose name ends in `-standalone.zip`. GitHub’s automatic “Source code” archives only contain this page and its artwork.
3. Extract the entire ZIP into a new folder. Keep the files together in a folder you can write to.
4. Open **Play Street Meat.exe** and choose **Solo → Sandbox** to explore. The standalone build runs without Steam or the Godot editor.

For multiplayer, use the same version on every computer. Choose **Host Game** on one computer and **Join Game** with the host’s IP address on the others. Steam invites are unavailable in this edition.

## Updates

Start the game with **Play Street Meat.exe**. The launcher checks this repository for a newer matching edition. Alpha builds can receive prereleases. It checks the ZIP against the SHA-256 digest supplied by GitHub and installs the new version beside the original. Leave the launcher in its original folder.

If GitHub is unreachable, the launcher can still start the installed game. To skip the network check, run `& '.\Play Street Meat.exe' --offline` in PowerShell. Running `StreetMeat.exe` directly starts that folder’s version without checking for updates.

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
