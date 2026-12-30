---
name: FloatingLayerArrow
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/utilities/floating-layer/components/floating-layer-arrow.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 61.32
findings:
  - component description
  - composed content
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
  - Arrow
  - MenuArrow
  - PopoverArrow
  - TooltipArrow
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# FloatingLayerArrow

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FloatingLayerArrow
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["FloatingLayerArrow"]{1.0000, 0.4167, 0.0714, 0.0000, 0.7857, 0.9167, 1.0000, 0.5000, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: id, ref. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: id, ref. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 77.3 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Arrow"] --> c["FloatingLayerArrow"]
  c --> u0["MenuArrow"]
  c --> u1["PopoverArrow"]
  c --> u2["TooltipArrow"]
```

**Components built on FloatingLayerArrow**

- [MenuArrow](bits-ui-menuarrow.md)
- [PopoverArrow](bits-ui-popoverarrow.md)
- [TooltipArrow](bits-ui-tooltiparrow.md)

## Similarity

```mermaid
quadrantChart
    title FloatingLayerArrow
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FloatingLayerArrow: [0.93, 0.50] radius: 8, color: #1a7f37
    Arrow: [0.75, 0.58]
    MenuArrow: [0.75, 0.58]
    PopoverArrow: [0.75, 0.58]
    TooltipArrow: [0.75, 0.58]
    Combobox.ItemIndicator: [0.68, 0.83]
    Dropdown.ItemIndicator: [0.68, 0.82]
    FormField.StateMessage: [0.65, 0.76]
    SelectValue: [0.64, 0.54]
```

The most similar is Arrow. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Arrow](bits-ui-arrow.md) | bits-ui | Svelte | 66.2 | Both are text. Both can appear only sometimes, have text that can show content, and have an icon in text and room for content in text. | — |
| [MenuArrow](bits-ui-menuarrow.md) | bits-ui | Svelte | 66.3 | Both are text. Both can appear only sometimes, have text that can show content, and have an icon in text and room for content in text. | — |
| [PopoverArrow](bits-ui-popoverarrow.md) | bits-ui | Svelte | 66.3 | Both are text. Both can appear only sometimes, have text that can show content, and have an icon in text and room for content in text. | — |
| [TooltipArrow](bits-ui-tooltiparrow.md) | bits-ui | Svelte | 66.3 | Both are text. Both can appear only sometimes, have text that can show content, and have an icon in text and room for content in text. | — |
| [Combobox.ItemIndicator](../rhodist-pilot-spark-web/spark-ui-components-combobox-itemindicator.md) | @spark-ui/components | React | 80.8 | Both are text. Both can appear only sometimes, have text that can show content, and have an icon in text and room for content in text. | Only this one has room for content. Only Combobox.ItemIndicator has an icon that can show content. |
| [Dropdown.ItemIndicator](../rhodist-pilot-spark-web/spark-ui-components-dropdown-itemindicator.md) | @spark-ui/components | React | 80.4 | Both are text. Both can appear only sometimes, have text that can show content, and have an icon in text and room for content in text. | Only this one has room for content. Only Dropdown.ItemIndicator has an icon that can show content. |
| [FormField.StateMessage](../rhodist-pilot-spark-web/spark-ui-components-formfield-statemessage.md) | @spark-ui/components | React | 76.7 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content. | Only this one has an icon in text and room for content in text. Only FormField.StateMessage has an icon that can show content. |
| [SelectValue](bits-ui-selectvalue.md) | bits-ui | Svelte | 63.8 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has an icon that can draw a picture, and has an icon in text. |
