---
name: Calendar
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/calendar/components/calendar.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 69.03
findings:
  - component description
  - edge case coverage
  - element access
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Calendar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Calendar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Calendar"]{1.0000, 0.6700, 0.2882, 0.0000, 0.7857, 0.9167, 1.0000, 0.6897, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: child, children, id, ref, value, onValueChange, type. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input count.** The component takes 29 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 9 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 52.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 83.7 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 8.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["Calendar"] --> u0["SsrIdsTest"]
```

**Components built on Calendar**

- [SsrIdsTest](bits-ui-ssridstest.md)

## Similarity

```mermaid
quadrantChart
    title Calendar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Calendar: [0.93, 0.50] radius: 8, color: #1a7f37
    NavigationMenuList: [0.30, 0.69]
    TableBodyCellRenderer: [0.30, 0.40]
    RangeCalendar: [0.28, 0.51]
    PopoverClose: [0.27, 0.44]
    SliderThumb: [0.24, 0.46]
    CdkTree: [0.23, 0.82]
    ScrollingList.Items: [0.23, 0.67]
    Accordion: [0.23, 0.55]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NavigationMenuList](../mui-base-ui/base-ui-react-navigationmenulist.md) | @base-ui/react | React | 80.5 | Both can respond to keys, appear only sometimes and show content. | Only this one has room for content. Not found in either: what it is for. |
| [TableBodyCellRenderer](../rhodist-pilot-spark-web/spark-ui-components-tablebodycellrenderer.md) | @spark-ui/components | React | 63.1 | Both can respond to keys, appear only sometimes and show content. | Only this one has room for content. Only TableBodyCellRenderer has text in a cell. Not found in this one: what it is for. |
| [RangeCalendar](bits-ui-rangecalendar.md) | bits-ui | Svelte | 69.5 | Both can respond to keys, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [PopoverClose](bits-ui-popoverclose.md) | bits-ui | Svelte | 65.6 | Both can respond to keys, appear only sometimes and show content, and have room for content. | Only PopoverClose has a button that can be pressed. Not found in this one: what it is for. |
| [SliderThumb](bits-ui-sliderthumb.md) | bits-ui | Svelte | 66.6 | Both can respond to keys, appear only sometimes and show content, and have room for content. | Only SliderThumb has text that can take focus. Not found in either: what it is for. |
| [CdkTree](../angular-components/angular-cdk-cdktree.md) | @angular/cdk | Angular | 88.0 | Both can respond to keys and show content. | Only this one can appear only sometimes, and has room for content. Not found in this one: what it is for. |
| [ScrollingList.Items](../rhodist-pilot-spark-web/spark-ui-components-scrollinglist-items.md) | @spark-ui/components | React | 79.3 | Both can respond to keys and show content. | Only this one can appear only sometimes, and has room for content. Not found in this one: what it is for. |
| [Accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordion.md) | @radix-ui/react-accordion | React | 72.0 | Both can respond to keys, appear only sometimes and show content. | Not found in either: what it is for. |
