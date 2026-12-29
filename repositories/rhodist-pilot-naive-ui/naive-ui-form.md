---
name: Form
repository: rhodist-pilot/naive-ui
source: src/form/src/Form.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 62.46
findings:
  - component description
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - simple functions
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components:
  - Form · @base-ui/react
  - Form · next
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Form

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Form
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Form"]{1.0000, 0.6524, 0.2143, 0.0000, 0.5000, 0.8750, 1.0000, 0.2857, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: inline, labelWidth, labelAlign, labelPlacement, model, rules, disabled, size, showRequireMark, requireMarkPlacement, showFeedback, onSubmit, showLabel, validateMessages. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 100.3 KB of code from outside its repository, mostly from lodash-es, seemly, css-render. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: labelWidth, labelAlign, labelPlacement, model, rules, size, showRequireMark, requireMarkPlacement, onSubmit, showLabel, validateMessages. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 14 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Code Quality

- **Complexity.** One function has 20 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Form
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Form · naive-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    Form · base-ui/react: [0.81, 0.79]
    Form · next: [0.78, 0.58]
    Form · radix-ui/react-form: [0.57, 0.69]
    CheckboxExternalFormTest: [0.38, 0.75]
    Home · playground-react: [0.36, 0.27]
    Home · playground-react: [0.36, 0.25]
    CheckboxTest: [0.34, 0.79]
    App: [0.30, 0.30]
```

The most similar is Form · @base-ui/react. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Form · @base-ui/react](../mui-base-ui/base-ui-react-form.md) | @base-ui/react | React | 79.6 | Both are forms. Both have a form that can show content and submit a form. | Only this one has room for content in a form. |
| [Form · next](../vercel-next-js/next-form.md) | next | React | 67.2 | Both are forms. Both have a form that can show content and submit a form. | Only this one has room for content in a form. Only Form · next can appear only sometimes. |
| [Form · @radix-ui/react-form](../rhodist-pilot-primitives/radix-ui-react-form-form.md) | @radix-ui/react-form | React | 73.7 | Both are forms. Both have a form that can show content and submit a form. | Only this one has room for content in a form. Only Form · @radix-ui/react-form has a form that can reset a form. |
| [CheckboxExternalFormTest](../rhodist-pilot-bits-ui/tests-checkboxexternalformtest.md) | tests | Svelte | 77.5 | Both have a form that can submit a form. | This one is a form and CheckboxExternalFormTest is a main. Only this one has a form that can show content, and has room for content in a form. Only CheckboxExternalFormTest has a form in a main. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md) | playground-react | React | 48.9 | Both are forms. Both can show content, have a form that can submit a form, and have room for content in a form. | Only this one has a form that can show content. Only Home · playground-react can be read-only and appear elsewhere on the page, and has an icon that can be pressed. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md) | playground-react | React | 47.3 | Both are forms. Both can show content, have a form that can submit a form, and have room for content in a form. | Only this one has a form that can show content. Only Home · playground-react can be read-only and appear elsewhere on the page, and has an icon that can be pressed. |
| [CheckboxTest](../rhodist-pilot-bits-ui/tests-checkboxtest.md) | tests | Svelte | 80.1 | Both can show content, and have a form that can submit a form. | This one is a form and CheckboxTest is a main. Only this one has a form that can show content, and has room for content in a form. Only CheckboxTest has text that can show content, and has a form in a main and a button in a form. |
| [App](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-combinations-form-app.md) | playground-react | React | 50.4 | Both are forms. Both can show content, and have a form that can submit a form. | Only this one has a form that can show content, and has room for content in a form. Only App can be read-only, and has a link that can open somewhere else and go somewhere. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
