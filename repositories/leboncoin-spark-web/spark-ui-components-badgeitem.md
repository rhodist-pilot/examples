---
component: leboncoin/spark-web#packages/components/src/badge/BadgeItem.tsx:BadgeItem
name: BadgeItem
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 78.54
dimensions:
  accessibility: 0.75
  api-design: 0.9
  code-quality: 1
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.7625
  i18n: 0
  performance: 0.697
  resilience: 0.4
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - null-tolerance
  - peer-dependency-correctness
  - semantic-elements
  - small-dependency-tree
  - translatable-text
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/avatar/AvatarOnlineBadge.tsx:Avatar.OnlineBadge
  - leboncoin/spark-web#packages/components/src/badge/Badge.tsx:Badge
  - leboncoin/spark-web#packages/components/src/kbd/Kbd.tsx:Kbd
  - leboncoin/spark-web#packages/components/src/input/InputAddon.tsx:InputAddon
  - leboncoin/spark-web#packages/components/src/alert-dialog/AlertDialogOverlay.tsx:AlertDialog.Overlay
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 9487c68bd5fe
---

# BadgeItem

[← all components](../../README.md) · 78.5 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title BadgeItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["BadgeItem"]{0.750, 1.000, 0.900, 0.762, 0.740, 0.697, 1.000, 0.635, 0.000, 0.400, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 3 of 4 | 75%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 90% |
| Documentation | 0.10 | 70% | 6 of 7 | 76% |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 40%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Input defaults | API Design | 40% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 40% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
span  text from computed  ·  role="status"
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Badge](spark-ui-components-badge.md) | 76.6 |

## How it compares

```mermaid
quadrantChart
    title BadgeItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    BadgeItem: [0.93, 0.50] radius: 8, color: #1a7f37
    Avatar.OnlineBadge: [0.82, 0.59]
    Badge +1 tied: [0.23, 0.41]
    InputAddon: [0.22, 0.50]
    AlertDialog.Overlay +15 tied: [0.21, 0.45]
    SegmentedGauge.Segment: [0.16, 0.65]
    WaFormatBytes: [0.15, 0.47]
    Spinner: [0.11, 0.34]
    ScrollAreaCorner: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 1 | [Avatar.OnlineBadge](spark-ui-components-avatar-onlinebadge.md) |
| 0.30 | 2 | [Badge](spark-ui-components-badge.md), [Kbd](spark-ui-components-kbd.md) |
| 0.30 | 1 | [InputAddon](spark-ui-components-inputaddon.md) |
| 0.30 | 16 | [AlertDialog.Overlay](spark-ui-components-alertdialog-overlay.md), [AlertDialog.Title](spark-ui-components-alertdialog-title.md), [Chip.LeadingIcon](spark-ui-components-chip-leadingicon.md), [Chip.TrailingIcon](spark-ui-components-chip-trailingicon.md), [Dialog.Overlay](spark-ui-components-dialog-overlay.md), [Dialog.Title](spark-ui-components-dialog-title.md) and 10 more |
| 0.30 | 1 | [SegmentedGauge.Segment](spark-ui-components-segmentedgauge-segment.md) |
| 0.30 | 1 | [WaFormatBytes](../shoelace-style-webawesome/awesome-me-webawesome-waformatbytes.md) |
| 0.30 | 1 | [Spinner](spark-ui-components-spinner.md) |
| 0.31 | 1 | [ScrollAreaCorner](../huntabyte-bits-ui/bits-ui-scrollareacorner.md) |
| 0.31 | 1 | [ScrollAreaThumb](../huntabyte-bits-ui/bits-ui-scrollareathumb.md) |
| 0.31 | 3 | [DatePickerContent](../huntabyte-bits-ui/bits-ui-datepickercontent.md), [DatePickerContentStatic](../huntabyte-bits-ui/bits-ui-datepickercontentstatic.md), [FloatingLayerArrow](../huntabyte-bits-ui/bits-ui-floatinglayerarrow.md) |
| 0.31 | 1 | [NavigationMenuViewport](../huntabyte-bits-ui/bits-ui-navigationmenuviewport.md) |
| 0.31 | 3 | [MenuArrow](../huntabyte-bits-ui/bits-ui-menuarrow.md), [PopoverArrow](../huntabyte-bits-ui/bits-ui-popoverarrow.md), [TooltipArrow](../huntabyte-bits-ui/bits-ui-tooltiparrow.md) |
| 0.31 | 1 | [WaRelativeTime](../shoelace-style-webawesome/awesome-me-webawesome-warelativetime.md) |
| 0.31 | 1 | [CalendarSpreadPropsTest](../sveltejs-kit/tests-calendarspreadpropstest.md) |
| 0.31 | 1 | [Popover.CloseButton](spark-ui-components-popover-closebutton.md) |
| 0.31 | 1 | [AlertDialog.Content](spark-ui-components-alertdialog-content.md) |
| 0.31 | 1 | [Drawer.Content](spark-ui-components-drawer-content.md) |
| 0.32 | 1 | [NzDescriptionsItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdescriptionsitem.md) |
| 0.32 | 1 | [Drawer.Footer](spark-ui-components-drawer-footer.md) |
| 0.32 | 1 | [ProgressBarView](../leboncoin-spark-ios/sparkcomponentprogressbar-progressbarview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 16. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/badge/BadgeItem.tsx`
- Read on 2026-12-02
- Fingerprint `9487c68bd5fe`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
