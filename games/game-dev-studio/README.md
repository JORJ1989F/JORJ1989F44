# Game Dev Studio

A game-making tool that runs in the browser, for 2D and 3D. Build levels of both kinds in one game, play them on the spot at up to 4K, and export the game.

Produced by Jack Orville Rose Jr.

- `index.html` is the app. Open it, or host this folder.
- `engine3d/` holds the 3D engine, its models and pictures. It loads the first time a 3D level is opened.
- `fonts/` holds local copies of Barlow Semi Condensed and JetBrains Mono (SIL Open Font License), so nothing is fetched from another site.
- `packs/` holds the libraries: a folder for each of your games, and `packs/block-folk/`, 500 characters built from bricks. How those are made is in `tools/block-folk/`.
- `art/` holds the cover, banner, icon and screenshots the library shows.
- `src/` and `build.sh` are the source parts and the script that joins them. The page here differs from a plain build in one way: its font link is swapped for the local `fonts/` files.

Your work is kept in the browser as you go. File, Save project writes a `.gds.json` file you can open again later.
