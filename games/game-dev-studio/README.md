# Game Dev Studio

A game-making tool that runs in the browser. Build levels on a stage that is 3840 x 2160 pixels per screen, give each piece a behaviour, play-test at up to 4K, and export the game.

Produced by Jack Orville Rose Jr.

- `index.html` is the whole app in one page. Open it, or host this folder.
- `fonts/` holds local copies of Barlow Semi Condensed and JetBrains Mono (SIL Open Font License), so nothing is fetched from another site.
- `art/` holds the cover, banner, icon and screenshots the library shows.
- `src/` and `build.sh` are the source parts and the script that joins them. The page here differs from a plain build in one way: its font link is swapped for the local `fonts/` files.

Your work is kept in the browser as you go. File, Save project writes a `.gds.json` file you can open again later.
