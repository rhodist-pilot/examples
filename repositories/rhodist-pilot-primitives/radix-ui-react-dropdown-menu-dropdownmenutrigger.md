---
name: DropdownMenuTrigger
repository: rhodist-pilot/primitives
source: packages/react/dropdown-menu/src/dropdown-menu.tsx
framework: React
written or installed: written
owner: none
score: 79.73
findings:
  - component description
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
  - DialogTrigger
component version: 2.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# DropdownMenuTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DropdownMenuTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["DropdownMenuTrigger"]{1.0000, 1.0000, 0.9000, 0.0714, 0.7000, 0.7143, 0.9467, 1.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeDropdownMenu, disabled. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **File size.** The component is 402 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `dropdown-menu.tsx:207`: Using a spread operator here creates a new object unnecessarily.
  - `dropdown-menu.tsx:463`: Using a spread operator here creates a new object unnecessarily.

### Impact

```mermaid
flowchart LR
  p0["MenuPrimitive.Anchor"] --> c["DropdownMenuTrigger"]
  p1["Primitive.button"] --> c
```

## Similarity

```mermaid
quadrantChart
    title DropdownMenuTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DropdownMenuTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    DialogTrigger · bits-ui: [0.82, 0.28]
    PopoverTrigger: [0.72, 0.44]
    AlertDialogTrigger: [0.71, 0.39]
    DialogTrigger · radix-ui/react-dialog: [0.71, 0.44]
    CollapsibleTrigger · bits-ui: [0.70, 0.28]
    MenuTrigger: [0.67, 0.36]
    AccordionTrigger: [0.66, 0.42]
    CollapsibleTrigger · radix-ui/react-collapsible: [0.66, 0.46]
```

The most similar is DialogTrigger · bits-ui. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DialogTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-dialogtrigger.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can open a popup, control another part, open and close and respond to keys. | Only DialogTrigger · bits-ui has room for content in a button and room for content. |
| [PopoverTrigger](radix-ui-react-popover-popovertrigger.md) | @radix-ui/react-popover | React | 76.2 | Both are buttons. Both have a button that can open a popup, control another part, open and close and show content. | Only this one has a button that can respond to keys and be disabled. |
| [AlertDialogTrigger](radix-ui-react-alert-dialog-alertdialogtrigger.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can open a popup, control another part, open and close and show content. | Only this one can appear only sometimes, and has a button that can respond to keys and be disabled. |
| [DialogTrigger · @radix-ui/react-dialog](radix-ui-react-dialog-dialogtrigger.md) | @radix-ui/react-dialog | React | 75.9 | Both are buttons. Both have a button that can open a popup, control another part, open and close and show content. | Only this one can appear only sometimes, and has a button that can respond to keys and be disabled. |
| [CollapsibleTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-collapsibletrigger.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can control another part, open and close, respond to keys and be disabled. | Only this one has a button that can open a popup. Only CollapsibleTrigger · bits-ui has room for content in a button and room for content. |
| [MenuTrigger](../rhodist-pilot-bits-ui/bits-ui-menutrigger.md) | bits-ui | Svelte | 71.3 | Both have a button that can open a popup, control another part, open and close and respond to keys. | Only MenuTrigger has room for content in a button and room for content. Not found in MenuTrigger: what it is for. |
| [AccordionTrigger](radix-ui-react-accordion-accordiontrigger.md) | @radix-ui/react-accordion | React | 75.1 | Both are buttons. Both have a button that can control another part, open and close, be disabled and show content. | Only this one can appear only sometimes, and has a button that can open a popup and respond to keys. |
| [CollapsibleTrigger · @radix-ui/react-collapsible](radix-ui-react-collapsible-collapsibletrigger.md) | @radix-ui/react-collapsible | React | 77.6 | Both are buttons. Both have a button that can control another part, open and close, be disabled and show content. | Only this one can appear only sometimes, and has a button that can open a popup and respond to keys. |
