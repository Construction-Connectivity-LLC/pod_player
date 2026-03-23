# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Pod Player is a Flutter video player package supporting YouTube, Vimeo (public & private), network URLs, local files, and assets on Android, iOS, and Web. Uses GetX for state management. Published on pub.dev.

## Common Commands

```bash
# Install dependencies
flutter pub get

# Run linting (enforced in CI)
flutter analyze

# Format code (enforced in CI - will fail PR checks if not formatted)
dart format .
dart format --set-exit-if-changed .   # CI check variant

# Run tests
flutter test

# Run example app
cd example && flutter run

# Pre-publish verification
bash scripts/verify_pub.sh
```

## Architecture

### Controller Hierarchy (GetX mixin chain)

The controller layer uses a linear inheritance chain where each level adds specific functionality:

```
_PodBaseController (GetxController)     — video player state, listeners
  ↑ _PodVideoQualityController          — quality selection & switching
    ↑ _PodGesturesController             — tap, double-tap, swipe handling
      ↑ _PodVideoController              — play/pause/seek/volume/speed
        ↑ _PodUiController               — overlay visibility, full-screen
          ↑ PodGetXVideoController        — initialization, source routing
```

`PodPlayerController` is the public API wrapper that creates a `PodGetXVideoController` internally with a unique GetX tag (supports multiple concurrent player instances).

### Video Sources

Video sources are created via `PlayVideoFrom` factory constructors which route through `PodGetXVideoController._initializePlayer()` to the appropriate handler:
- YouTube: uses `youtube_explode_dart` to extract stream URLs
- Vimeo: HTTP calls to Vimeo config API (`video_apis.dart`)
- Network/Asset/File: direct `VideoPlayerController` creation

### UI Layer

- `PodVideoPlayer` — main widget entry point (`lib/src/pod_player.dart`)
- Platform-specific overlays in `lib/src/widgets/core/overlays/` (mobile vs web)
- `PodProgressBar` — custom seekable progress bar widget

### Key Directories

- `lib/src/controllers/` — all GetX controllers
- `lib/src/models/` — data models (video sources, config, labels)
- `lib/src/widgets/` — UI components and overlays
- `lib/src/utils/` — API helpers, enums, logger
- `example/` — full demo app with screens for each video source type

## Linting

Uses `very_good_analysis` with strict settings:
- `strict-casts: true`, `strict-raw-types: true`
- `prefer_single_quotes`, `prefer_const_constructors`
- `avoid_print` (use `podLog()` from `logger.dart` instead)

## CI

GitHub Actions on push to `master` and PRs:
1. `dart format --set-exit-if-changed .`
2. `flutter pub get && flutter analyze`
