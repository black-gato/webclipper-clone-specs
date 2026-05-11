# Web Clipper Clone Specs

This repository contains the behavioral and regeneration specs for **Web Clipper Clone**, a Chrome Manifest V3 extension that clips articles and selections to Markdown, stores local highlights, and restores highlights after page refresh.

The specs are intended to be strong enough for another developer or coding agent to recreate the software from an empty directory and verify it with the listed acceptance gates.

## Specs

- [Specs Index](specs/README.md)
- [Web Clipper Clone Design](specs/2026-05-10-webclipper-clone-design.md)
- [Web Clipper Clone Regeneration Spec](specs/2026-05-10-regeneration-spec.md)
- [Persistent Selection Highlights](specs/2026-05-10-persistent-selection-highlights.md)
- [Core Utilities and Markdown Conversion](specs/2026-05-10-core-utilities-and-markdown.md)
- [Storage and Data Model](specs/2026-05-10-storage-and-data-model.md)
- [Background Save Pipeline](specs/2026-05-10-background-save-pipeline.md)
- [Popup and Options UI](specs/2026-05-10-popup-and-options-ui.md)
- [Extension Packaging and Testing](specs/2026-05-10-extension-packaging-and-testing.md)

## Regeneration Contract

Start with [Web Clipper Clone Regeneration Spec](specs/2026-05-10-regeneration-spec.md). It defines:

- required file tree
- implementation order
- critical runtime invariants
- message contracts
- data model
- golden examples
- automated acceptance gates
- manual acceptance gates
- reproducibility caveats

## Reproducibility Note

These specs support behavioral regeneration. Byte-for-byte regeneration also requires pinned vendored artifacts, committed icons, and a committed `package-lock.json` in the implementation repository.

