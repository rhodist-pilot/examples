---
component: leboncoin/spark-web#packages/components/src/segmented-gauge/SegmentedGaugeSegment.tsx:SegmentedGauge.Segment
name: SegmentedGauge.Segment
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 85.11
dimensions:
  accessibility: 1
  api-design: 0.9167
  code-quality: 0.9684
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.6875
  i18n: 1
  performance: 0.7385
  resilience: 0.5
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: 1
findings: 10
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/segmented-gauge/SegmentedGaugeTrack.tsx:SegmentedGauge.Track
  - leboncoin/spark-web#packages/components/src/input/InputLeadingAddon.tsx:InputGroup.LeadingAddon
  - leboncoin/spark-web#packages/components/src/input/InputTrailingAddon.tsx:InputGroup.TrailingAddon
  - leboncoin/spark-web#packages/components/src/dropdown/DropdownDivider.tsx:Dropdown.Divider
  - leboncoin/spark-web#packages/components/src/alert-dialog/AlertDialogBody.tsx:AlertDialog.Body
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 09b28b9c2e02
---

# SegmentedGauge.Segment

[← all components](../../README.md) · 85.1 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SegmentedGauge.Segment
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SegmentedGauge.Segment"]{1.000, 1.000, 0.917, 0.688, 0.740, 0.739, 0.968, 0.635, 1.000, 0.500, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 2 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 92% |
| Documentation | 0.10 | 70% | 5 of 7 | 69%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 3 of 5 | 74% |
| Code Quality | 0.08 | 70% | 8 of 8 | 97% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 50% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div          text from prop
├─ children  text from prop  ·  slot: default
└─ div       when isCurrent is true  ·  aria-hidden="true"
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SegmentedGauge.Segment
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SegmentedGauge.Segment: [0.93, 0.50] radius: 8, color: #1a7f37
    SegmentedGauge.Track: [0.82, 0.33]
    InputGroup.LeadingAddon +1 tied: [0.44, 0.30]
    Dropdown.Divider: [0.33, 0.29]
    AlertDialog.Body +1 tied: [0.23, 0.37]
    Stepper.Input: [0.15, 0.19]
    Drawer.Body: [0.14, 0.32]
    Popover.Content: [0.11, 0.36]
    Wave: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.12 | 1 | [SegmentedGauge.Track](spark-ui-components-segmentedgauge-track.md) |
| 0.17 | 2 | [InputGroup.LeadingAddon](spark-ui-components-inputgroup-leadingaddon.md), [InputGroup.TrailingAddon](spark-ui-components-inputgroup-trailingaddon.md) |
| 0.18 | 1 | [Dropdown.Divider](spark-ui-components-dropdown-divider.md) |
| 0.20 | 2 | [AlertDialog.Body](spark-ui-components-alertdialog-body.md), [Dialog.Body](spark-ui-components-dialog-body.md) |
| 0.21 | 1 | [Stepper.Input](spark-ui-components-stepper-input.md) |
| 0.21 | 1 | [Drawer.Body](spark-ui-components-drawer-body.md) |
| 0.21 | 1 | [Popover.Content](spark-ui-components-popover-content.md) |
| 0.22 | 1 | [Wave](../tusen-ai-naive-ui/naive-ui-wave.md) |
| 0.22 | 2 | [Popover.Anchor](spark-ui-components-popover-anchor.md), [Popover.Trigger](spark-ui-components-popover-trigger.md) |
| 0.22 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |
| 0.22 | 1 | [Combobox.Empty](spark-ui-components-combobox-empty.md) |
| 0.22 | 1 | [InputOTP.Group](spark-ui-components-inputotp-group.md) |
| 0.22 | 1 | [MenuDivider](../tusen-ai-naive-ui/naive-ui-menudivider.md) |
| 0.22 | 1 | [DropdownRenderOption](../tusen-ai-naive-ui/naive-ui-dropdownrenderoption.md) |
| 0.23 | 1 | [Combobox.Popover](spark-ui-components-combobox-popover.md) |
| 0.23 | 2 | [Combobox.Label](spark-ui-components-combobox-label.md), [Dropdown.Label](spark-ui-components-dropdown-label.md) |
| 0.23 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.23 | 1 | [CascaderSubmenu](../tusen-ai-naive-ui/naive-ui-cascadersubmenu.md) |
| 0.23 | 1 | [DropdownDivider](../tusen-ai-naive-ui/naive-ui-dropdowndivider.md) |
| 0.23 | 1 | [Col](../tusen-ai-naive-ui/naive-ui-col.md) |
| 0.23 | 1 | [NzDropdownMenu](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) |
| 0.23 | 1 | [NzListItemMetaDescription](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.23 | 1 | [InputOTP.Separator](spark-ui-components-inputotp-separator.md) |
| 0.24 | 1 | [Timeline](../tusen-ai-naive-ui/naive-ui-timeline.md) |
| 0.24 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.24 | 1 | [NzSliderTrack](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidertrack.md) |
| 0.24 | 1 | [HomeSwitch](../huntabyte-bits-ui/docs-homeswitch.md) |
| 0.24 | 1 | [CommandGroupItems](../huntabyte-bits-ui/bits-ui-commandgroupitems.md) |
| 0.24 | 4 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md), [UploadDragger](../tusen-ai-naive-ui/naive-ui-uploaddragger.md) |
| 0.24 | 1 | [InputAddon](spark-ui-components-inputaddon.md) |
| 0.24 | 1 | [Steps](../huntabyte-bits-ui/docs-steps.md) |
| 0.24 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/segmented-gauge/SegmentedGaugeSegment.tsx`
- Read on 2026-12-02
- Fingerprint `09b28b9c2e02`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
