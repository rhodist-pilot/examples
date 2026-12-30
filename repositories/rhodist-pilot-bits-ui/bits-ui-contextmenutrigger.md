---
name: ContextMenuTrigger
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/context-menu/components/context-menu-trigger.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 66.12
findings:
  - component description
  - edge case coverage
  - element access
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
rhodist version: source-253f0ffe9790
---

# ContextMenuTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ContextMenuTrigger
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["ContextMenuTrigger"]{1.0000, 0.7333, 0.1286, 0.0000, 0.7857, 0.9167, 1.0000, 0.4000, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: id, ref, child, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 46.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 156.8 KB of code from outside its repository, mostly from runed, @floating-ui/core, @floating-ui/dom. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 7.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["FloatingLayer.Anchor"] --> c["ContextMenuTrigger"]
  c --> u0["SsrIdsTest"]
```

**Components built on ContextMenuTrigger**

- [SsrIdsTest](bits-ui-ssridstest.md)

## Similarity

```mermaid
quadrantChart
    title ContextMenuTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ContextMenuTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    FilterDropdown: [0.33, 0.27]
    NavigationMenuTest: [0.25, 0.58]
    ScrollingList: [0.25, 0.80]
    NzPageHeader: [0.23, 0.56]
    SliderThumb: [0.20, 0.51]
    NzInputWrapper: [0.19, 0.65]
    Form.Item: [0.19, 0.41]
    ItemHolder: [0.19, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FilterDropdown](../rhodist-pilot-ant-design/antd-filterdropdown.md) | antd | React | 52.5 | Both can take focus, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [NavigationMenuTest](tests-navigationmenutest.md) | tests | Svelte | 71.1 | Both can take focus and appear only sometimes. | Only this one can show content, and has room for content. Only NavigationMenuTest has a button in a main. Not found in this one: what it is for. |
| [ScrollingList](../rhodist-pilot-spark-web/spark-ui-components-scrollinglist.md) | @spark-ui/components | React | 84.4 | Both can take focus and show content, and have room for content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [NzPageHeader](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzpageheader.md) | ng-zorro-antd | Angular | 69.5 | Both can take focus, appear only sometimes and show content, and have room for content. | Only NzPageHeader can be pressed. Not found in either: what it is for. |
| [SliderThumb](bits-ui-sliderthumb.md) | bits-ui | Svelte | 66.6 | Both can take focus, appear only sometimes and show content, and have room for content. | Only SliderThumb has text that can respond to keys. Not found in either: what it is for. |
| [NzInputWrapper](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzinputwrapper.md) | ng-zorro-antd | Angular | 75.1 | Both can take focus, appear only sometimes and show content, and have room for content. | Only NzInputWrapper has a button that can be pressed, and has a button in text. Not found in either: what it is for. |
| [Form.Item](../rhodist-pilot-ant-design/antd-form-item.md) | antd | React | 60.9 | Both can take focus, appear only sometimes and show content, and have room for content. | Only Form.Item has text that can carry a label. Not found in either: what it is for. |
| [ItemHolder](../rhodist-pilot-ant-design/antd-itemholder.md) | antd | React | 60.5 | Both can take focus, appear only sometimes and show content, and have room for content. | Only ItemHolder has text that can carry a label. Not found in either: what it is for. |
