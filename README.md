# The Hub Studio mirror

Web builds of the [storytold](https://github.com/storytold) Craft apps that The Hub's **Studio** surface serves. The Hub's server downloads a pinned release from here the first time someone opens an app, so this repository must stay public.

Each release is one app version, tagged `<app>-v<version>`, with one asset: `<app>-web-<version>.zip`, the upstream web build. A release notes any change made to the upstream zip (for example, a packaging fix).

| App | Upstream |
|---|---|
| PhotoCraft | [storytold/photocraft](https://github.com/storytold/photocraft) |
| VectorCraft | [storytold/vectorcraft](https://github.com/storytold/vectorcraft) |
| FigCraft | [storytold/figcraft](https://github.com/storytold/figcraft) |
| FilmCraft | [storytold/filmcraft](https://github.com/storytold/filmcraft) |
| SoundCraft | [storytold/soundcraft](https://github.com/storytold/soundcraft) |

## Licences

The apps are by the ArtCraft Team and their contributors, under the MIT License or the Apache License 2.0, at your option. Each zip keeps upstream's `LICENSE-*`, `NOTICE` and attribution files. The ArtCraft name, wordmark and logos are trademarks of the ArtCraft Team and are not covered by those licences.

## Updating

To mirror a new upstream version, publish a release here with the new tag and asset, then bump the version in The Hub's Studio catalog (`packages/contracts/src/studio.ts`).
