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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, ref. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: id, ref. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 77.3 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
    SelectValue: [0.64, 0.49]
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
| [SelectValue](bits-ui-selectvalue.md) | bits-ui | Svelte | 60.9 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has an icon that can draw a picture, and has an icon in text. |
