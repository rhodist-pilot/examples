---
name: Collapsible.Trigger
repository: rhodist-pilot/spark-web
source: packages/components/src/collapsible/Trigger.tsx
framework: React
written or installed: written
owner: none
score: 80.09
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - usage examples
  - visual regression baseline
very similar components:
  - AccordionTrigger · @base-ui/react
  - AccordionTrigger · @radix-ui/react-accordion
  - CollapsibleTrigger · @base-ui/react
  - CollapsibleTrigger · @radix-ui/react-collapsible
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Collapsible.Trigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Collapsible.Trigger
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Collapsible.Trigger"]{1.0000, 0.8333, 0.5625, 0.7400, 0.1667, 0.9167, 0.8819, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Collapsible.Trigger · @base-ui/react"] --> c["Collapsible.Trigger · @spark-ui/components"]
  c --> u0["A11yCollapsible"]
```

**Components built on Collapsible.Trigger**

- [A11yCollapsible](spark-a11ycollapsible.md)

## Similarity

```mermaid
quadrantChart
    title Collapsible.Trigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Collapsible.Trigger: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionTrigger · base-ui/react: [0.86, 0.53]
    CollapsibleTrigger · base-ui/react: [0.86, 0.59]
    AccordionTrigger · radix-ui/react-accordion: [0.76, 0.42]
    CollapsibleTrigger · radix-ui/react-collapsible: [0.76, 0.44]
    Accordion.ItemTrigger: [0.73, 0.49]
    AlertDialogTrigger: [0.71, 0.39]
    DialogTrigger: [0.71, 0.41]
    PopoverTrigger: [0.69, 0.41]
```

The most similar is AccordionTrigger · @base-ui/react. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionTrigger · @base-ui/react](../mui-base-ui/base-ui-react-accordiontrigger.md) | @base-ui/react | React | 81.9 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | — |
| [CollapsibleTrigger · @base-ui/react](../mui-base-ui/base-ui-react-collapsibletrigger.md) | @base-ui/react | React | 85.7 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | — |
| [AccordionTrigger · @radix-ui/react-accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordiontrigger.md) | @radix-ui/react-accordion | React | 75.1 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only AccordionTrigger · @radix-ui/react-accordion has a button that can be disabled. |
| [CollapsibleTrigger · @radix-ui/react-collapsible](../rhodist-pilot-primitives/radix-ui-react-collapsible-collapsibletrigger.md) | @radix-ui/react-collapsible | React | 76.3 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only CollapsibleTrigger · @radix-ui/react-collapsible has a button that can be disabled. |
| [Accordion.ItemTrigger](spark-ui-components-accordion-itemtrigger.md) | @spark-ui/components | React | 79.3 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only Accordion.ItemTrigger can appear only sometimes, and has text that can show content. |
| [AlertDialogTrigger](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogtrigger.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only AlertDialogTrigger has a button that can open a popup. |
| [DialogTrigger](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogtrigger.md) | @radix-ui/react-dialog | React | 74.5 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only DialogTrigger has a button that can open a popup. |
| [PopoverTrigger](../rhodist-pilot-primitives/radix-ui-react-popover-popovertrigger.md) | @radix-ui/react-popover | React | 74.9 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only PopoverTrigger can appear only sometimes, and has a button that can open a popup. |
