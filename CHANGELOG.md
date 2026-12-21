# Changelog

Pods of helium-pods (games). Until the split of the PicoPods tree their
history was kept in Pod-ium/PicoPods; the libraries' changes are in the
CHANGELOG of hydrogenium-pods.

## Unreleased

### Repository
- Moved here from Pod-ium/PicoPods, with the pods' scripted host tests. Built
  on the libraries of hydrogenium-pods (`picopods_import.cmake`).
- CI (G-host, G-fw, G-web) on pushes and pull requests; release workflow on
  tags `v*` and published releases.
- "Pod test build" workflow (`.github/workflows/pod-test.yml`,
  `tools/package_test.sh`): run by hand from the Actions tab on any branch to
  build the pods for a board and attach them to the `test` pre-release as
  `<pod>-test.uf2` (e.g. `podcraft-test.uf2`), for flashing and testing on
  hardware.
- "Pod test build" (`pod-test.yml`): new `picopods_ref` input picks the
  hydrogenium-pods branch/tag/SHA to build the libraries from; empty keeps
  the default (same-named branch when it exists, else the `PICOPODS_REF`
  repository variable / `main`).

### Pods
- **PodCraft** (new pod): voxel sandbox game. Procedural block world
  ray-cast on both cores, 18-bit frame streamed to the panel in bands by
  DMA, saves on the SD card. Needs an RP2350.
- **The Last Bell** (new pod): Final-Fantasy-style RPG. Party of four
  wardens in the drifting sky of Vael; overworld, towns, four bell towers
  and the Veilspire, turn-based battles, skills learned on level-up, shops
  and inns, three save slots on the SD card. 160x160 indexed framebuffer
  scaled 2x by DMA (IndexedBlitter), tiles and sprites authored as ASCII
  art. Needs an RP2350.
