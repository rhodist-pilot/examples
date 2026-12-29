---
name: SelectScrollDownButton
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/select/components/select-scroll-down-button.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 69.76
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
rhodist version: source-104857db1256
---

# SelectScrollDownButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectScrollDownButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SelectScrollDownButton"]{1.0000, 1.0000, 0.7333, 0.1286, 0.0000, 0.7857, 0.9167, 1.0000, 0.4000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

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
- **Dependency weight.** The component brings in 79.4 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Mounted"] --> c["SelectScrollDownButton"]
```

## Similarity

```mermaid
quadrantChart
    title SelectScrollDownButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectScrollDownButton · bits-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectScrollUpButton · bits-ui: [0.29, 0.50]
    App: [0.27, 0.25]
    DrawerSwipeArea: [0.26, 0.81]
    Popup: [0.26, 0.39]
    Group: [0.26, 0.59]
    Transfer.List: [0.26, 0.59]
    SelectScrollDownButton · radix-ui/react-select: [0.25, 0.49]
    SelectScrollUpButton · radix-ui/react-select: [0.25, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SelectScrollUpButton · bits-ui](bits-ui-selectscrollupbutton.md) | bits-ui | Svelte | 69.8 | Both can react to hover, be hidden, be pressed and appear only sometimes. | Not found in either: what it is for. |
| [App](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) | playground-react | React | 54.9 | Both can react to hover, be pressed and appear only sometimes, and have room for content. | Only this one can be hidden. Not found in either: what it is for. |
| [DrawerSwipeArea](../mui-base-ui/base-ui-react-drawerswipearea.md) | @base-ui/react | React | 88.2 | Both can react to hover, be hidden, be pressed and show content. | Only this one can appear only sometimes. Not found in this one: what it is for. Not found in DrawerSwipeArea: what it is for and what it is made of. |
| [Popup](../react-component-trigger/rc-component-trigger-popup.md) | @rc-component/trigger | React | 63.1 | Both can react to hover, be pressed and appear only sometimes, and have room for content. | Only this one can be hidden. Not found in either: what it is for. |
| [Group](../rhodist-pilot-ant-design/antd-components-checkbox-group-group.md) | antd | React | 75.3 | Both can react to hover, be pressed and appear only sometimes, and have room for content. | Only this one can be hidden. Not found in either: what it is for. |
| [Transfer.List](../rhodist-pilot-ant-design/antd-transfer-list.md) | antd | React | 74.9 | Both can react to hover, be pressed and appear only sometimes, and have room for content. | Only this one can be hidden. Not found in either: what it is for. |
| [SelectScrollDownButton · @radix-ui/react-select](../rhodist-pilot-primitives/radix-ui-react-select-selectscrolldownbutton.md) | @radix-ui/react-select | React | 69.0 | Both can react to hover, be hidden, be pressed and appear only sometimes. | Only SelectScrollDownButton · @radix-ui/react-select can appear elsewhere on the page. Not found in this one: what it is for. Not found in SelectScrollDownButton · @radix-ui/react-select: what it is for and what it is made of. |
| [SelectScrollUpButton · @radix-ui/react-select](../rhodist-pilot-primitives/radix-ui-react-select-selectscrollupbutton.md) | @radix-ui/react-select | React | 69.0 | Both can react to hover, be hidden, be pressed and appear only sometimes. | Only SelectScrollUpButton · @radix-ui/react-select can appear elsewhere on the page. Not found in this one: what it is for. Not found in SelectScrollUpButton · @radix-ui/react-select: what it is for and what it is made of. |
