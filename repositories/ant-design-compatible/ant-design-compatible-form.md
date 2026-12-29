---
name: Form
repository: ant-design/compatible
source: es/form/Form.js
framework: React
written or installed: installed
owner: none
score: 64.65
findings:
  - component description
  - composed content
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - required input defaults
  - simple functions
  - ssr compatibility
very similar components: none
component version: 5.1.5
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
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["Form"]{1.0000, 0.8000, 0.0000, 0.5715, 0.8667, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: layout, form, onSubmit, style, className, prefixCls, hideRequiredMark, wrapperCol, labelCol, colon, labelAlign, Item, createFormField, create. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 11 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._
- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: Item, create. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 9 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 420.6 KB of code from outside its repository, mostly from @ant-design/cssinjs, async-validator, rc-form. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 66.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 10.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 14 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 14 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 12 errors. Fix each one. This does not affect the score. _Effort: medium._

  <details>
  <summary>All 12</summary>

  - `Form.js:1`: '\_typeof' is a function.
  - `Form.js:2`: Expected expression to be used
  - `Form.js:3`: Expected expression to be used
  - `Form.js:7`: Do not use `new Array(singleArgument)`.
  - `Form.js:8`: Unsafe `finally` block.
  - `Form.js:8`: Unsafe `finally` block.
  - `Form.js:8`: Expected expression to be used
  - `Form.js:10`: '\_extends' is a function.
  - `Form.js:15`: '\_setPrototypeOf' is a function.
  - `Form.js:19`: Catch parameter 'e' is caught but never used.
  - `Form.js:20`: '\_getPrototypeOf' is a function.
  - `Form.js:39`: Variable 'FormLayouts' is declared but never used. Unused variables should start with a '\_'.

  </details>

### Impact

```mermaid
flowchart LR
  p0["Form · not audited"] --> c["Form · @ant-design/compatible"]
```

## Similarity

```mermaid
quadrantChart
    title Form
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Form: [0.93, 0.50] radius: 8, color: #1a7f37
    A: [0.06, 0.63]
    Accordion: [0.06, 0.80]
    Accordion.Item: [0.06, 0.74]
    AccordionDemoCustomItem: [0.06, 0.37]
    AccordionItem · base-ui/react: [0.06, 0.79]
    AccordionItem · radix-ui/react-accordion: [0.06, 0.71]
    AccordionRoot: [0.06, 0.77]
    Affix: [0.06, 0.52]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | Both can show content. | Not found in this one: what it is for and what it is made of. Not found in A: what it is for. |
| [Accordion](../rhodist-pilot-spark-web/spark-ui-components-accordion.md) | @spark-ui/components | React | 82.5 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [Accordion.Item](../rhodist-pilot-spark-web/spark-ui-components-accordion-item.md) | @spark-ui/components | React | 79.3 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [AccordionDemoCustomItem](../rhodist-pilot-bits-ui/docs-accordiondemocustomitem.md) | docs | Svelte | 56.6 | Both can show content. | Not found in this one: what it is for and what it is made of. Not found in AccordionDemoCustomItem: what it is for. |
| [AccordionItem · @base-ui/react](../mui-base-ui/base-ui-react-accordionitem.md) | @base-ui/react | React | 82.3 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [AccordionItem · @radix-ui/react-accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordionitem.md) | @radix-ui/react-accordion | React | 77.5 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) | @base-ui/react | React | 80.6 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [Affix](../rhodist-pilot-naive-ui/naive-ui-affix.md) | naive-ui | Vue | 65.7 | Both can show content. | Not found in this one: what it is for and what it is made of. Not found in Affix: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
