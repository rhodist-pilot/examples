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
rhodist version: source-104857db1256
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

- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 193.4 KB of code from outside its repository, mostly from @ant-design/cssinjs, @rc-component/util, @ant-design/cssinjs-utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 39.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: onTestUpdatePosition, style, prefixCls, className, rootClassName, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Code Quality

- **Complexity.** One function has 29 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `index.tsx:210`: React Hook useEffect has missing dependencies: 'addListeners', and 'removeListeners'
  - `index.tsx:222`: React Hook useEffect has missing dependencies: 'addListeners', and 'removeListeners'
  - `index.tsx:227`: React Hook useEffect has a missing dependency: 'updatePosition'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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
