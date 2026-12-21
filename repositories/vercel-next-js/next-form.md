---
name: Form
repository: vercel/next.js
source: dist/esm/client/form.js
framework: React
written or installed: installed
owner: none
score: 66.1
findings:
  - component description
  - composed content
  - few runtime dependencies
  - few todos
  - import hygiene
  - input documentation
  - required input defaults
  - simple functions
  - tree shakability
  - typed inputs
very similar components:
  - Form · @base-ui/react
  - Form · naive-ui
component version: 16.2.11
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
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["Form"]{1.0000, 0.5000, 0.0000, 0.4524, 0.8458, 1.0000, 0.3333, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: replace, scroll, prefetch. _Effort: small._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'scroll', 'prefetch', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: replace, scroll, prefetch. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Deferred work.** Resolve or file issues for the 2 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 13. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Other versions in this audit

The organization also uses these versions of this component. Each is scored separately.

| Version | Where | Score |
| :--- | :--- | ---: |
| 16.2.2 | installed from vercel/next.js | 59.9 |

## Similarity

```mermaid
quadrantChart
    title Form
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Form · next: [0.93, 0.50] radius: 8, color: #1a7f37
    Form · base-ui/react: [0.83, 0.73]
    Form · naive-ui: [0.78, 0.44]
    Form · radix-ui/react-form: [0.60, 0.60]
    CheckboxExternalFormTest: [0.37, 0.69]
    Home · playground-react: [0.35, 0.21]
    Home · playground-react: [0.35, 0.19]
    CheckboxTest: [0.32, 0.73]
    App: [0.31, 0.24]
```

The most similar is Form · @base-ui/react. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Form · @base-ui/react](../mui-base-ui/base-ui-react-form.md) | @base-ui/react | React | 79.6 | Both are forms. Both have a form that can show content and submit a form. | Only this one can appear only sometimes. |
| [Form · naive-ui](../rhodist-pilot-naive-ui/naive-ui-form.md) | naive-ui | Vue | 62.5 | Both are forms. Both have a form that can show content and submit a form. | Only this one can appear only sometimes. Only Form · naive-ui has room for content in a form. |
| [Form · @radix-ui/react-form](../rhodist-pilot-primitives/radix-ui-react-form-form.md) | @radix-ui/react-form | React | 72.1 | Both are forms. Both have a form that can show content and submit a form. | Only this one can appear only sometimes. Only Form · @radix-ui/react-form has a form that can reset a form. |
| [CheckboxExternalFormTest](../rhodist-pilot-bits-ui/tests-checkboxexternalformtest.md) | tests | Svelte | 77.5 | Both have a form that can submit a form. | This one is a form and CheckboxExternalFormTest is a main. Only this one can appear only sometimes, and has a form that can show content. Only CheckboxExternalFormTest has a form in a main. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md) | playground-react | React | 48.9 | Both are forms. Both can appear only sometimes and show content, and have a form that can submit a form. | Only this one has a form that can show content. Only Home · playground-react can be read-only and appear elsewhere on the page, and has an icon that can be pressed. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md) | playground-react | React | 47.3 | Both are forms. Both can appear only sometimes and show content, and have a form that can submit a form. | Only this one has a form that can show content. Only Home · playground-react can be read-only and appear elsewhere on the page, and has an icon that can be pressed. |
| [CheckboxTest](../rhodist-pilot-bits-ui/tests-checkboxtest.md) | tests | Svelte | 80.1 | Both can show content, and have a form that can submit a form. | This one is a form and CheckboxTest is a main. Only this one can appear only sometimes, and has a form that can show content. Only CheckboxTest has text that can show content, and has a form in a main and a button in a form. |
| [App](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-combinations-form-app.md) | playground-react | React | 50.4 | Both are forms. Both can appear only sometimes and show content, and have a form that can submit a form. | Only this one has a form that can show content. Only App can be read-only, and has a link that can open somewhere else and go somewhere. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
