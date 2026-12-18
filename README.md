# Mconf's virtual office

The map where Mconf works and meets every day, on [WorkAdventure](https://workadventu.re), and the docs that say what it must hold.

![Office map](docs/mconf-office/img/current-map.webp)

- **What the office must hold, ideas and decisions:** [`docs/mconf-office/`](docs/mconf-office/README.md), in Portuguese
- **The map:** `mconf-office-3.tmj`, editable in [Tiled](https://www.mapeditor.org)
- **Rules for editing it:** [`AGENTS.md`](AGENTS.md)

## Run locally

```shell
npm install
npm run dev
```

The map is served at `http://localhost:5173/mconf-office-3.tmj`. To open it in WorkAdventure, that address must be reachable from the internet, for instance through a tunnel.

## Licenses

Built from WorkAdventure's [map starter kit](https://github.com/workadventure/map-starter-kit).

- [Code](./LICENSE.code): every file not covered by the other licenses
- [Map](./LICENSE.map): the maps and how they look
- [Images](./LICENSE.assets): the files in `src/assets/`

When adding third-party images, record author and license in the tileset's `tilesetCopyright` property and the license text in `LICENSE.assets`.
