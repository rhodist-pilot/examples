---
name: Splitter
repository: rhodist-pilot/ant-design
source: components/splitter/Splitter.tsx
framework: React
written or installed: written
owner: none
score: 82.77
findings:
  - component description
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - simple functions
  - visual regression baseline
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Splitter

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Splitter
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Splitter"]{1.0000, 1.0000, 0.6939, 0.7500, 0.7692, 0.5000, 0.8625, 1.0000, 0.8000, 0.1000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 16 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 87.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 213.3 KB of code from outside its repository, mostly from @ant-design/cssinjs, @rc-component/util, @ant-design/cssinjs-utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 13.4 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 20 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: draggerIcon (slot). Rename them to match. _Effort: large._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, className, style, rootClassName, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 21 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["React.Fragment"] --> c["Splitter"]
  p1["ResizeObserver"] --> c
  c --> u0["Folder"]
```

**Components built on Splitter**

- [Folder](../ant-design-x/ant-design-x-folder.md)

## Similarity

```mermaid
quadrantChart
    title Splitter
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Splitter: [0.93, 0.50] radius: 8, color: #1a7f37
    Affix: [0.52, 0.44]
    Anchor: [0.52, 0.36]
    CalendarHeading: [0.52, 0.25]
    CommandGroup: [0.52, 0.30]
    CommandSeparator: [0.52, 0.28]
    DateRangeFieldDemo: [0.52, 0.12]
    DateRangePickerDemo: [0.52, 0.10]
    Folder: [0.52, 0.19]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Affix](antd-affix.md) | antd | React | 79.3 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in Affix: what it is for. |
| [Anchor](antd-anchor.md) | antd | React | 74.2 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in Anchor: what it is for. |
| [CalendarHeading](../rhodist-pilot-bits-ui/bits-ui-calendarheading.md) | bits-ui | Svelte | 68.1 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in CalendarHeading: what it is for. |
| [CommandGroup](../rhodist-pilot-bits-ui/bits-ui-commandgroup.md) | bits-ui | Svelte | 70.9 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in CommandGroup: what it is for. |
| [CommandSeparator](../rhodist-pilot-bits-ui/bits-ui-commandseparator.md) | bits-ui | Svelte | 69.8 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in CommandSeparator: what it is for. |
| [DateRangeFieldDemo](../rhodist-pilot-bits-ui/docs-daterangefielddemo.md) | docs | Svelte | 59.7 | Both can be hidden, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [DateRangePickerDemo](../rhodist-pilot-bits-ui/docs-daterangepickerdemo.md) | docs | Svelte | 59.0 | Both can be hidden, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [Folder](../ant-design-x/ant-design-x-folder.md) | @ant-design/x | React | 64.3 | Both can be hidden, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
