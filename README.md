# GuppyScreen K1C 2025 Development

Development and source repository for the Creality K1C 2025/2026 (Ingenic X2600) adaptation of GuppyScreen.

## Scope

This repository is for K1C 2025/2026 development only. It does not claim compatibility with other printer models.

## Related repositories

- Upstream GuppyScreen: [ballaswag/guppyscreen](https://github.com/ballaswag/guppyscreen)
- Development source: [SnorritxD/GuppyScreen-Creality-Development](https://github.com/SnorritxD/GuppyScreen-Creality-Development)
- K1C installation and distribution: [SnorritxD/GuppyScreen-K1C-2025](https://github.com/SnorritxD/GuppyScreen-K1C-2025)

## Release workflow

1. Make and commit source changes in this repository.
2. Build `./guppyscreen` and test it on the K1C 2025/2026.
3. Publish the tested executable in the K1C distribution repository.
4. Record the exact Development commit and executable SHA-256 in that repository's `BINARY_PROVENANCE.md`.

See [DEVELOPMENT.md](DEVELOPMENT.md) for the build environment and project-specific development notes.

## Licensing

GuppyScreen-derived source is licensed under GPL-3.0; see [LICENSES/GPL-3.0.txt](LICENSES/GPL-3.0.txt). Third-party dependencies, fonts, and icons retain their own licenses. Their notices are listed in [LICENSES/THIRD_PARTY_NOTICES.md](LICENSES/THIRD_PARTY_NOTICES.md).

This licensing notice applies to GuppyScreen-derived code and does not assign one blanket license to every file in this repository.

## Credits

GuppyScreen was originally created by [ballaswag](https://github.com/ballaswag).
