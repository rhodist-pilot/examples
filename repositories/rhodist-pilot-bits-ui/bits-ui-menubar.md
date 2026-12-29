---
name: Menubar
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/menubar/components/menubar.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 71.4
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

# Menubar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Menubar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Menubar"]{1.0000, 1.0000, 0.7500, 0.2143, 0.0000, 0.7857, 0.9167, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: id, children, child, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 79.8 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 20.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title Menubar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Menubar · bits-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    Menubar · radix-ui/react-menubar: [0.43, 0.62]
    ColorInput: [0.20, 0.41]
    Card · spark: [0.19, 0.84]
    Card · spark: [0.19, 0.83]
    DropdownMenuItem: [0.19, 0.81]
    RefAutoComplete: [0.19, 0.60]
    ShortNavigationBarItem: [0.19, 0.79]
    WideNavigationRailItem: [0.19, 0.69]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Menubar · @radix-ui/react-menubar](../rhodist-pilot-primitives/radix-ui-react-menubar-menubar.md) | @radix-ui/react-menubar | React | 78.4 | Both are menu bars. Both have a menu bar that can show content. | Only this one can appear only sometimes, and has room for content in a menu bar. Only Menubar · @radix-ui/react-menubar can react to focus, take focus and be pressed. |
| [ColorInput](../rhodist-pilot-ant-design/antd-colorinput.md) | antd | React | 65.9 | Both can appear only sometimes and show content, and have room for content. | Only this one has room for content in a menu bar. Not found in ColorInput: what it is for. |
| [Card · spark](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-card.md) | spark | Jetpack Compose | 91.8 | Both can appear only sometimes and show content, and have room for content. | Only this one has room for content in a menu bar and a menu bar. Not found in Card · spark: what it is for. |
| [Card · spark](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-card.md) | spark | Jetpack Compose | 90.9 | Both can appear only sometimes and show content, and have room for content. | Only this one has room for content in a menu bar and a menu bar. Not found in Card · spark: what it is for. |
| [DropdownMenuItem](../rhodist-pilot-spark-android/spark-dropdownmenuitem.md) | spark | Jetpack Compose | 90.0 | Both can appear only sometimes and show content, and have room for content. | Only this one has room for content in a menu bar and a menu bar. Not found in DropdownMenuItem: what it is for. |
| [RefAutoComplete](../rhodist-pilot-ant-design/antd-refautocomplete.md) | antd | React | 77.5 | Both can appear only sometimes and show content, and have room for content. | Only this one has room for content in a menu bar and a menu bar. Not found in RefAutoComplete: what it is for. |
| [ShortNavigationBarItem](../compose-material3/material3-shortnavigationbaritem.md) | material3 | Jetpack Compose | 89.0 | Both can appear only sometimes and show content, and have room for content. | Only this one has room for content in a menu bar and a menu bar. Not found in ShortNavigationBarItem: what it is for. |
| [WideNavigationRailItem](../compose-material3/material3-widenavigationrailitem.md) | material3 | Jetpack Compose | 82.7 | Both can appear only sometimes and show content, and have room for content. | Only this one has room for content in a menu bar and a menu bar. Not found in WideNavigationRailItem: what it is for. |
