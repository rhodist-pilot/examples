---
name: ComboboxTrigger
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/combobox/components/combobox-trigger.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 66.64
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
  - typed inputs
  - usage examples
  - usage guidance
very similar components:
  - AlertDialogAction
  - AlertDialogCancel
  - ToastAction
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ComboboxTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ComboboxTrigger"]{1.0000, 1.0000, 0.4000, 0.0714, 0.0000, 0.7857, 0.9167, 1.0000, 0.4000, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: id, ref, child, children, type. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: id, ref, child, children, type. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 79.1 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["ComboboxTrigger"] --> u0["SsrIdsTest"]
```

**Components built on ComboboxTrigger**

- [SsrIdsTest](bits-ui-ssridstest.md)

## Similarity

```mermaid
quadrantChart
    title ComboboxTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComboboxTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialogAction: [0.82, 0.48]
    AlertDialogCancel: [0.82, 0.50]
    ToastAction: [0.75, 0.81]
    BaseAction: [0.73, 0.68]
    Button · docs: [0.73, 0.55]
    Button · playground-vue: [0.73, 0.47]
    Button · fixture/feature-react-composition: [0.73, 0.62]
    ExtendedFloatingActionButton: [0.73, 0.89]
```

The most similar is AlertDialogAction. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialogAction](bits-ui-alertdialogaction.md) | bits-ui | Svelte | 65.6 | Both are buttons. Both can appear only sometimes, have a button that can show content and be pressed, and have room for content in a button. | — |
| [AlertDialogCancel](bits-ui-alertdialogcancel.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both can appear only sometimes, have a button that can show content and be pressed, and have room for content in a button. | — |
| [ToastAction](../mui-base-ui/base-ui-react-toastaction.md) | @base-ui/react | React | 85.5 | Both are buttons. Both can appear only sometimes, and have a button that can show content and be pressed. | Only this one has room for content in a button and room for content. |
| [BaseAction](../rhodist-pilot-known-components/fixture-feature-rendered-by-tag-baseaction.md) | @fixture/feature-rendered-by-tag | Vue | 77.2 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | Only this one can appear only sometimes, and has room for content. |
| [Button · docs](docs-docs-src-lib-components-ui-button-button-button.md) | docs | Svelte | 69.7 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | Only this one can appear only sometimes, and has room for content. |
| [Button · playground-vue](../rhodist-pilot-headlessui/playground-vue-button.md) | playground-vue | Vue | 64.8 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | Only this one can appear only sometimes, and has room for content. |
| [Button · @fixture/feature-react-composition](../rhodist-pilot-known-components/fixture-feature-react-composition-button.md) | @fixture/feature-react-composition | React | 73.9 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | Only this one can appear only sometimes, and has room for content. |
| [ExtendedFloatingActionButton](../rhodist-pilot-spark-android/spark-extendedfloatingactionbutton.md) | spark | Jetpack Compose | 89.9 | Both are buttons. Both have a button that can show content and be pressed, and have room for content in a button. | Only this one can appear only sometimes, and has room for content. |
