---
name: CheckboxExternalFormTest
repository: rhodist-pilot/bits-ui
source: tests/src/tests/checkbox/checkbox-external-form-test.svelte
framework: Svelte
written or installed: written
owner: none
score: 77.53
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - input documentation
  - state coverage
  - style overrides
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# CheckboxExternalFormTest

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CheckboxExternalFormTest
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["CheckboxExternalFormTest"]{1.0000, 0.8000, 0.0000, 0.8000, 1.0000, 1.0000, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: onFormSubmit. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Checkbox.Root"] --> c["CheckboxExternalFormTest"]
```

## Similarity

```mermaid
quadrantChart
    title CheckboxExternalFormTest
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CheckboxExternalFormTest: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxTest: [0.69, 0.54]
    CheckboxGroupTest: [0.55, 0.47]
    ComboboxMultiTest: [0.55, 0.38]
    SelectMultiTest: [0.55, 0.39]
    Form · base-ui/react: [0.39, 0.53]
    Form · naive-ui: [0.38, 0.25]
    Form · next: [0.37, 0.33]
    Form · radix-ui/react-form: [0.23, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxTest](tests-checkboxtest.md) | tests | Svelte | 80.1 | Both are mains. Both have a form that can submit a form, and have a form in a main and a main. | Only CheckboxTest has text that can show content, and has a button in a form and text in a form. |
| [CheckboxGroupTest](tests-checkboxgrouptest.md) | tests | Svelte | 75.5 | Both are mains. Both have a form that can submit a form, and have a form in a main and a main. | Only CheckboxGroupTest has a button that can be pressed, has text that can show content, and has a button in a form. |
| [ComboboxMultiTest](tests-comboboxmultitest.md) | tests | Svelte | 70.3 | Both are mains. Both have a form that can submit a form, and have a form in a main and a main. | Only ComboboxMultiTest has a button that can show content and be pressed, and has a button in a form. |
| [SelectMultiTest](tests-selectmultitest.md) | tests | Svelte | 71.1 | Both are mains. Both have a form that can submit a form, and have a form in a main and a main. | Only SelectMultiTest has a button that can show content and be pressed, and has a button in a form. |
| [Form · @base-ui/react](../mui-base-ui/base-ui-react-form.md) | @base-ui/react | React | 79.6 | Both have a form that can submit a form. | This one is a main and Form · @base-ui/react is a form. Only this one has a form in a main. Only Form · @base-ui/react has a form that can show content. |
| [Form · naive-ui](../rhodist-pilot-naive-ui/naive-ui-form.md) | naive-ui | Vue | 62.5 | Both have a form that can submit a form. | This one is a main and Form · naive-ui is a form. Only this one has a form in a main. Only Form · naive-ui has a form that can show content, and has room for content in a form. |
| [Form · next](../vercel-next-js/next-form.md) | next | React | 67.2 | Both have a form that can submit a form. | This one is a main and Form · next is a form. Only this one has a form in a main. Only Form · next can appear only sometimes, and has a form that can show content. |
| [Form · @radix-ui/react-form](../rhodist-pilot-primitives/radix-ui-react-form-form.md) | @radix-ui/react-form | React | 73.7 | Both have a form that can submit a form. | This one is a main and Form · @radix-ui/react-form is a form. Only this one has a form in a main. Only Form · @radix-ui/react-form has a form that can reset a form and show content. |
