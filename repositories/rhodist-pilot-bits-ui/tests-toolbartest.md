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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: multipleProps, singleProps. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 8 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: multipleProps, singleProps. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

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
