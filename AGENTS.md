# AGENTS.md

Mconf's virtual office map on WorkAdventure. The docs in `docs/mconf-office/` are the source; `mconf-office-3.tmj` is a drawing made from them. Start at `docs/mconf-office/README.md`. The docs are in Portuguese; keep them that way.

## Before changing anything

- New drawing or floor plan change: read `docs/mconf-office/requirements.md` and `docs/mconf-office/spaces.yaml`; how it looks is in `docs/mconf-office/style-guide.md`; `docs/mconf-office/ideas.md` holds what is not decided yet.
- Request that names a place ("a copa", "a sala azul"): its position is in `docs/mconf-office/current-map.md`.
- Changed the `.tmj`: update `docs/mconf-office/current-map.md` and `docs/mconf-office/img/current-map.webp` in the same PR.
- The repository is public. No names of people, client data or credentials, in commits and PRs too.

## Editing the `.tmj`

- Edit it as text, changing only the numbers that change. Rewriting the whole JSON reformats the file and buries the change in the diff.
- Merging into `master` publishes it (`.github/workflows/`). Test first in WorkAdventure, changing the room id in the URL on every change: it keeps the map while the room exists.
- A working `.tmj` with test-only changes never goes into `git add`. Build the committed version from `HEAD`, with only what ships.

## Drawing rules

- Wall junction and end fixes (see the style guide) live in the `Wall fixes` layer, right after `Side Walls`; the original tiles don't change.
- The top of the Copa bathroom walls is drawn by a tile on the `Floors` layer (23400). Searching only the wall layers won't find it.
- A sign is a `website` object or an SVG with its text as curves. Tiled text objects don't work: the font doesn't load in WorkAdventure.
- WorkAdventure paints a white background behind every `website`: nothing transparent goes inside it. Sign posts are tiles.
- The 80% chairs of the style guide are copies in the `furniture_small` tileset.
- Plants and objects already picked out are in `docs/mconf-office/catalog/`.
