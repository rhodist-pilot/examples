---
name: AccordionTrigger
repository: mui/base-ui
source: accordion/trigger/AccordionTrigger.mjs
framework: React
written or installed: installed
author: MUI Team
score: 83.45
findings:
  - component description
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
rhodist version: source-253f0ffe9790
---

# AccordionTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AccordionTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["AccordionTrigger"]{1.0000, 1.0000, 0.8333, 0.3810, 0.8572, 0.9167, 1.0000, 0.1667, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: disabled, id. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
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
    Collapsible.Trigger: [0.86, 0.44]
    CollapsibleTrigger · base-ui/react: [0.86, 0.56]
    AccordionTrigger · radix-ui/react-accordion: [0.76, 0.36]
    CollapsibleTrigger · radix-ui/react-collapsible: [0.76, 0.40]
    Accordion.ItemTrigger: [0.73, 0.43]
    AlertDialogTrigger: [0.71, 0.33]
    DialogTrigger: [0.71, 0.37]
    PopoverTrigger: [0.69, 0.38]
```

The most similar is Collapsible.Trigger. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Collapsible.Trigger](../rhodist-pilot-spark-web/spark-ui-components-collapsible-trigger.md) | @spark-ui/components | React | 80.1 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | — |
| [CollapsibleTrigger · @base-ui/react](base-ui-react-collapsibletrigger.md) | @base-ui/react | React | 87.2 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | — |
| [AccordionTrigger · @radix-ui/react-accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordiontrigger.md) | @radix-ui/react-accordion | React | 75.1 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only AccordionTrigger · @radix-ui/react-accordion has a button that can be disabled. |
| [CollapsibleTrigger · @radix-ui/react-collapsible](../rhodist-pilot-primitives/radix-ui-react-collapsible-collapsibletrigger.md) | @radix-ui/react-collapsible | React | 77.6 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only CollapsibleTrigger · @radix-ui/react-collapsible has a button that can be disabled. |
| [Accordion.ItemTrigger](../rhodist-pilot-spark-web/spark-ui-components-accordion-itemtrigger.md) | @spark-ui/components | React | 79.3 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only Accordion.ItemTrigger can appear only sometimes, and has text that can show content. |
| [AlertDialogTrigger](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogtrigger.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only AlertDialogTrigger has a button that can open a popup. |
| [DialogTrigger](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogtrigger.md) | @radix-ui/react-dialog | React | 75.9 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only DialogTrigger has a button that can open a popup. |
| [PopoverTrigger](../rhodist-pilot-primitives/radix-ui-react-popover-popovertrigger.md) | @radix-ui/react-popover | React | 76.2 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only PopoverTrigger can appear only sometimes, and has a button that can open a popup. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
