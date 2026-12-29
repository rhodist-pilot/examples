---
name: PaginationPrevButton
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/pagination/components/pagination-prev-button.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 67.34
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
  - DialogClose
  - PaginationNextButton
  - ToolbarButton
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# PaginationPrevButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PaginationPrevButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["PaginationPrevButton"]{1.0000, 1.0000, 0.4167, 0.0714, 0.0000, 0.7857, 0.9167, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: id, child, children, ref, type, disabled. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: id, child, children, ref, type, disabled. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 79.1 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title PaginationPrevButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PaginationPrevButton: [0.93, 0.50] radius: 8, color: #1a7f37
    PaginationNextButton: [0.87, 0.50]
    DialogClose: [0.75, 0.49]
    ToolbarButton: [0.75, 0.57]
    PopoverClose: [0.72, 0.47]
    AccordionTrigger: [0.65, 0.50]
    PaginationPage: [0.63, 0.51]
    ChipDashed: [0.63, 0.87]
    FilledIconButton: [0.63, 0.83]
```

The most similar is PaginationNextButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PaginationNextButton](bits-ui-paginationnextbutton.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both have a button that can respond to keys, be disabled, show content and be pressed. | — |
| [DialogClose](bits-ui-dialogclose.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can respond to keys, be disabled, show content and be pressed. | Only DialogClose has a button that can take focus. |
| [ToolbarButton](bits-ui-toolbarbutton.md) | bits-ui | Svelte | 71.3 | Both are buttons. Both have a button that can respond to keys, be disabled, show content and be pressed. | Only ToolbarButton has a button that can take focus. |
| [PopoverClose](bits-ui-popoverclose.md) | bits-ui | Svelte | 65.6 | Both are buttons. Both can appear only sometimes, and have a button that can respond to keys, show content and be pressed. | Only this one has a button that can be disabled. |
| [AccordionTrigger](bits-ui-accordiontrigger.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both have a button that can respond to keys, be disabled, show content and be pressed. | Only AccordionTrigger has a button that can open and close and take focus. |
| [PaginationPage](bits-ui-paginationpage.md) | bits-ui | Svelte | 68.0 | Both are buttons. Both can appear only sometimes, and have a button that can respond to keys, show content and be pressed. | Only this one has a button that can be disabled. Only PaginationPage has a button that can carry a label. |
| [ChipDashed](../rhodist-pilot-spark-android/spark-chipdashed.md) | spark | Jetpack Compose | 89.4 | Both are buttons. Both have a button that can be disabled, show content and be pressed, and have room for content in a button. | Only this one can appear only sometimes, has a button that can respond to keys, and has room for content. |
| [FilledIconButton](../rhodist-pilot-spark-android/spark-fillediconbutton.md) | spark | Jetpack Compose | 86.9 | Both are buttons. Both have a button that can be disabled, show content and be pressed, and have room for content in a button. | Only this one can appear only sometimes, has a button that can respond to keys, and has room for content. |
