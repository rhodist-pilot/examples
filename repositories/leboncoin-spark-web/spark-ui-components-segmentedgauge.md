---
component: leboncoin/spark-web#packages/components/src/segmented-gauge/SegmentedGauge.tsx:SegmentedGauge
name: SegmentedGauge
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 82.36
dimensions:
  accessibility: 1
  api-design: 0.8167
  code-quality: 0.9416
  composition: 1
  dependencies: 0.6354
  documentation: 0.8125
  i18n: 0.5334
  performance: 0.7385
  resilience: 0.1818
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - component-description
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - null-tolerance
  - peer-dependency-correctness
  - pluralization
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/circular-meter/CircularMeter.tsx:CircularMeter
  - leboncoin/spark-web#packages/components/src/meter/Meter.tsx:Meter
  - leboncoin/spark-web#packages/components/src/divider/Divider.tsx:Divider
  - leboncoin/spark-web#packages/components/src/input/InputGroup.tsx:InputGroup
  - ant-design/ant-design#components/layout/layout.tsx:Layout
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e760c3812e67
---

# SegmentedGauge

[← all components](../../README.md) · 82.4 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SegmentedGauge
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SegmentedGauge"]{1.000, 1.000, 0.817, 0.813, 0.740, 0.739, 0.942, 0.635, 0.533, 0.182, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 82% |
| Documentation | 0.10 | 70% | 6 of 7 | 81% |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 3 of 5 | 74% |
| Code Quality | 0.08 | 70% | 7 of 8 | 94% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 2 | 53% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 18%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. |
| Input defaults | API Design | 20% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Missing optional inputs | Resilience & Error Handling | 36% | Every optional input can be left out without breaking the component. | Add defensive access for the 7 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 5 deep: 0 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SegmentedGaugeContext
└─ div                             text from computed  ·  aria-labelledby="(dynamic)"  ·  aria-label="(dynamic)"  ·  aria-describedby="(dynamic)"
   └─ Fragment                     when children is false
      ├─ SegmentedGaugeTrack       text from i18n
      │  └─ SegmentedGaugeSegment  for each item
      └─ SegmentedGaugeLabel       text from prop  ·  when description is true
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| SegmentedGaugeContext | `./SegmentedGaugeContext` | _not audited_ |
| SegmentedGaugeLabel | `./SegmentedGaugeLabel` | _not audited_ |
| SegmentedGaugeSegment | `./SegmentedGaugeSegment` | _not audited_ |
| SegmentedGaugeTrack | `./SegmentedGaugeTrack` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title SegmentedGauge
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SegmentedGauge: [0.93, 0.50] radius: 8, color: #1a7f37
    CircularMeter: [0.82, 0.60]
    Meter: [0.72, 0.54]
    Divider: [0.71, 0.67]
    InputGroup: [0.70, 0.14]
    Layout: [0.65, 0.46]
    Progress: [0.38, 0.40]
    Avatar.Group: [0.21, 0.10]
    ProgressTrackerView: [0.08, 0.12]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.38 | 1 | [CircularMeter](spark-ui-components-circularmeter.md) |
| 0.39 | 1 | [Meter](spark-ui-components-meter.md) |
| 0.39 | 1 | [Divider](spark-ui-components-divider.md) |
| 0.39 | 1 | [InputGroup](spark-ui-components-inputgroup.md) |
| 0.39 | 1 | [Layout](../ant-design-ant-design/antd-layout.md) |
| 0.41 | 1 | [Progress](spark-ui-components-progress.md) |
| 0.42 | 1 | [Avatar.Group](../ant-design-ant-design/antd-avatar-group.md) |
| 0.42 | 1 | [ProgressTrackerView](../leboncoin-spark-ios/sparkcomponentprogresstracker-progresstrackerview.md) |
| 0.43 | 1 | [Carousel](spark-ui-components-carousel.md) |
| 0.43 | 2 | [Combobox.Item](spark-ui-components-combobox-item.md), [Dropdown.Item](spark-ui-components-dropdown-item.md) |
| 0.43 | 1 | [RatingDisplay](spark-ui-components-ratingdisplay.md) |
| 0.43 | 1 | [FileUpload.RejectedFile](spark-ui-components-fileupload-rejectedfile.md) |
| 0.44 | 1 | [FormField.StateMessage](spark-ui-components-formfield-statemessage.md) |
| 0.44 | 3 | [Combobox.Group](spark-ui-components-combobox-group.md), [Dropdown.Group](spark-ui-components-dropdown-group.md), [Select.Group](spark-ui-components-select-group.md) |
| 0.44 | 1 | [Table.BulkBar](spark-ui-components-table-bulkbar.md) |
| 0.44 | 1 | [SegmentedControl](spark-ui-components-segmentedcontrol.md) |
| 0.44 | 1 | [ProgressTracker](spark-ui-components-progresstracker.md) |
| 0.44 | 2 | [Dialog.CloseButton](spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](spark-ui-components-drawer-closebutton.md) |
| 0.44 | 1 | [ProgressBarView](../leboncoin-spark-ios/sparkcomponentprogressbar-progressbarview.md) |
| 0.44 | 1 | [FormField.CharactersCount](spark-ui-components-formfield-characterscount.md) |
| 0.44 | 1 | [FileUpload.Trigger](spark-ui-components-fileupload-trigger.md) |
| 0.44 | 1 | [Skeleton.Line](spark-ui-components-skeleton-line.md) |
| 0.44 | 1 | [ScrollingList](spark-ui-components-scrollinglist.md) |
| 0.44 | 2 | [Combobox](spark-ui-components-combobox.md), [Dropdown](spark-ui-components-dropdown.md) |
| 0.44 | 1 | [Popover](spark-ui-components-packages-components-src-tabs-tabspopoverabstraction-popover.md) |
| 0.44 | 1 | [NzSpaceCompact](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzspacecompact.md) |
| 0.44 | 1 | [Tabs](spark-ui-components-tabs.md) |
| 0.45 | 1 | [Pagination](spark-ui-components-pagination.md) |
| 0.45 | 1 | [SparkRatingDisplay](../leboncoin-spark-ios/sparkcomponentrating-sparkratingdisplay.md) |
| 0.45 | 1 | [Accordion](spark-ui-components-accordion.md) |
| 0.45 | 1 | [Slider.Thumb](spark-ui-components-slider-thumb.md) |
| 0.45 | 2 | [FormField.Label](spark-ui-components-formfield-label.md), [Slider.Label](spark-ui-components-slider-label.md) |
| 0.45 | 1 | [Tabs.Trigger](spark-ui-components-tabs-trigger.md) |
| 0.45 | 1 | [Affix](../ant-design-ant-design/antd-affix.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/segmented-gauge/SegmentedGauge.tsx`
- Read on 2026-12-02
- Fingerprint `e760c3812e67`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
