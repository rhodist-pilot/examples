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
rhodist version: source-104857db1256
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: req, res, err. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: req, res, err. Add a type to each one. _Effort: medium._

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: res. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
    AccordionHeader · base-ui/react: [0.34, 0.83]
    AccordionHeader · radix-ui/react-accordion: [0.34, 0.68]
    AlertDialog.Title: [0.34, 0.71]
    AlertDialogTitle: [0.34, 0.68]
    Dialog.Title: [0.34, 0.71]
    DialogTitle: [0.34, 0.80]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Home](../rhodist-pilot-headlessui/playground-vue-home.md) | playground-vue | Vue | 57.0 | Both can appear only sometimes, and have a heading that can show content. | Only this one can work in a form. Not found in this one: what it is for. |
| [Meta](../rhodist-pilot-ant-design/antd-meta.md) | antd | React | 73.1 | Both can appear only sometimes, and have a heading that can show content. | Only this one can work in a form. Not found in either: what it is for. |
| [AccordionHeader · @base-ui/react](../mui-base-ui/base-ui-react-accordionheader.md) | @base-ui/react | React | 82.3 | Both have a heading that can show content. | Only this one can work in a form and appear only sometimes. Not found in this one: what it is for. |
| [AccordionHeader · @radix-ui/react-accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordionheader.md) | @radix-ui/react-accordion | React | 72.9 | Both have a heading that can show content. | Only this one can work in a form and appear only sometimes. Not found in this one: what it is for. |
| [AlertDialog.Title](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-title.md) | @spark-ui/components | React | 74.6 | Both have a heading that can show content. | Only this one can work in a form and appear only sometimes. Not found in this one: what it is for. |
| [AlertDialogTitle](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogtitle.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both have a heading that can show content. | Only this one can work in a form and appear only sometimes. Not found in this one: what it is for. |
| [Dialog.Title](../rhodist-pilot-spark-web/spark-ui-components-dialog-title.md) | @spark-ui/components | React | 74.6 | Both have a heading that can show content. | Only this one can work in a form and appear only sometimes. Not found in this one: what it is for. |
| [DialogTitle](../mui-base-ui/base-ui-react-dialogtitle.md) | @base-ui/react | React | 80.3 | Both have a heading that can show content. | Only this one can work in a form and appear only sometimes. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
