---
name: DropdownMenuFieldsetDisabledTest
repository: rhodist-pilot/bits-ui
source: tests/src/tests/dropdown-menu/dropdown-menu-fieldset-disabled-test.svelte
framework: Svelte
written or installed: written
owner: none
score: 70.24
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - input documentation
  - state coverage
  - style overrides
  - translatable text
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - ComboboxFieldsetDisabledTest
  - SelectFieldsetDisabledTest
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# DropdownMenuFieldsetDisabledTest

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DropdownMenuFieldsetDisabledTest
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["DropdownMenuFieldsetDisabledTest"]{1.0000, 0.4000, 0.0000, 0.7400, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: open. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 2 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: open. Add a type to each one. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DropdownMenu.Content"] --> c["DropdownMenuFieldsetDisabledTest"]
  p1["DropdownMenu.Item"] --> c
  p2["DropdownMenu.Portal"] --> c
  p3["DropdownMenu.Root"] --> c
  p4["DropdownMenu.Trigger"] --> c
```

## Similarity

```mermaid
quadrantChart
    title DropdownMenuFieldsetDisabledTest
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DropdownMenuFieldsetDisabledTest: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxFieldsetDisabledTest: [0.84, 0.51]
    SelectFieldsetDisabledTest: [0.84, 0.51]
    FieldsetRoot: [0.47, 0.73]
    MenuFilterRadioGroup: [0.47, 0.65]
    MenuRadioGroupPlain: [0.47, 0.67]
    CustomStepper: [0.46, 0.50]
    Input.OTP: [0.31, 0.43]
    DateFieldInput: [0.28, 0.49]
```

The most similar is ComboboxFieldsetDisabledTest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxFieldsetDisabledTest](tests-comboboxfieldsetdisabledtest.md) | tests | Svelte | 70.8 | Both are groups. Both have a group that can be disabled, and have text that can show content. | — |
| [SelectFieldsetDisabledTest](tests-selectfieldsetdisabledtest.md) | tests | Svelte | 70.8 | Both are groups. Both have a group that can be disabled, and have text that can show content. | — |
| [FieldsetRoot](../mui-base-ui/base-ui-react-fieldsetroot.md) | @base-ui/react | React | 84.2 | Both are groups. Both can show content, and have a group that can be disabled. | Only this one has text that can show content. Only FieldsetRoot has a group that can carry a label and show content. |
| [MenuFilterRadioGroup](../mui-base-ui/base-ui-react-menufilterradiogroup.md) | @base-ui/react | React | 79.0 | Both are groups. Both can show content, and have a group that can be disabled. | Only this one has text that can show content. Only MenuFilterRadioGroup has a group that can carry a label and show content. |
| [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) | @base-ui/react | React | 80.4 | Both are groups. Both can show content, and have a group that can be disabled. | Only this one has text that can show content. Only MenuRadioGroupPlain has a group that can carry a label and show content. |
| [CustomStepper](../rhodist-pilot-spark-android/spark-catalog-customstepper.md) | spark-catalog | Jetpack Compose | 70.4 | Both can be disabled, and have text that can show content. | Not found in CustomStepper: what it is for. |
| [Input.OTP](../rhodist-pilot-ant-design/antd-input-otp.md) | antd | React | 66.3 | Both are groups. Both have text that can show content, and have a group. | Only this one has a group that can be disabled, and has text. Only Input.OTP can appear only sometimes, has text that can be hidden, and has text in a group. |
| [DateFieldInput](bits-ui-datefieldinput.md) | bits-ui | Svelte | 69.8 | Both are groups. Both can show content, and have a group that can be disabled. | Only this one has text that can show content. Only DateFieldInput has a group that can carry a description, has a text field that can be hidden, and has a checkbox that can be hidden. |
