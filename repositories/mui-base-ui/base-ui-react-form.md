---
name: Form
repository: mui/base-ui
source: form/Form.mjs
framework: React
written or installed: installed
author: MUI Team
score: 79.63
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - simple functions
very similar components:
  - Form · naive-ui
  - Form · next
component version: 1.9.0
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
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Composition & Integration"], a7["Security"]
  curve c["Form"]{1.0000, 1.0000, 0.0000, 0.8572, 0.8292, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 17. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `Form.mjs:21`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `Form.mjs:22`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `Form.mjs:28`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 17510 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["FormContext.Provider"] --> c["Form"]
```

## Similarity

```mermaid
quadrantChart
    title Form
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Form · base-ui/react: [0.93, 0.50] radius: 8, color: #1a7f37
    Form · next: [0.83, 0.27]
    Form · naive-ui: [0.81, 0.21]
    Form · radix-ui/react-form: [0.61, 0.37]
    CheckboxExternalFormTest: [0.39, 0.47]
    Home · playground-react: [0.34, 0.03]
    Home · playground-react: [0.34, 0.03]
    CheckboxTest: [0.34, 0.51]
    App: [0.30, 0.03]
```

The most similar is Form · next. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Form · next](../vercel-next-js/next-form.md) | next | React | 66.1 | Both are forms. Both have a form that can show content and submit a form. | Only Form · next can appear only sometimes. |
| [Form · naive-ui](../rhodist-pilot-naive-ui/naive-ui-form.md) | naive-ui | Vue | 62.5 | Both are forms. Both have a form that can show content and submit a form. | Only Form · naive-ui has room for content in a form. |
| [Form · @radix-ui/react-form](../rhodist-pilot-primitives/radix-ui-react-form-form.md) | @radix-ui/react-form | React | 72.1 | Both are forms. Both have a form that can show content and submit a form. | Only Form · @radix-ui/react-form has a form that can reset a form. |
| [CheckboxExternalFormTest](../rhodist-pilot-bits-ui/tests-checkboxexternalformtest.md) | tests | Svelte | 77.5 | Both have a form that can submit a form. | This one is a form and CheckboxExternalFormTest is a main. Only this one has a form that can show content. Only CheckboxExternalFormTest has a form in a main. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md) | playground-react | React | 48.9 | Both are forms. Both can show content, and have a form that can submit a form. | Only this one has a form that can show content. Only Home · playground-react can be read-only and appear elsewhere on the page, and has an icon that can be pressed. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md) | playground-react | React | 47.3 | Both are forms. Both can show content, and have a form that can submit a form. | Only this one has a form that can show content. Only Home · playground-react can be read-only and appear elsewhere on the page, and has an icon that can be pressed. |
| [CheckboxTest](../rhodist-pilot-bits-ui/tests-checkboxtest.md) | tests | Svelte | 80.1 | Both can show content, and have a form that can submit a form. | This one is a form and CheckboxTest is a main. Only this one has a form that can show content. Only CheckboxTest has text that can show content, and has a form in a main and a button in a form. |
| [App](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-combinations-form-app.md) | playground-react | React | 50.4 | Both are forms. Both can show content, and have a form that can submit a form. | Only this one has a form that can show content. Only App can be read-only, and has a link that can open somewhere else and go somewhere. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
