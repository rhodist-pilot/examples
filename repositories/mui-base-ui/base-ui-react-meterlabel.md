---
name: MeterLabel
repository: mui/base-ui
source: meter/label/MeterLabel.mjs
framework: React
written or installed: installed
author: MUI Team
score: 82.78
findings:
  - component description
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# MeterLabel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MeterLabel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["MeterLabel"]{1.0000, 1.0000, 0.8000, 0.4286, 0.8572, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: id. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `MeterLabel.mjs:16`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `MeterLabel.mjs:17`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `MeterLabel.mjs:18`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  c["MeterLabel"] --> u0["CircularMeter.Label"]
  c --> u1["Meter.Label"]
```

**Components built on MeterLabel**

- [CircularMeter.Label](../rhodist-pilot-spark-web/spark-ui-components-circularmeter-label.md)
- [Meter.Label](../rhodist-pilot-spark-web/spark-ui-components-meter-label.md)

## Similarity

```mermaid
quadrantChart
    title MeterLabel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MeterLabel: [0.93, 0.50] radius: 8, color: #1a7f37
    A: [0.06, 0.33]
    Accordion: [0.06, 0.49]
    Accordion.Item: [0.06, 0.44]
    AccordionDemoCustomItem: [0.06, 0.06]
    AccordionItem · base-ui/react: [0.06, 0.49]
    AccordionItem · radix-ui/react-accordion: [0.06, 0.41]
    AccordionRoot: [0.06, 0.46]
    Affix: [0.06, 0.22]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | Both can show content. | Not found in this one: what it is for and what it is made of. Not found in A: what it is for. |
| [Accordion](../rhodist-pilot-spark-web/spark-ui-components-accordion.md) | @spark-ui/components | React | 82.5 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [Accordion.Item](../rhodist-pilot-spark-web/spark-ui-components-accordion-item.md) | @spark-ui/components | React | 79.3 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [AccordionDemoCustomItem](../rhodist-pilot-bits-ui/docs-accordiondemocustomitem.md) | docs | Svelte | 56.6 | Both can show content. | Not found in this one: what it is for and what it is made of. Not found in AccordionDemoCustomItem: what it is for. |
| [AccordionItem · @base-ui/react](base-ui-react-accordionitem.md) | @base-ui/react | React | 82.3 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [AccordionItem · @radix-ui/react-accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordionitem.md) | @radix-ui/react-accordion | React | 77.5 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [AccordionRoot](base-ui-react-accordionroot.md) | @base-ui/react | React | 80.6 | Both can show content. | Not found in either: what it is for and what it is made of. |
| [Affix](../rhodist-pilot-naive-ui/naive-ui-affix.md) | naive-ui | Vue | 65.7 | Both can show content. | Not found in this one: what it is for and what it is made of. Not found in Affix: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
