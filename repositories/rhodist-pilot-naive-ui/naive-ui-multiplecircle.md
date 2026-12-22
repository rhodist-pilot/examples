---
name: MultipleCircle
repository: rhodist-pilot/naive-ui
source: src/progress/src/MultipleCircle.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 72.17
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# MultipleCircle

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MultipleCircle
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["MultipleCircle"]{1.0000, 1.0000, 0.7722, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: clsPrefix, viewBoxWidth, percentage, strokeWidth, circleGap, showIndicator, fillColor, railColor, railStyle. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: percentage, fillColor, railColor, railStyle. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["MultipleCircle"] --> u0["Progress"]
```

**Components built on MultipleCircle**

- [Progress](naive-ui-progress.md)

## Similarity

```mermaid
quadrantChart
    title MultipleCircle
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MultipleCircle: [0.93, 0.50] radius: 8, color: #1a7f37
    Affix: [0.40, 0.62]
    CalendarHeading: [0.40, 0.38]
    CommandGroup: [0.40, 0.48]
    CommandSeparator: [0.40, 0.46]
    SegmentedGauge.Segment: [0.40, 0.67]
    DateRangeFieldDemo: [0.36, 0.29]
    DateRangePickerDemo: [0.36, 0.28]
    Folder: [0.36, 0.37]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Affix](../rhodist-pilot-ant-design/antd-affix.md) | antd | React | 79.3 | Both can be hidden, appear only sometimes and show content, and have room for content. | Only this one has an icon that can draw a picture. Not found in either: what it is for. |
| [CalendarHeading](../rhodist-pilot-bits-ui/bits-ui-calendarheading.md) | bits-ui | Svelte | 65.3 | Both can be hidden, appear only sometimes and show content, and have room for content. | Only this one has an icon that can draw a picture. Not found in either: what it is for. |
| [CommandGroup](../rhodist-pilot-bits-ui/bits-ui-commandgroup.md) | bits-ui | Svelte | 70.9 | Both can be hidden, appear only sometimes and show content, and have room for content. | Only this one has an icon that can draw a picture. Not found in either: what it is for. |
| [CommandSeparator](../rhodist-pilot-bits-ui/bits-ui-commandseparator.md) | bits-ui | Svelte | 69.8 | Both can be hidden, appear only sometimes and show content, and have room for content. | Only this one has an icon that can draw a picture. Not found in either: what it is for. |
| [SegmentedGauge.Segment](../rhodist-pilot-spark-web/spark-ui-components-segmentedgauge-segment.md) | @spark-ui/components | React | 82.3 | Both can be hidden, appear only sometimes and show content, and have room for content. | Only this one has an icon that can draw a picture. Not found in either: what it is for. |
| [DateRangeFieldDemo](../rhodist-pilot-bits-ui/docs-daterangefielddemo.md) | docs | Svelte | 59.7 | Both can be hidden, appear only sometimes and show content. | Only this one has an icon that can draw a picture. Not found in this one: what it is for. Not found in DateRangeFieldDemo: what it is for and what it is made of. |
| [DateRangePickerDemo](../rhodist-pilot-bits-ui/docs-daterangepickerdemo.md) | docs | Svelte | 59.0 | Both can be hidden, appear only sometimes and show content. | Only this one has an icon that can draw a picture. Not found in this one: what it is for. Not found in DateRangePickerDemo: what it is for and what it is made of. |
| [Folder](../ant-design-x/ant-design-x-folder.md) | @ant-design/x | React | 64.3 | Both can be hidden, appear only sometimes and show content. | Only this one has an icon that can draw a picture. Not found in this one: what it is for. Not found in Folder: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
