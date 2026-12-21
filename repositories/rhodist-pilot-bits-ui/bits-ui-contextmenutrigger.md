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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, ref, child, children. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 45953 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 156.8 KB of code from outside its repository, most of it from runed, @floating-ui/core, @floating-ui/dom. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 7583 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
