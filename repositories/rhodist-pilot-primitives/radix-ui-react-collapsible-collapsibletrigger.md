---
name: CollapsibleTrigger
repository: rhodist-pilot/primitives
source: packages/react/collapsible/src/collapsible.tsx
framework: React
written or installed: written
owner: none
score: 76.25
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - AccordionTrigger · @base-ui/react
  - AccordionTrigger · @radix-ui/react-accordion
  - Collapsible.Trigger
  - CollapsibleTrigger · @base-ui/react
component version: 1.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# CollapsibleTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CollapsibleTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["CollapsibleTrigger"]{1.0000, 1.0000, 0.8000, 0.0714, 0.7692, 0.6429, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeCollapsible. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 8 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.button"] --> c["CollapsibleTrigger"]
  c --> u0["AccordionTrigger"]
```

**Components built on CollapsibleTrigger**

- [AccordionTrigger](radix-ui-react-accordion-accordiontrigger.md)

## Similarity

```mermaid
quadrantChart
    title CollapsibleTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CollapsibleTrigger · radix-ui/react-collapsible: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionTrigger · radix-ui/react-accordion: [0.87, 0.48]
    AccordionTrigger · base-ui/react: [0.76, 0.59]
    Collapsible.Trigger: [0.76, 0.56]
    CollapsibleTrigger · base-ui/react: [0.76, 0.66]
    CollapsibleTrigger · bits-ui: [0.70, 0.34]
    DropdownMenuTrigger: [0.66, 0.54]
    Accordion.ItemTrigger: [0.65, 0.55]
    AlertDialogTrigger: [0.65, 0.45]
```

The most similar is AccordionTrigger · @radix-ui/react-accordion. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionTrigger · @radix-ui/react-accordion](radix-ui-react-accordion-accordiontrigger.md) | @radix-ui/react-accordion | React | 75.1 | Both are buttons. Both have a button that can control another part, open and close, be disabled and show content. | — |
| [AccordionTrigger · @base-ui/react](../mui-base-ui/base-ui-react-accordiontrigger.md) | @base-ui/react | React | 81.9 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one has a button that can be disabled. |
| [Collapsible.Trigger](../rhodist-pilot-spark-web/spark-ui-components-collapsible-trigger.md) | @spark-ui/components | React | 80.1 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one has a button that can be disabled. |
| [CollapsibleTrigger · @base-ui/react](../mui-base-ui/base-ui-react-collapsibletrigger.md) | @base-ui/react | React | 85.7 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one has a button that can be disabled. |
| [CollapsibleTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-collapsibletrigger.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can control another part, open and close, be disabled and show content. | Only CollapsibleTrigger · bits-ui can appear only sometimes, has a button that can respond to keys, and has room for content in a button. |
| [DropdownMenuTrigger](radix-ui-react-dropdown-menu-dropdownmenutrigger.md) | @radix-ui/react-dropdown-menu | React | 78.9 | Both are buttons. Both have a button that can control another part, open and close, be disabled and show content. | Only DropdownMenuTrigger can appear only sometimes, and has a button that can open a popup and respond to keys. |
| [Accordion.ItemTrigger](../rhodist-pilot-spark-web/spark-ui-components-accordion-itemtrigger.md) | @spark-ui/components | React | 79.3 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one has a button that can be disabled. Only Accordion.ItemTrigger can appear only sometimes, and has text that can show content. |
| [AlertDialogTrigger](radix-ui-react-alert-dialog-alertdialogtrigger.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one has a button that can be disabled. Only AlertDialogTrigger has a button that can open a popup. |
