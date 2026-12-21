---
name: AccordionTrigger
repository: mui/base-ui
source: accordion/trigger/AccordionTrigger.mjs
framework: React
written or installed: installed
author: MUI Team
score: 81.91
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
very similar components:
  - AccordionTrigger · @radix-ui/react-accordion
  - Collapsible.Trigger
  - CollapsibleTrigger · @base-ui/react
  - CollapsibleTrigger · @radix-ui/react-collapsible
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# AccordionTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AccordionTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["AccordionTrigger"]{1.0000, 1.0000, 0.8333, 0.3810, 0.8572, 0.9167, 1.0000, 0.1667, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: disabled, id. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `AccordionTrigger.mjs:26`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `AccordionTrigger.mjs:28`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `AccordionTrigger.mjs:30`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  c["AccordionTrigger"] --> u0["Accordion.ItemTrigger"]
```

**Components built on AccordionTrigger**

- [Accordion.ItemTrigger](../rhodist-pilot-spark-web/spark-ui-components-accordion-itemtrigger.md)

## Similarity

```mermaid
quadrantChart
    title AccordionTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AccordionTrigger · base-ui/react: [0.93, 0.50] radius: 8, color: #1a7f37
    Collapsible.Trigger: [0.86, 0.47]
    CollapsibleTrigger · base-ui/react: [0.86, 0.56]
    AccordionTrigger · radix-ui/react-accordion: [0.76, 0.39]
    CollapsibleTrigger · radix-ui/react-collapsible: [0.76, 0.41]
    Accordion.ItemTrigger: [0.73, 0.46]
    AlertDialogTrigger: [0.71, 0.36]
    DialogTrigger: [0.71, 0.38]
    PopoverTrigger: [0.69, 0.38]
```

The most similar is Collapsible.Trigger. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Collapsible.Trigger](../rhodist-pilot-spark-web/spark-ui-components-collapsible-trigger.md) | @spark-ui/components | React | 80.1 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | — |
| [CollapsibleTrigger · @base-ui/react](base-ui-react-collapsibletrigger.md) | @base-ui/react | React | 85.7 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | — |
| [AccordionTrigger · @radix-ui/react-accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordiontrigger.md) | @radix-ui/react-accordion | React | 75.1 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only AccordionTrigger · @radix-ui/react-accordion has a button that can be disabled. |
| [CollapsibleTrigger · @radix-ui/react-collapsible](../rhodist-pilot-primitives/radix-ui-react-collapsible-collapsibletrigger.md) | @radix-ui/react-collapsible | React | 76.3 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only CollapsibleTrigger · @radix-ui/react-collapsible has a button that can be disabled. |
| [Accordion.ItemTrigger](../rhodist-pilot-spark-web/spark-ui-components-accordion-itemtrigger.md) | @spark-ui/components | React | 79.3 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only Accordion.ItemTrigger can appear only sometimes, and has text that can show content. |
| [AlertDialogTrigger](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogtrigger.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only AlertDialogTrigger has a button that can open a popup. |
| [DialogTrigger](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogtrigger.md) | @radix-ui/react-dialog | React | 74.5 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only DialogTrigger has a button that can open a popup. |
| [PopoverTrigger](../rhodist-pilot-primitives/radix-ui-react-popover-popovertrigger.md) | @radix-ui/react-popover | React | 74.9 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only PopoverTrigger can appear only sometimes, and has a button that can open a popup. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
