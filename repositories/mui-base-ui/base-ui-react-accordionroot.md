---
name: AccordionRoot
repository: mui/base-ui
source: accordion/root/AccordionRoot.mjs
framework: React
written or installed: installed
author: MUI Team
score: 80.59
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - simple functions
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# AccordionRoot

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AccordionRoot
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Composition & Integration"], a7["Security"]
  curve c["AccordionRoot"]{1.0000, 1.0000, 0.0000, 0.8572, 0.9042, 1.0000, 0.7500, 1.0000}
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

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 19782 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 4 errors. This does not affect the score. _Effort: medium._
  - `AccordionRoot.mjs:24`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `AccordionRoot.mjs:25`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `AccordionRoot.mjs:29`: Variable 'loopFocus' is declared but never used. Unused variables should start with a '\_'.
  - `AccordionRoot.mjs:35`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  p0["AccordionRootContext.Provider"] --> c["AccordionRoot"]
  p1["CompositeList"] --> c
  c --> u0["Accordion"]
```

**Components built on AccordionRoot**

- [Accordion](../rhodist-pilot-spark-web/spark-ui-components-accordion.md)

## Similarity

```mermaid
quadrantChart
    title AccordionRoot
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AccordionRoot: [0.93, 0.50] radius: 8, color: #1a7f37
    A: [0.06, 0.36]
    Accordion: [0.06, 0.53]
    Accordion.Item: [0.06, 0.48]
    AccordionDemoCustomItem: [0.06, 0.10]
    AccordionItem · base-ui/react: [0.06, 0.50]
    AccordionItem · radix-ui/react-accordion: [0.06, 0.45]
    Affix: [0.06, 0.25]
    Ai: [0.06, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | Both can show content. | Not found in this one: what it is for and what it is made of. Not found in A: what it is for. |
| [Accordion](../rhodist-pilot-spark-web/spark-ui-components-accordion.md) | @spark-ui/components | React | 82.5 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [Accordion.Item](../rhodist-pilot-spark-web/spark-ui-components-accordion-item.md) | @spark-ui/components | React | 79.3 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [AccordionDemoCustomItem](../rhodist-pilot-bits-ui/docs-accordiondemocustomitem.md) | docs | Svelte | 56.6 | Both can show content. | Not found in this one: what it is for and what it is made of. Not found in AccordionDemoCustomItem: what it is for. |
| [AccordionItem · @base-ui/react](base-ui-react-accordionitem.md) | @base-ui/react | React | 80.4 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [AccordionItem · @radix-ui/react-accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordionitem.md) | @radix-ui/react-accordion | React | 77.5 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [Affix](../rhodist-pilot-naive-ui/naive-ui-affix.md) | naive-ui | Vue | 65.7 | Both can show content. | Not found in this one: what it is for and what it is made of. Not found in Affix: what it is for. |
| [Ai](../rhodist-pilot-spark-android/spark-ai.md) | spark | Jetpack Compose | 87.0 | Both can show content. | Not found in this one: what it is for and what it is made of. Not found in Ai: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
