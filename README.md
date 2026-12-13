# DuyNamHub

Drill to Earth's Core hub script, version 1.1.40.

## Download

Use the `DuyNamHub.lua` file in this repository.

## Chest behavior

- Read the replicated `Locked` attribute from the parent `ChestNode` before scanning or using the chest cache.
- Blacklist confirmed locked chests immediately.
- After 12 individual unsuccessful open attempts, temporarily skip only that chest. A successful open resets its failure counter.
- Generic failures do not cluster-skip nearby chests.

## UI

The hub name shown in the UI is `DuyNamHub`.
