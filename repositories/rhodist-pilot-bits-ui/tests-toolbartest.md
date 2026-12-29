---
name: ToolbarTest
repository: rhodist-pilot/bits-ui
source: tests/src/tests/toolbar/toolbar-test.svelte
framework: Svelte
written or installed: written
owner: none
score: 68.4
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - input defaults
  - input documentation
  - null tolerance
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
  - DropdownMenuTest
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ToolbarTest

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToolbarTest
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ToolbarTest"]{1.0000, 1.0000, 0.2000, 0.0000, 0.8000, 1.0000, 1.0000, 1.0000, 0.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: multipleProps, singleProps. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 8 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: multipleProps, singleProps. Add a type to each one. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Toolbar.Button"] --> c["ToolbarTest"]
  p1["Toolbar.Group"] --> c
  p2["Toolbar.GroupItem"] --> c
  p3["Toolbar.Link"] --> c
  p4["Toolbar.Root"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ToolbarTest
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ToolbarTest: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuForceMountTest: [0.84, 0.62]
    ContextMenuTest: [0.84, 0.61]
    DropdownMenuForceMountTest: [0.84, 0.62]
    DropdownMenuTest: [0.84, 0.61]
    PinInputTest: [0.71, 0.63]
    ToggleGroupMultiTest: [0.71, 0.54]
    ToggleGroupTest: [0.71, 0.54]
    RadioGroupTest: [0.70, 0.54]
```

The most similar is ContextMenuForceMountTest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuForceMountTest](tests-contextmenuforcemounttest.md) | tests | Svelte | 75.6 | Both are mains. Both have a button that can carry a label, show content and be pressed, and have text that can show content. | Only ContextMenuForceMountTest can appear only sometimes. |
| [ContextMenuTest](tests-contextmenutest.md) | tests | Svelte | 75.0 | Both are mains. Both have a button that can carry a label, show content and be pressed, and have text that can show content. | Only ContextMenuTest can appear only sometimes. |
| [DropdownMenuForceMountTest](tests-dropdownmenuforcemounttest.md) | tests | Svelte | 75.6 | Both are mains. Both have a button that can carry a label, show content and be pressed, and have text that can show content. | Only DropdownMenuForceMountTest can appear only sometimes. |
| [DropdownMenuTest](tests-dropdownmenutest.md) | tests | Svelte | 74.8 | Both are mains. Both have a button that can carry a label, show content and be pressed, and have text that can show content. | Only DropdownMenuTest can appear only sometimes. |
| [PinInputTest](tests-pininputtest.md) | tests | Svelte | 76.2 | Both are mains. Both have a button that can carry a label, show content and be pressed, and have a button in a main. | Only this one has text that can show content, and has text in a main. Only PinInputTest can appear only sometimes. |
| [ToggleGroupMultiTest](tests-togglegroupmultitest.md) | tests | Svelte | 70.7 | Both are mains. Both have a button that can carry a label, show content and be pressed, and have a button in a main. | Only this one has text that can show content, and has text in a main. Only ToggleGroupMultiTest can appear only sometimes. |
| [ToggleGroupTest](tests-togglegrouptest.md) | tests | Svelte | 70.7 | Both are mains. Both have a button that can carry a label, show content and be pressed, and have a button in a main. | Only this one has text that can show content, and has text in a main. Only ToggleGroupTest can appear only sometimes. |
| [RadioGroupTest](tests-radiogrouptest.md) | tests | Svelte | 71.1 | Both are mains. Both have a button that can carry a label, show content and be pressed, and have text that can show content. | Only RadioGroupTest can appear only sometimes, and has a button that can take focus. |
