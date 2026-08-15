# Project agent memory

This file is the project's committed home for project-intrinsic agent knowledge: build, test, release, architecture, and sharp-edge notes that should travel with the code.

- Add durable project-specific notes here as they are discovered through real work.
- This project is an iOS-first closet/wardrobe management app. Architecture, stack, and
  codebase-organization decisions (MVVM + domain layer, SwiftUI, GRDB, on-device media
  pipeline, phased backend, module layout, testing strategy) are documented with rationale
  in `research-documentation/ios-architecture-research.md`; read it before making
  structural or stack decisions, and update it if a decision there is superseded.

## Maintaining this file

Keep this file for knowledge useful to almost every future agent session in this project.
Do not repeat what the codebase already shows; point to the authoritative file or command instead.
Prefer rewriting or pruning existing entries over appending new ones.
When updating this file, preserve this bar for all agents and keep entries concise.
