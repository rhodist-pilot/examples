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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: checked, subChecked, radio, group, subRadio, open, triggerProps, contentProps, subContentProps, portalProps, subTriggerProps, checkboxGroupProps, openFocusOverride, subItemProps. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 17 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: checked, subChecked, radio, group, subRadio, open, triggerProps, contentProps, subContentProps, portalProps, subTriggerProps, checkboxGroupProps, openFocusOverride, subItemProps. _Effort: medium._
- **Input count.** The component takes 14 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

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
