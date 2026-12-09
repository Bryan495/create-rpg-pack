# Create RPG (packwiz)

The mod list for our Create RPG server (Minecraft 1.21.1, NeoForge 21.1.265).
Prism Launcher downloads any changes from here every time you press Play.

## Join
1. Import the instance zip in Prism Launcher (Add Instance → Import → pick the zip).
2. Press Play. The first launch downloads about 570 MB of mods.
3. One mod (Create: Structures Arise) can't be downloaded automatically: a window opens with a link.
   Download that file from CurseForge and save it where the window says, then continue.

Pack URL: `https://raw.githubusercontent.com/Bryan495/create-rpg-pack/main/pack.toml`

## How updates work
- Changes go to the `next` branch first. The server applies them (only when nobody is online, otherwise at 04:40),
  checks that it boots, and then publishes them to `main`, which is what everyone's Prism downloads.
- So players never get mods the server doesn't have yet.
