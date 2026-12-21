---
name: Error
repository: vercel/next.js
source: dist/esm/pages/_error.js
framework: React
written or installed: installed
owner: none
score: 62.34
findings:
  - component description
  - composed content
  - element access
  - few runtime dependencies
  - import hygiene
  - input documentation
  - required input defaults
  - style overrides
  - translatable text
  - tree shakability
  - typed inputs
very similar components: none
component version: 16.2.11
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Error

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Error
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Error"]{1.0000, 0.2500, 0.0000, 0.4524, 0.9167, 1.0000, 0.3333, 0.6667, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: req, res, err. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: req, res, err. _Effort: medium._

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required input 'res', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Head"] --> c["Error"]
```

### Other versions in this audit

The organization also uses these versions of this component. Each is scored separately.

| Version | Where | Score |
| :--- | :--- | ---: |
| 16.2.2 | installed from vercel/next.js | 56.5 |

## Similarity

```mermaid
quadrantChart
    title Error
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Error: [0.93, 0.50] radius: 8, color: #1a7f37
    Home: [0.39, 0.41]
    Meta: [0.39, 0.68]
    AccordionHeader · base-ui/react: [0.34, 0.82]
    AccordionHeader · radix-ui/react-accordion: [0.34, 0.66]
    AlertDialog.Title: [0.34, 0.71]
    AlertDialogTitle: [0.34, 0.68]
    Dialog.Title: [0.34, 0.71]
    DialogTitle: [0.34, 0.78]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Home](../rhodist-pilot-headlessui/playground-vue-home.md) | playground-vue | Vue | 57.0 | Both can appear only sometimes, and have a heading that can show content. | Only this one can work in a form. Not found in this one: what it is for. |
| [Meta](../rhodist-pilot-ant-design/antd-meta.md) | antd | React | 73.1 | Both can appear only sometimes, and have a heading that can show content. | Only this one can work in a form. Not found in either: what it is for. |
| [AccordionHeader · @base-ui/react](../mui-base-ui/base-ui-react-accordionheader.md) | @base-ui/react | React | 81.3 | Both have a heading that can show content. | Only this one can work in a form and appear only sometimes. Not found in this one: what it is for. |
| [AccordionHeader · @radix-ui/react-accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordionheader.md) | @radix-ui/react-accordion | React | 72.0 | Both have a heading that can show content. | Only this one can work in a form and appear only sometimes. Not found in this one: what it is for. |
| [AlertDialog.Title](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-title.md) | @spark-ui/components | React | 74.6 | Both have a heading that can show content. | Only this one can work in a form and appear only sometimes. Not found in this one: what it is for. |
| [AlertDialogTitle](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogtitle.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both have a heading that can show content. | Only this one can work in a form and appear only sometimes. Not found in this one: what it is for. |
| [Dialog.Title](../rhodist-pilot-spark-web/spark-ui-components-dialog-title.md) | @spark-ui/components | React | 74.6 | Both have a heading that can show content. | Only this one can work in a form and appear only sometimes. Not found in this one: what it is for. |
| [DialogTitle](../mui-base-ui/base-ui-react-dialogtitle.md) | @base-ui/react | React | 79.2 | Both have a heading that can show content. | Only this one can work in a form and appear only sometimes. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
