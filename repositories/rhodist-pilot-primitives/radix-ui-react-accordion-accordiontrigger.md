---
name: AccordionTrigger
repository: rhodist-pilot/primitives
source: packages/react/accordion/src/accordion.tsx
framework: React
written or installed: written
owner: none
score: 75.08
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - AccordionTrigger · @base-ui/react
  - Collapsible.Trigger
  - CollapsibleTrigger · @base-ui/react
  - CollapsibleTrigger · @radix-ui/react-collapsible
component version: 1.3.1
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
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["AccordionTrigger"]{1.0000, 1.0000, 0.8000, 0.0714, 0.8200, 0.5715, 0.8633, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeAccordion. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 9 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 18 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 432 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CollapsiblePrimitive.Trigger"] --> c["AccordionTrigger"]
```

## Similarity

```mermaid
quadrantChart
    title AccordionTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AccordionTrigger · radix-ui/react-accordion: [0.93, 0.50] radius: 8, color: #1a7f37
    CollapsibleTrigger · radix-ui/react-collapsible: [0.87, 0.54]
    AccordionTrigger · base-ui/react: [0.76, 0.64]
    Collapsible.Trigger: [0.76, 0.58]
    CollapsibleTrigger · base-ui/react: [0.76, 0.70]
    CollapsibleTrigger · bits-ui: [0.70, 0.36]
    DropdownMenuTrigger: [0.66, 0.58]
    Accordion.ItemTrigger: [0.65, 0.57]
    AlertDialogTrigger: [0.65, 0.47]
```

The most similar is CollapsibleTrigger · @radix-ui/react-collapsible. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CollapsibleTrigger · @radix-ui/react-collapsible](radix-ui-react-collapsible-collapsibletrigger.md) | @radix-ui/react-collapsible | React | 77.6 | Both are buttons. Both have a button that can control another part, open and close, be disabled and show content. | — |
| [AccordionTrigger · @base-ui/react](../mui-base-ui/base-ui-react-accordiontrigger.md) | @base-ui/react | React | 83.5 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one has a button that can be disabled. |
| [Collapsible.Trigger](../rhodist-pilot-spark-web/spark-ui-components-collapsible-trigger.md) | @spark-ui/components | React | 80.1 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one has a button that can be disabled. |
| [CollapsibleTrigger · @base-ui/react](../mui-base-ui/base-ui-react-collapsibletrigger.md) | @base-ui/react | React | 87.2 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one has a button that can be disabled. |
| [CollapsibleTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-collapsibletrigger.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can control another part, open and close, be disabled and show content. | Only CollapsibleTrigger · bits-ui can appear only sometimes, has a button that can respond to keys, and has room for content in a button. |
| [DropdownMenuTrigger](radix-ui-react-dropdown-menu-dropdownmenutrigger.md) | @radix-ui/react-dropdown-menu | React | 79.7 | Both are buttons. Both have a button that can control another part, open and close, be disabled and show content. | Only DropdownMenuTrigger can appear only sometimes, and has a button that can open a popup and respond to keys. |
| [Accordion.ItemTrigger](../rhodist-pilot-spark-web/spark-ui-components-accordion-itemtrigger.md) | @spark-ui/components | React | 79.3 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one has a button that can be disabled. Only Accordion.ItemTrigger can appear only sometimes, and has text that can show content. |
| [AlertDialogTrigger](radix-ui-react-alert-dialog-alertdialogtrigger.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one has a button that can be disabled. Only AlertDialogTrigger has a button that can open a popup. |
