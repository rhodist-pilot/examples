---
name: Affix
repository: rhodist-pilot/ant-design
source: components/affix/index.tsx
framework: React
written or installed: written
owner: none
score: 79.29
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - interaction tests
  - null tolerance
  - simple functions
  - visual regression baseline
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Affix

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Affix
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Affix"]{1.0000, 1.0000, 0.8333, 0.6625, 0.3385, 0.5000, 0.7625, 1.0000, 1.0000, 0.3333, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 193.4 KB of code from outside its repository, most of it from @ant-design/cssinjs, @rc-component/util, @ant-design/cssinjs-utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 39435 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onTestUpdatePosition, style, prefixCls, className, rootClassName, children. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 29. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `index.tsx:210`: React Hook useEffect has missing dependencies: 'addListeners', and 'removeListeners'
  - `index.tsx:222`: React Hook useEffect has missing dependencies: 'addListeners', and 'removeListeners'
  - `index.tsx:227`: React Hook useEffect has a missing dependency: 'updatePosition'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ResizeObserver"] --> c["Affix"]
  c --> u0["Anchor"]
```

**Components built on Affix**

- [Anchor](antd-anchor.md)

## Similarity

```mermaid
quadrantChart
    title Affix
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Affix: [0.93, 0.50] radius: 8, color: #1a7f37
    CalendarHeading: [0.53, 0.27]
    CommandGroup: [0.53, 0.36]
    CommandSeparator: [0.53, 0.34]
    SegmentedGauge.Segment: [0.53, 0.55]
    DateRangeFieldDemo: [0.52, 0.17]
    DateRangePickerDemo: [0.52, 0.16]
    Folder: [0.52, 0.25]
    NzSplitter: [0.52, 0.37]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CalendarHeading](../rhodist-pilot-bits-ui/bits-ui-calendarheading.md) | bits-ui | Svelte | 65.3 | Both can be hidden, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [CommandGroup](../rhodist-pilot-bits-ui/bits-ui-commandgroup.md) | bits-ui | Svelte | 70.9 | Both can be hidden, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [CommandSeparator](../rhodist-pilot-bits-ui/bits-ui-commandseparator.md) | bits-ui | Svelte | 69.8 | Both can be hidden, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [SegmentedGauge.Segment](../rhodist-pilot-spark-web/spark-ui-components-segmentedgauge-segment.md) | @spark-ui/components | React | 82.3 | Both can be hidden, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [DateRangeFieldDemo](../rhodist-pilot-bits-ui/docs-daterangefielddemo.md) | docs | Svelte | 59.7 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for. Not found in DateRangeFieldDemo: what it is for and what it is made of. |
| [DateRangePickerDemo](../rhodist-pilot-bits-ui/docs-daterangepickerdemo.md) | docs | Svelte | 59.0 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for. Not found in DateRangePickerDemo: what it is for and what it is made of. |
| [Folder](../ant-design-x/ant-design-x-folder.md) | @ant-design/x | React | 64.3 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for. Not found in Folder: what it is for and what it is made of. |
| [NzSplitter](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzsplitter.md) | ng-zorro-antd | Angular | 71.3 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for. Not found in NzSplitter: what it is for and what it is made of. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
