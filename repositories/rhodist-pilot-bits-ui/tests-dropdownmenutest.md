---
name: DropdownMenuTest
repository: rhodist-pilot/bits-ui
source: tests/src/tests/dropdown-menu/dropdown-menu-test.svelte
framework: Svelte
written or installed: written
owner: none
score: 74.79
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - few inputs
  - input documentation
  - state coverage
  - translatable text
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - ContextMenuForceMountTest
  - ContextMenuTest
  - DropdownMenuForceMountTest
  - PinInputTest
  - ToggleGroupMultiTest
  - ToggleGroupTest
  - ToolbarTest
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# DropdownMenuTest

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DropdownMenuTest
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["DropdownMenuTest"]{1.0000, 1.0000, 0.3200, 0.0000, 0.8000, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: checked, subChecked, radio, group, subRadio, open, triggerProps, contentProps, subContentProps, portalProps, subTriggerProps, checkboxGroupProps, openFocusOverride, subItemProps. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 17 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: checked, subChecked, radio, group, subRadio, open, triggerProps, contentProps, subContentProps, portalProps, subTriggerProps, checkboxGroupProps, openFocusOverride, subItemProps. Add a type to each one. _Effort: medium._
- **Input count.** The component takes 14 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DropdownMenu.CheckboxGroup"] --> c["DropdownMenuTest"]
  p1["DropdownMenu.CheckboxItem"] --> c
  p2["DropdownMenu.Content"] --> c
  p3["DropdownMenu.Group"] --> c
  p4["DropdownMenu.GroupHeading"] --> c
  p5["DropdownMenu.Item"] --> c
  p6["DropdownMenu.Portal"] --> c
  p7["DropdownMenu.RadioGroup"] --> c
  p8["DropdownMenu.RadioItem"] --> c
  p9["DropdownMenu.Root"] --> c
  p10["5 more"] --> c
```

## Similarity

```mermaid
quadrantChart
    title DropdownMenuTest
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DropdownMenuTest: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuForceMountTest: [0.87, 0.51]
    ContextMenuTest: [0.87, 0.50]
    DropdownMenuForceMountTest: [0.87, 0.51]
    ToolbarTest: [0.84, 0.39]
    PinInputTest: [0.74, 0.52]
    ToggleGroupMultiTest: [0.74, 0.43]
    ToggleGroupTest: [0.74, 0.43]
    RadioGroupTest: [0.73, 0.44]
```

The most similar is ContextMenuForceMountTest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuForceMountTest](tests-contextmenuforcemounttest.md) | tests | Svelte | 75.6 | Both are mains. Both have a button that can carry a label, show content and be pressed, and have text that can show content. | — |
| [ContextMenuTest](tests-contextmenutest.md) | tests | Svelte | 75.0 | Both are mains. Both have a button that can carry a label, show content and be pressed, and have text that can show content. | — |
| [DropdownMenuForceMountTest](tests-dropdownmenuforcemounttest.md) | tests | Svelte | 75.6 | Both are mains. Both have a button that can carry a label, show content and be pressed, and have text that can show content. | — |
| [ToolbarTest](tests-toolbartest.md) | tests | Svelte | 68.4 | Both are mains. Both have a button that can carry a label, show content and be pressed, and have text that can show content. | Only this one can appear only sometimes. |
| [PinInputTest](tests-pininputtest.md) | tests | Svelte | 76.2 | Both are mains. Both have a button that can carry a label, show content and be pressed, and have a button in a main. | Only this one has text that can show content, and has text in a main. |
| [ToggleGroupMultiTest](tests-togglegroupmultitest.md) | tests | Svelte | 70.7 | Both are mains. Both have a button that can carry a label, show content and be pressed, and have a button in a main. | Only this one has text that can show content, and has text in a main. |
| [ToggleGroupTest](tests-togglegrouptest.md) | tests | Svelte | 70.7 | Both are mains. Both have a button that can carry a label, show content and be pressed, and have a button in a main. | Only this one has text that can show content, and has text in a main. |
| [RadioGroupTest](tests-radiogrouptest.md) | tests | Svelte | 71.1 | Both are mains. Both have a button that can carry a label, show content and be pressed, and have text that can show content. | Only RadioGroupTest has a button that can take focus. |
