---
name: PopselectPanel
repository: rhodist-pilot/naive-ui
source: src/popselect/src/PopselectPanel.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 64.6
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# PopselectPanel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PopselectPanel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["PopselectPanel"]{1.0000, 0.6083, 0.2143, 0.0000, 0.5000, 0.8250, 1.0000, 0.8000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: multiple, value, cancelable, options, size, scrollable, onUpdate:value, onUpdateValue, onMouseenter, onMouseleave, renderLabel, showCheckmark, nodeProps, virtualScroll, onChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 107.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 206.2 KB of code from outside its repository, mostly from lodash-es, vueuc, treemate. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 16.9 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: value, options, size, onUpdate:value, onUpdateValue, onMouseenter, onMouseleave, renderLabel, nodeProps, onChange. Add a type to each one. _Effort: medium._
- **Input count.** The component takes 15 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 24 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NInternalSelectMenu"] --> c["PopselectPanel"]
```

## Similarity

```mermaid
quadrantChart
    title PopselectPanel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PopselectPanel: [0.93, 0.50] radius: 8, color: #1a7f37
    CascaderSelectMenu: [0.42, 0.58]
    SelectMenu: [0.42, 0.39]
    Tabs: [0.41, 0.37]
    BodyWrapper: [0.39, 0.55]
    TabsButton: [0.38, 0.53]
    Modal: [0.38, 0.50]
    NModalEnvironment: [0.38, 0.46]
    NModalProvider: [0.38, 0.38]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CascaderSelectMenu](naive-ui-cascaderselectmenu.md) | naive-ui | Vue | 69.3 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Not found in either: what it is for. |
| [SelectMenu](naive-ui-selectmenu.md) | naive-ui | Vue | 57.9 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Not found in either: what it is for. |
| [Tabs](naive-ui-tabs.md) | naive-ui | Vue | 57.1 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only Tabs can work in a form, and has a button that can be disabled. Not found in either: what it is for. |
| [BodyWrapper](naive-ui-bodywrapper.md) | naive-ui | Vue | 67.5 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only BodyWrapper can work in a form, and has a button that can be disabled. Not found in either: what it is for. |
| [TabsButton](naive-ui-tabsbutton.md) | naive-ui | Vue | 66.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll and react to hover. Only TabsButton can work in a form, and has a button that can be disabled. Not found in this one: what it is for. |
| [Modal](naive-ui-modal.md) | naive-ui | Vue | 64.4 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only Modal can work in a form and appear elsewhere on the page, and has a button that can be disabled. Not found in either: what it is for. |
| [NModalEnvironment](naive-ui-nmodalenvironment.md) | naive-ui | Vue | 62.2 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only NModalEnvironment can work in a form and appear elsewhere on the page, and has a button that can be disabled. Not found in either: what it is for. |
| [NModalProvider](naive-ui-nmodalprovider.md) | naive-ui | Vue | 57.2 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only NModalProvider can work in a form and appear elsewhere on the page, and has a button that can be disabled. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
