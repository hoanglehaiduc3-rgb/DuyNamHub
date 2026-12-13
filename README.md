# DuyNamHub

Drill to Earth's Core hub script, version 1.1.40.

## Download

Use the `DuyNamHub.lua` file in this repository.

## Changes in 1.1.40

- Read the replicated `Locked` attribute from the parent `ChestNode` before scanning or using the chest cache.
- Add a chest to the locked blacklist only when the replicated lock or an explicit locked result confirms it is locked.
- Do not blacklist a chest after a generic interaction failure.
- Show `DuyNamHub` as the hub name in the UI.
