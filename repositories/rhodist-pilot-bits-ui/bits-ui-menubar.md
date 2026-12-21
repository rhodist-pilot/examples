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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, children, child, ref. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 79.8 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 20082 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title Menubar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Menubar · bits-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    Menubar · radix-ui/react-menubar: [0.43, 0.59]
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
| [Menubar · @radix-ui/react-menubar](../rhodist-pilot-primitives/radix-ui-react-menubar-menubar.md) | @radix-ui/react-menubar | React | 77.1 | Both are menu bars. Both have a menu bar that can show content. | Only this one can appear only sometimes, and has room for content in a menu bar. Only Menubar · @radix-ui/react-menubar can react to focus, take focus and be pressed. |
| [ColorInput](../rhodist-pilot-ant-design/antd-colorinput.md) | antd | React | 65.9 | Both can appear only sometimes and show content, and have room for content. | Only this one has room for content in a menu bar. Not found in ColorInput: what it is for. |
| [Card · spark](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-card.md) | spark | Jetpack Compose | 91.8 | Both can appear only sometimes and show content, and have room for content. | Only this one has room for content in a menu bar and a menu bar. Not found in Card · spark: what it is for. |
| [Card · spark](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-card.md) | spark | Jetpack Compose | 90.9 | Both can appear only sometimes and show content, and have room for content. | Only this one has room for content in a menu bar and a menu bar. Not found in Card · spark: what it is for. |
| [DropdownMenuItem](../rhodist-pilot-spark-android/spark-dropdownmenuitem.md) | spark | Jetpack Compose | 90.0 | Both can appear only sometimes and show content, and have room for content. | Only this one has room for content in a menu bar and a menu bar. Not found in DropdownMenuItem: what it is for. |
| [RefAutoComplete](../rhodist-pilot-ant-design/antd-refautocomplete.md) | antd | React | 77.5 | Both can appear only sometimes and show content, and have room for content. | Only this one has room for content in a menu bar and a menu bar. Not found in RefAutoComplete: what it is for. |
| [ShortNavigationBarItem](../compose-material3/material3-shortnavigationbaritem.md) | material3 | Jetpack Compose | 89.0 | Both can appear only sometimes and show content, and have room for content. | Only this one has room for content in a menu bar and a menu bar. Not found in ShortNavigationBarItem: what it is for. |
| [WideNavigationRailItem](../compose-material3/material3-widenavigationrailitem.md) | material3 | Jetpack Compose | 82.7 | Both can appear only sometimes and show content, and have room for content. | Only this one has room for content in a menu bar and a menu bar. Not found in WideNavigationRailItem: what it is for. |
