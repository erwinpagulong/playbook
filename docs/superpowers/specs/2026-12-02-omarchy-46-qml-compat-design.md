# Omarchy 4.5 / 4.6 QML Compatibility — Design

**Date:** 2026-12-02
**Status:** Approved

## Intent

The marketplace listing for `windong.cryptoplaybook` reports
`omarchyCompat.status = "needs-fixes"` with `qt612-unqualified-color`.
The plugin is otherwise verified at its current commit, so this is a
compatibility repair, not a stale-snapshot update.

Qt 6.12 ships its own `QtQuick.Color` type. On Omarchy 4.5 / 4.6+, a bare
`Color` identifier can resolve to that type instead of the `qs.Commons`
palette singleton, breaking colours or failing at load. The plugin has
62 bare `Color.*` references across 14 QML files.

## Goals

- Remove every `qt612-unqualified-color` finding.
- Keep the existing palette values and theme behaviour identical.
- Make the bar placement explicit (`centerEnd`, same position as the
  current `center` mapping) and remove the section warning.
- Keep the change mechanical, reviewable, and free of Python/engine edits.

## Non-goals

- Vertical-bar layout support (the remaining non-blocking warning).
- Changing the installer, daemon, data model, or panel layout.
- Removing the manual-install override or changing marketplace
  installation availability.

## Constraints

- Must work on Omarchy 4.5 / 4.6+ (Qt 6.12) without regressing older
  Omarchy releases.
- Repository layout stays root-plugin: `manifest.json`, `README.md`,
  `LICENSE`, and no symlinks.
- The fix lands on `main`; the marketplace only re-verifies the default
  branch.

## Approaches considered

1. **Minimal compatibility pass (chosen).** Keep `import qs.Commons` for
   `Style` and other singletons, add `import qs.Commons as Commons`, and
   rewrite bare `Color.*` as `Commons.Color.*`. This is the pattern used
   by Omarchy's own clock, weather, and media plugins. Low risk, fully
   mechanical, removes all errors.
2. **Compatibility pass plus vertical-bar layout.** Adds a `bar.vertical`
   branch to `BarWidget.qml` to replace the 240 px marquee with a compact
   icon/price stack. Removes the last warning but changes visual behaviour
   and needs live bar testing. Deferred.
3. **Do nothing.** The listing stays marked incompatible and the widget
   can misrender or fail on Qt 6.12. Rejected.

## Decisions

- Use approach 1.
- Bump `manifest.json` version to `1.0.1`.
- Set `barWidget.defaultSection` to `centerEnd`.
- Update the README sentence that describes the pre-selected section.
- Verify with the marketplace static checker, `omarchy plugin validate`,
  `qmllint`, and the existing Python test suite.

## Left to the builder

- Apply the import/qualification rewrite exactly as described; do not
  introduce a local `Color` property.
- Keep `import qs.Commons` alongside the aliased import.
- Do not touch the engine, daemon, installer, or unrelated QML.
