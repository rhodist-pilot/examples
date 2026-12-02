---
component: tusen-ai/naive-ui#src/heatmap/src/Heatmap.tsx:Heatmap
name: Heatmap
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 58.07
dimensions:
  accessibility: null
  api-design: 0.5945
  code-quality: 0.833
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.1818
  resilience: 0.6
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 17
failing:
  - boolean-input-hygiene
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - semver-compliance
  - simple-functions
  - small-bundle
  - small-compressed-bundle
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/descriptions/src/Descriptions.tsx:Descriptions
  - tusen-ai/naive-ui#src/timeline/src/TimelineItem.tsx:TimelineItem
  - tusen-ai/naive-ui#src/empty/src/Empty.tsx:Empty
  - tusen-ai/naive-ui#src/collapse/src/CollapseItem.tsx:CollapseItem
  - tusen-ai/naive-ui#src/dropdown/src/DropdownMenu.tsx:DropdownMenu
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: ef9f04debb58
---

# Heatmap

[← all components](../../README.md) · 58.1 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Heatmap
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Heatmap"]{1.000, 0.595, 0.143, 0.000, 0.182, 0.833, 1.000, 0.600, 0.750, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 5 | 59%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 18%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 83% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 60% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: activeColors, colorTheme, data, loadingData, fillCalendarLeading, firstDayOfWeek, loading, minimumColor, showColorIndicator, showWeekLabels, showMonthLabels, size, tooltip, xGap, yGap. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 119504 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 18315 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Complexity | Code Quality | 10% | No function in the component is too complex to follow. | The most complex function scores 28 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Typed inputs | API Design | 40% | Every input declares its type. | Add types to every public input. Untyped: activeColors, colorTheme, data, loadingData, firstDayOfWeek, size, tooltip, xGap, yGap. |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input defaults | API Design | 60% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Boolean inputs | API Design | 67% | Booleans that describe one choice between states are a single input listing the states. | Replace mutually exclusive boolean inputs with a single enum: showColorIndicator / showWeekLabels / showMonthLabels. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

11 elements, nested 6 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ div
│  └─ table
│     ├─ thead             conditionally rendered
│     │  └─ tr
│     │     └─ th          conditionally rendered
│     └─ tbody
└─ div
   ├─ $slots.footer
   └─ div
      └─ $slots.indicator
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **$slots.indicator** — Rhodist could not tell what kind of element <$slots.indicator> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Heatmap
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Heatmap: [0.93, 0.50] radius: 8, color: #1a7f37
    Descriptions: [0.82, 0.82]
    TimelineItem: [0.76, 0.90]
    Empty: [0.48, 0.83]
    CollapseItem: [0.38, 0.71]
    DropdownMenu: [0.19, 0.80]
    Result: [0.11, 0.82]
    Progress: [0.11, 0.72]
    FormItem: [0.08, 0.54]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.33 | 1 | [Descriptions](naive-ui-descriptions.md) |
| 0.33 | 1 | [TimelineItem](naive-ui-timelineitem.md) |
| 0.36 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |
| 0.36 | 1 | [CollapseItem](naive-ui-collapseitem.md) |
| 0.38 | 1 | [DropdownMenu](naive-ui-dropdownmenu.md) |
| 0.38 | 1 | [Result](naive-ui-result.md) |
| 0.38 | 1 | [Progress](naive-ui-progress.md) |
| 0.39 | 1 | [FormItem](naive-ui-formitem.md) |
| 0.40 | 1 | [ExpandTrigger](naive-ui-expandtrigger.md) |
| 0.40 | 1 | [Spin](naive-ui-spin.md) |
| 0.40 | 1 | [Grid](naive-ui-grid.md) |
| 0.40 | 1 | [ColorPickerTrigger](naive-ui-colorpickertrigger.md) |
| 0.40 | 1 | [TransferListItem · naive-ui](naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) |
| 0.40 | 1 | [TransferHeader · naive-ui](naive-ui-src-legacy-transfer-src-transferheader-transferheader.md) |
| 0.41 | 1 | [Message](naive-ui-message.md) |
| 0.41 | 1 | [Badge](naive-ui-badge.md) |
| 0.41 | 1 | [NotificationContainer](naive-ui-notificationcontainer.md) |
| 0.41 | 1 | [PageHeader](naive-ui-pageheader.md) |
| 0.41 | 1 | [Month](naive-ui-month.md) |
| 0.41 | 1 | [TransferHeader · naive-ui](naive-ui-src-transfer-src-transferheader-transferheader.md) |
| 0.41 | 1 | [QrCode](naive-ui-qrcode.md) |
| 0.41 | 1 | [Col](naive-ui-col.md) |
| 0.41 | 1 | [TransferListItem · naive-ui](naive-ui-src-legacy-transfer-src-transferlistitem-transferlistitem.md) |
| 0.41 | 1 | [Watermark](naive-ui-watermark.md) |
| 0.41 | 1 | [TabPane](naive-ui-tabpane.md) |
| 0.41 | 1 | [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) |
| 0.41 | 1 | [MessageProvider](naive-ui-messageprovider.md) |
| 0.41 | 1 | [Tab](naive-ui-tab.md) |
| 0.42 | 1 | [Log](naive-ui-log.md) |
| 0.42 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.42 | 1 | [PairPreset](naive-ui-pairpreset.md) |
| 0.42 | 1 | [Thing](naive-ui-thing.md) |
| 0.42 | 1 | [TreeNode](naive-ui-treenode.md) |
| 0.42 | 1 | [Notification](naive-ui-notification.md) |
| 0.42 | 1 | [InputPreset](naive-ui-inputpreset.md) |
| 0.42 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.42 | 1 | [PanelHeader](naive-ui-panelheader.md) |
| 0.42 | 1 | [NzSliderTrack](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidertrack.md) |
| 0.42 | 1 | [Time](naive-ui-time.md) |
| 0.42 | 1 | [LogLoader](naive-ui-logloader.md) |

## Where these numbers came from

- Source: `src/heatmap/src/Heatmap.tsx`
- Read on 2026-12-02
- Fingerprint `ef9f04debb58`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
