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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: inline, labelWidth, labelAlign, labelPlacement, model, rules, disabled, size, showRequireMark, requireMarkPlacement, showFeedback, onSubmit, showLabel, validateMessages. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 100.3 KB of code from outside its repository, most of it from lodash-es, seemly, css-render. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: labelWidth, labelAlign, labelPlacement, model, rules, size, showRequireMark, requireMarkPlacement, onSubmit, showLabel, validateMessages. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 14 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 20. Extract conditions into named helpers, or decompose the function. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Form
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Form · naive-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    Form · base-ui/react: [0.81, 0.79]
    Form · next: [0.78, 0.56]
    Form · radix-ui/react-form: [0.57, 0.66]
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
| [Form · next](../vercel-next-js/next-form.md) | next | React | 66.1 | Both are forms. Both have a form that can show content and submit a form. | Only this one has room for content in a form. Only Form · next can appear only sometimes. |
| [Form · @radix-ui/react-form](../rhodist-pilot-primitives/radix-ui-react-form-form.md) | @radix-ui/react-form | React | 72.1 | Both are forms. Both have a form that can show content and submit a form. | Only this one has room for content in a form. Only Form · @radix-ui/react-form has a form that can reset a form. |
| [CheckboxExternalFormTest](../rhodist-pilot-bits-ui/tests-checkboxexternalformtest.md) | tests | Svelte | 77.5 | Both have a form that can submit a form. | This one is a form and CheckboxExternalFormTest is a main. Only this one has a form that can show content, and has room for content in a form. Only CheckboxExternalFormTest has a form in a main. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md) | playground-react | React | 48.9 | Both are forms. Both can show content, have a form that can submit a form, and have room for content in a form. | Only this one has a form that can show content. Only Home · playground-react can be read-only and appear elsewhere on the page, and has an icon that can be pressed. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md) | playground-react | React | 47.3 | Both are forms. Both can show content, have a form that can submit a form, and have room for content in a form. | Only this one has a form that can show content. Only Home · playground-react can be read-only and appear elsewhere on the page, and has an icon that can be pressed. |
| [CheckboxTest](../rhodist-pilot-bits-ui/tests-checkboxtest.md) | tests | Svelte | 80.1 | Both can show content, and have a form that can submit a form. | This one is a form and CheckboxTest is a main. Only this one has a form that can show content, and has room for content in a form. Only CheckboxTest has text that can show content, and has a form in a main and a button in a form. |
| [App](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-combinations-form-app.md) | playground-react | React | 50.4 | Both are forms. Both can show content, and have a form that can submit a form. | Only this one has a form that can show content, and has room for content in a form. Only App can be read-only, and has a link that can open somewhere else and go somewhere. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
