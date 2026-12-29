---
name: MenuMask
repository: rhodist-pilot/naive-ui
source: src/_internal/menu-mask/src/MenuMask.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 67.1
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - ssr compatibility
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# MenuMask

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuMask
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["MenuMask"]{1.0000, 1.0000, 0.0714, 0.0000, 0.5000, 1.0000, 1.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: clsPrefix. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 20.2 KB of code from outside its repository, mostly from css-render, @css-render/plugin-bem, @emotion/hash. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["MenuMask"] --> u0["CascaderMenu"]
```

**Components built on MenuMask**

- [CascaderMenu](naive-ui-cascadermenu.md)

## Similarity

```mermaid
quadrantChart
    title MenuMask
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuMask: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yRadioGroup: [0.32, 0.29]
    Accordion: [0.32, 0.42]
    AccordionContent: [0.32, 0.51]
    AccordionDemoTransitions: [0.32, 0.28]
    AccordionItem: [0.32, 0.53]
    AccordionMountAnimationTest: [0.32, 0.58]
    AccordionMultiTest: [0.32, 0.60]
    AccordionSingleForceMountTest: [0.32, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yRadioGroup](../rhodist-pilot-spark-web/spark-a11yradiogroup.md) | spark | React | 54.6 | Both can appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. |
| [Accordion](../rhodist-pilot-bits-ui/bits-ui-accordion.md) | bits-ui | Svelte | 62.2 | Both can appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in Accordion: what it is for. |
| [AccordionContent](../rhodist-pilot-bits-ui/bits-ui-accordioncontent.md) | bits-ui | Svelte | 67.8 | Both can appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in AccordionContent: what it is for. |
| [AccordionDemoTransitions](../rhodist-pilot-bits-ui/docs-accordiondemotransitions.md) | docs | Svelte | 54.1 | Both can appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in AccordionDemoTransitions: what it is for. |
| [AccordionItem](../rhodist-pilot-bits-ui/bits-ui-accordionitem.md) | bits-ui | Svelte | 68.7 | Both can appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in AccordionItem: what it is for. |
| [AccordionMountAnimationTest](../rhodist-pilot-bits-ui/tests-accordionmountanimationtest.md) | tests | Svelte | 72.0 | Both can appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [AccordionMultiTest](../rhodist-pilot-bits-ui/tests-accordionmultitest.md) | tests | Svelte | 73.4 | Both can appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [AccordionSingleForceMountTest](../rhodist-pilot-bits-ui/tests-accordionsingleforcemounttest.md) | tests | Svelte | 72.0 | Both can appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
