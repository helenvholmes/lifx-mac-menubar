A SwiftBar/xbar menu bar plugin that controls LIFX lights through the LIFX Cloud API. The whole plugin is `lifx.30s.sh`.

## Conventions

- Keep the plugin a single file, so people can download just `lifx.30s.sh`. Icons are embedded in it for that reason. To change an icon, edit the SVG in `icons/` and run `./scripts/build-icons.sh` (it needs `rsvg-convert`). The script rewrites the `# >>> generated icons` block.
- Add user-facing changes to `CHANGELOG.md` under "Unreleased".
- To cut a release, bump `xbar.version` in the plugin's header and rename the changelog's "Unreleased" heading to the same version, in the same commit.

## Gotchas

- The plugin only runs on macOS, because it uses the Keychain (`security`), `osascript` and SwiftBar. Elsewhere, check it with `bash -n lifx.30s.sh` and shellcheck rather than running it.
- Anything that writes to the log must redact the token the way `run()` does (`sed "s/$TOKEN/***/g"`). The README promises the token never reaches the log.

## Before you commit

- `shellcheck lifx.30s.sh` passes with no warnings, because the xbar plugin repository's CI runs it on submitted plugins. Keep the `xbar.*` header tags valid for the same reason.
