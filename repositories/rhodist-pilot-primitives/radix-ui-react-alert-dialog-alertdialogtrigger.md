---
name: AlertDialogTrigger
repository: rhodist-pilot/primitives
source: packages/react/alert-dialog/src/alert-dialog.tsx
framework: React
written or installed: written
owner: none
score: 73.31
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
  - DialogTrigger
  - PopoverTrigger
component version: 1.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# AlertDialogTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AlertDialogTrigger
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["AlertDialogTrigger"]{1.0000, 0.8000, 0.0714, 0.7000, 0.8572, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeAlertDialog. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 48.0 KB of code from outside its repository, mostly from tslib, react-remove-scroll, react-remove-scroll-bar. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DialogPrimitive.Trigger"] --> c["AlertDialogTrigger"]
```

## Similarity

```mermaid
quadrantChart
    title AlertDialogTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AlertDialogTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    DialogTrigger · radix-ui/react-dialog: [0.87, 0.54]
    PopoverTrigger: [0.86, 0.55]
    DropdownMenuTrigger: [0.71, 0.61]
    AccordionTrigger · base-ui/react: [0.71, 0.67]
    Collapsible.Trigger: [0.71, 0.61]
    CollapsibleTrigger: [0.71, 0.73]
    DialogTrigger · bits-ui: [0.65, 0.39]
    AccordionTrigger · radix-ui/react-accordion: [0.65, 0.53]
```

The most similar is DialogTrigger · @radix-ui/react-dialog. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DialogTrigger · @radix-ui/react-dialog](radix-ui-react-dialog-dialogtrigger.md) | @radix-ui/react-dialog | React | 75.9 | Both are buttons. Both have a button that can open a popup, control another part, open and close and show content. | — |
| [PopoverTrigger](radix-ui-react-popover-popovertrigger.md) | @radix-ui/react-popover | React | 76.2 | Both are buttons. Both have a button that can open a popup, control another part, open and close and show content. | Only PopoverTrigger can appear only sometimes. |
| [DropdownMenuTrigger](radix-ui-react-dropdown-menu-dropdownmenutrigger.md) | @radix-ui/react-dropdown-menu | React | 79.7 | Both are buttons. Both have a button that can open a popup, control another part, open and close and show content. | Only DropdownMenuTrigger can appear only sometimes, and has a button that can respond to keys and be disabled. |
| [AccordionTrigger · @base-ui/react](../mui-base-ui/base-ui-react-accordiontrigger.md) | @base-ui/react | React | 83.5 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one has a button that can open a popup. |
| [Collapsible.Trigger](../rhodist-pilot-spark-web/spark-ui-components-collapsible-trigger.md) | @spark-ui/components | React | 80.1 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one has a button that can open a popup. |
| [CollapsibleTrigger](../mui-base-ui/base-ui-react-collapsibletrigger.md) | @base-ui/react | React | 87.2 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one has a button that can open a popup. |
| [DialogTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-dialogtrigger.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can open a popup, control another part, open and close and show content. | Only DialogTrigger · bits-ui can appear only sometimes, and has a button that can respond to keys and be disabled. |
| [AccordionTrigger · @radix-ui/react-accordion](radix-ui-react-accordion-accordiontrigger.md) | @radix-ui/react-accordion | React | 75.1 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one has a button that can open a popup. Only AccordionTrigger · @radix-ui/react-accordion has a button that can be disabled. |
