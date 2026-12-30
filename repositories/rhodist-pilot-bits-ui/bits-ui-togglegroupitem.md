---
name: ToggleGroupItem
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/toggle-group/components/toggle-group-item.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 71.66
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
very similar components:
  - ToolbarGroupItem
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ToggleGroupItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToggleGroupItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ToggleGroupItem"]{1.0000, 1.0000, 0.7500, 0.1531, 0.0000, 0.7857, 0.9167, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: children, child, ref, id, type. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 79.1 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title ToggleGroupItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ToggleGroupItem: [0.93, 0.50] radius: 8, color: #1a7f37
    ToolbarGroupItem: [0.89, 0.50]
    DialogClose: [0.64, 0.42]
    ToolbarButton: [0.64, 0.49]
    Toggle: [0.61, 0.52]
    AccordionTrigger: [0.59, 0.43]
    PaginationNextButton: [0.56, 0.43]
    PaginationPrevButton: [0.56, 0.43]
    Button: [0.55, 0.90]
```

The most similar is ToolbarGroupItem. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ToolbarGroupItem](bits-ui-toolbargroupitem.md) | bits-ui | Svelte | 71.7 | Both are buttons. Both have a button that can be on or off, stay pressed, respond to keys and take focus. | — |
| [DialogClose](bits-ui-dialogclose.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can respond to keys, take focus, be disabled and show content. | Only this one has a button that can be on or off and stay pressed. |
| [ToolbarButton](bits-ui-toolbarbutton.md) | bits-ui | Svelte | 71.3 | Both are buttons. Both have a button that can respond to keys, take focus, be disabled and show content. | Only this one has a button that can be on or off and stay pressed. |
| [Toggle](bits-ui-toggle.md) | bits-ui | Svelte | 72.7 | Both are buttons. Both have a button that can stay pressed, be disabled, show content and be pressed. | Only this one has a button that can be on or off, respond to keys and take focus. |
| [AccordionTrigger](bits-ui-accordiontrigger.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both have a button that can respond to keys, take focus, be disabled and show content. | Only this one has a button that can be on or off and stay pressed. Only AccordionTrigger has a button that can open and close. |
| [PaginationNextButton](bits-ui-paginationnextbutton.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both have a button that can respond to keys, be disabled, show content and be pressed. | Only this one has a button that can be on or off, stay pressed and take focus. |
| [PaginationPrevButton](bits-ui-paginationprevbutton.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both have a button that can respond to keys, be disabled, show content and be pressed. | Only this one has a button that can be on or off, stay pressed and take focus. |
| [Button](../rhodist-pilot-known-components/fixture-calibration-angular-button.md) | @fixture/calibration-angular | Angular | 95.8 | Both are buttons. Both have a button that can stay pressed, respond to keys, be disabled and show content. | Only this one has a button that can be on or off and take focus, and has room for content. Only Button has a button that can show that it is busy and carry a label, and has text that can be hidden. |
