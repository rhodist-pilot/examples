---
name: CheckboxTest
repository: rhodist-pilot/bits-ui
source: tests/src/tests/checkbox/checkbox-test.svelte
framework: Svelte
written or installed: written
owner: none
score: 80.09
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - input documentation
  - state coverage
  - translatable text
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# CheckboxTest

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CheckboxTest
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["CheckboxTest"]{1.0000, 1.0000, 0.8333, 0.0000, 0.8000, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: checked, onFormSubmit. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 2 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Checkbox.Root"] --> c["CheckboxTest"]
```

## Similarity

```mermaid
quadrantChart
    title CheckboxTest
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CheckboxTest: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxGroupTest: [0.69, 0.42]
    CheckboxExternalFormTest: [0.69, 0.46]
    ComboboxMultiTest: [0.59, 0.34]
    SelectMultiTest: [0.59, 0.35]
    Form · base-ui/react: [0.34, 0.49]
    Form · naive-ui: [0.34, 0.21]
    Form · next: [0.32, 0.29]
    TooltipSingletonTest: [0.30, 0.34]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxGroupTest](tests-checkboxgrouptest.md) | tests | Svelte | 75.5 | Both are mains. Both have a form that can submit a form, have text that can show content, and have a form in a main and a button in a form. | Only CheckboxGroupTest can appear only sometimes, has a button that can be pressed, and has a button in a main. |
| [CheckboxExternalFormTest](tests-checkboxexternalformtest.md) | tests | Svelte | 77.5 | Both are mains. Both have a form that can submit a form, and have a form in a main and a main. | Only this one has text that can show content, and has a button in a form and text in a form. |
| [ComboboxMultiTest](tests-comboboxmultitest.md) | tests | Svelte | 70.3 | Both are mains. Both have a form that can submit a form, and have a form in a main, a button in a form and text in a form. | Only this one has text that can show content. Only ComboboxMultiTest can appear only sometimes, and has a button that can show content and be pressed. |
| [SelectMultiTest](tests-selectmultitest.md) | tests | Svelte | 71.1 | Both are mains. Both have a form that can submit a form, and have a form in a main, a button in a form and text in a form. | Only this one has text that can show content. Only SelectMultiTest can appear only sometimes, and has a button that can show content and be pressed. |
| [Form · @base-ui/react](../mui-base-ui/base-ui-react-form.md) | @base-ui/react | React | 79.6 | Both can show content, and have a form that can submit a form. | This one is a main and Form · @base-ui/react is a form. Only this one has text that can show content, and has a form in a main and a button in a form. Only Form · @base-ui/react has a form that can show content. |
| [Form · naive-ui](../rhodist-pilot-naive-ui/naive-ui-form.md) | naive-ui | Vue | 62.5 | Both can show content, and have a form that can submit a form. | This one is a main and Form · naive-ui is a form. Only this one has text that can show content, and has a form in a main and a button in a form. Only Form · naive-ui has a form that can show content, and has room for content in a form. |
| [Form · next](../vercel-next-js/next-form.md) | next | React | 67.2 | Both can show content, and have a form that can submit a form. | This one is a main and Form · next is a form. Only this one has text that can show content, and has a form in a main and a button in a form. Only Form · next can appear only sometimes, and has a form that can show content. |
| [TooltipSingletonTest](tests-tooltipsingletontest.md) | tests | Svelte | 70.2 | Both are mains. Both have text that can show content, and have a main. | Only this one has a form that can submit a form, and has a form in a main and a button in a form. Only TooltipSingletonTest has text in a main. |
