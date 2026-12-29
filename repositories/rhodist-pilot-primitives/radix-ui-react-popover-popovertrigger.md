---
name: PopoverTrigger
repository: rhodist-pilot/primitives
source: packages/react/popover/src/popover.tsx
framework: React
written or installed: written
owner: none
score: 76.21
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - few todos
  - input defaults
  - input documentation
  - null tolerance
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - AlertDialogTrigger
  - DialogTrigger
component version: 1.3.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# PopoverTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PopoverTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["PopoverTrigger"]{1.0000, 1.0000, 0.8000, 0.0714, 0.7692, 0.5000, 0.9292, 1.0000, 0.0000, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: \_\_scopePopover. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **File size.** The component is 495 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `popover.tsx:510`: Using a spread operator here creates a new object unnecessarily.

### Impact

```mermaid
flowchart LR
  p0["PopperPrimitive.Anchor"] --> c["PopoverTrigger"]
  p1["Primitive.button"] --> c
```

## Similarity

```mermaid
quadrantChart
    title PopoverTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PopoverTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialogTrigger: [0.86, 0.45]
    DialogTrigger · radix-ui/react-dialog: [0.86, 0.49]
    DropdownMenuTrigger: [0.72, 0.56]
    AccordionTrigger · base-ui/react: [0.69, 0.62]
    Collapsible.Trigger: [0.69, 0.56]
    CollapsibleTrigger: [0.69, 0.68]
    DialogTrigger · bits-ui: [0.66, 0.34]
    AccordionTrigger · radix-ui/react-accordion: [0.64, 0.48]
```

The most similar is AlertDialogTrigger. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialogTrigger](radix-ui-react-alert-dialog-alertdialogtrigger.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can open a popup, control another part, open and close and show content. | Only this one can appear only sometimes. |
| [DialogTrigger · @radix-ui/react-dialog](radix-ui-react-dialog-dialogtrigger.md) | @radix-ui/react-dialog | React | 75.9 | Both are buttons. Both have a button that can open a popup, control another part, open and close and show content. | Only this one can appear only sometimes. |
| [DropdownMenuTrigger](radix-ui-react-dropdown-menu-dropdownmenutrigger.md) | @radix-ui/react-dropdown-menu | React | 79.7 | Both are buttons. Both have a button that can open a popup, control another part, open and close and show content. | Only DropdownMenuTrigger has a button that can respond to keys and be disabled. |
| [AccordionTrigger · @base-ui/react](../mui-base-ui/base-ui-react-accordiontrigger.md) | @base-ui/react | React | 83.5 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one can appear only sometimes, and has a button that can open a popup. |
| [Collapsible.Trigger](../rhodist-pilot-spark-web/spark-ui-components-collapsible-trigger.md) | @spark-ui/components | React | 80.1 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one can appear only sometimes, and has a button that can open a popup. |
| [CollapsibleTrigger](../mui-base-ui/base-ui-react-collapsibletrigger.md) | @base-ui/react | React | 87.2 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one can appear only sometimes, and has a button that can open a popup. |
| [DialogTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-dialogtrigger.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can open a popup, control another part, open and close and show content. | Only DialogTrigger · bits-ui has a button that can respond to keys and be disabled, and has room for content in a button. |
| [AccordionTrigger · @radix-ui/react-accordion](radix-ui-react-accordion-accordiontrigger.md) | @radix-ui/react-accordion | React | 75.1 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one can appear only sometimes, and has a button that can open a popup. Only AccordionTrigger · @radix-ui/react-accordion has a button that can be disabled. |
