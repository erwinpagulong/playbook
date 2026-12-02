# Omarchy 4.5 / 4.6 QML Compatibility Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Clear the marketplace `qt612-unqualified-color` finding so the plugin loads correctly on Omarchy 4.5 / 4.6+.

**Architecture:** Keep the unaliased `qs.Commons` import for `Style` and other singletons, add `import qs.Commons as Commons`, and qualify all 62 bare `Color.*` references. Manifest and README get the explicit `centerEnd` section and a patch version bump.

**Tech Stack:** QML (Qt 6.12 / Quickshell), Omarchy plugin manifest schema v1.

**Spec:** `docs/superpowers/specs/2026-12-02-omarchy-46-qml-compat-design.md`

## Global Constraints

- Target: Omarchy 4.5 / 4.6+ (Qt 6.12), without breaking older releases.
- Keep the repository a root plugin: `manifest.json`, `README.md`, `LICENSE`, no symlinks.
- Do not modify engine, daemon, installer, or unrelated QML.
- Preserve existing palette values; only the qualification changes.

## Review Focus

- A file that uses `Color` but is missed by the rewrite must still be caught by the static checker.
- A file that loses its unaliased `qs.Commons` import would break `Style` usage.
- The panel and bar widget must keep their current colours on both transparent and opaque bars.
- The section change must keep the widget beside the clock, not move it.
- The version bump must not change the plugin ID.

---

### Task 1: Qualify all `Color` references

**Files:**
- Modify: `App.qml`
- Modify: `BarWidget.qml`
- Modify: `components/MetricCard.qml`
- Modify: `components/Sidebar.qml`
- Modify: `components/TitledCard.qml`
- Modify: `views/ApiKeys.qml`
- Modify: `views/Coins.qml`
- Modify: `views/Dashboard.qml`
- Modify: `views/DataPrivacy.qml`
- Modify: `views/History.qml`
- Modify: `views/Model.qml`
- Modify: `views/Playbooks.qml`
- Modify: `views/Predictions.qml`
- Modify: `views/Settings.qml`

**Interfaces:**
- Consumes: `qs.Commons` singleton `Color` (palette).
- Produces: no API change; all existing properties and bindings keep their names.

- [ ] **Step 1: Confirm the failing static check**

Run the marketplace checker against the checkout and confirm 14
`qt612-unqualified-color` errors.

- [ ] **Step 2: Add the aliased import and qualify references**

In each file above that contains a bare `Color.` reference:

```qml
import qs.Commons
import qs.Commons as Commons
```

Replace every bare `Color.` with `Commons.Color.` (62 references).
Do not change `property color`, `Qt.rgba(...)`, or `Style.*`.

- [ ] **Step 3: Re-run the static check**

Expected: zero errors; only `bar-widget-no-vertical-support` remains.

- [ ] **Step 4: Commit**

```bash
git add App.qml BarWidget.qml components views
git commit -m "fix: qualify qs.Commons Color for Qt 6.12"
```

### Task 2: Make placement explicit and bump the version

**Files:**
- Modify: `manifest.json`
- Modify: `README.md`

**Interfaces:**
- Consumes: manifest schema v1.
- Produces: `version` `1.0.1`; `barWidget.defaultSection` `centerEnd`.

- [ ] **Step 1: Update the manifest**

Set `version` to `1.0.1` and `barWidget.defaultSection` to `centerEnd`.

- [ ] **Step 2: Update the README placement sentence**

Replace the `center` description with `centerEnd`, keeping the meaning
(beside the clock).

- [ ] **Step 3: Re-run the static check**

Expected: the `bar-widget-center-section-note` warning is gone.

- [ ] **Step 4: Commit**

```bash
git add manifest.json README.md
git commit -m "chore: bump version and make bar section explicit"
```

### Task 3: Verify the plugin end to end

- [ ] **Step 1: Validate the manifest and layout**

Run: `omarchy plugin validate .`
Expected: exit 0, no errors.

- [ ] **Step 2: Lint the QML**

Run: `qmllint -I /usr/share/omarchy/shell *.qml components/*.qml views/*.qml`
Expected: exit 0 (existing unqualified-access warnings are unchanged).

- [ ] **Step 3: Run the Python suite**

Run: `pytest -q`
Expected: all tests pass; this change touches no Python.

- [ ] **Step 4: Smoke-test discovery**

Install into a temporary plugin directory, run
`omarchy-shell shell rescanPlugins`, and confirm
`omarchy plugin list --json` includes `windong.cryptoplaybook` at `1.0.1`.

### Task 4: Publish and re-verify the marketplace listing

- [ ] **Step 1: Push the branch and open a PR to `main`.**
- [ ] **Step 2: Merge after checks pass.**
- [ ] **Step 3: Open the marketplace "Verify and publish a newer upstream commit" issue with the merge SHA.**
