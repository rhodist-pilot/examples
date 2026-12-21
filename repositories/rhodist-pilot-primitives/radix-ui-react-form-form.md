---
name: Form
repository: rhodist-pilot/primitives
source: packages/react/form/src/form.tsx
framework: React
written or installed: written
owner: none
score: 72.11
findings:
  - component description
  - composed content
  - edge case coverage
  - error containment
  - few runtime dependencies
  - few todos
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 0.3.0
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
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Form"]{1.0000, 0.8333, 0.0714, 0.7692, 0.7857, 0.7550, 1.0000, 0.2500, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onClearServerErrors, \_\_scopeForm. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 21. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 627 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `form.tsx:74`: Empty fallbacks in spreads are unnecessary
  - `form.tsx:119`: Empty fallbacks in spreads are unnecessary

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.form"] --> c["Form"]
```

## Similarity

```mermaid
quadrantChart
    title Form
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Form · radix-ui/react-form: [0.93, 0.50] radius: 8, color: #1a7f37
    Form · base-ui/react: [0.61, 0.63]
    Form · next: [0.60, 0.40]
    Form · naive-ui: [0.57, 0.34]
    Home · playground-react: [0.30, 0.11]
    Home · playground-react: [0.30, 0.09]
    App: [0.27, 0.14]
    CheckboxExternalFormTest: [0.23, 0.59]
    RadioGroupFormResetTest: [0.22, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Form · @base-ui/react](../mui-base-ui/base-ui-react-form.md) | @base-ui/react | React | 79.6 | Both are forms. Both have a form that can show content and submit a form. | Only this one has a form that can reset a form. |
| [Form · next](../vercel-next-js/next-form.md) | next | React | 66.1 | Both are forms. Both have a form that can show content and submit a form. | Only this one has a form that can reset a form. Only Form · next can appear only sometimes. |
| [Form · naive-ui](../rhodist-pilot-naive-ui/naive-ui-form.md) | naive-ui | Vue | 62.5 | Both are forms. Both have a form that can show content and submit a form. | Only this one has a form that can reset a form. Only Form · naive-ui has room for content in a form. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md) | playground-react | React | 48.9 | Both are forms. Both can show content, and have a form that can submit a form. | Only this one has a form that can reset a form and show content. Only Home · playground-react can be read-only and appear elsewhere on the page, and has an icon that can be pressed. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md) | playground-react | React | 47.3 | Both are forms. Both can show content, and have a form that can submit a form. | Only this one has a form that can reset a form and show content. Only Home · playground-react can be read-only and appear elsewhere on the page, and has an icon that can be pressed. |
| [App](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-combinations-form-app.md) | playground-react | React | 50.4 | Both are forms. Both can show content, and have a form that can submit a form. | Only this one has a form that can reset a form and show content. Only App can be read-only, and has a link that can open somewhere else and go somewhere. |
| [CheckboxExternalFormTest](../rhodist-pilot-bits-ui/tests-checkboxexternalformtest.md) | tests | Svelte | 77.5 | Both have a form that can submit a form. | This one is a form and CheckboxExternalFormTest is a main. Only this one has a form that can reset a form and show content. Only CheckboxExternalFormTest has a form in a main. |
| [RadioGroupFormResetTest](../rhodist-pilot-bits-ui/tests-radiogroupformresettest.md) | tests | Svelte | 75.6 | Both are forms. Both can show content, and have a form. | Only this one has a form that can reset a form, show content and submit a form. Only RadioGroupFormResetTest has a button that can be pressed, has text that can show content, and has a button in a form. |
