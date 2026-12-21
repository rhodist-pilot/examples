---
name: DropdownMenuTrigger
repository: rhodist-pilot/primitives
source: packages/react/dropdown-menu/src/dropdown-menu.tsx
framework: React
written or installed: written
owner: none
score: 78.9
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
  - DialogTrigger
component version: 2.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# DropdownMenuTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DropdownMenuTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["DropdownMenuTrigger"]{1.0000, 1.0000, 0.9000, 0.0714, 0.7000, 0.7143, 0.9467, 1.0000, 0.5000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeDropdownMenu, disabled. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **File size.** The component is 402 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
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
    DialogTrigger · bits-ui: [0.82, 0.30]
    PopoverTrigger: [0.72, 0.43]
    AlertDialogTrigger: [0.71, 0.41]
    DialogTrigger · radix-ui/react-dialog: [0.71, 0.43]
    CollapsibleTrigger · bits-ui: [0.70, 0.30]
    MenuTrigger: [0.67, 0.37]
    AccordionTrigger: [0.66, 0.44]
    CollapsibleTrigger · radix-ui/react-collapsible: [0.66, 0.46]
```

The most similar is DialogTrigger · bits-ui. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DialogTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-dialogtrigger.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can open a popup, control another part, open and close and respond to keys. | Only DialogTrigger · bits-ui has room for content in a button and room for content. |
| [PopoverTrigger](radix-ui-react-popover-popovertrigger.md) | @radix-ui/react-popover | React | 74.9 | Both are buttons. Both have a button that can open a popup, control another part, open and close and show content. | Only this one has a button that can respond to keys and be disabled. |
| [AlertDialogTrigger](radix-ui-react-alert-dialog-alertdialogtrigger.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can open a popup, control another part, open and close and show content. | Only this one can appear only sometimes, and has a button that can respond to keys and be disabled. |
| [DialogTrigger · @radix-ui/react-dialog](radix-ui-react-dialog-dialogtrigger.md) | @radix-ui/react-dialog | React | 74.5 | Both are buttons. Both have a button that can open a popup, control another part, open and close and show content. | Only this one can appear only sometimes, and has a button that can respond to keys and be disabled. |
| [CollapsibleTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-collapsibletrigger.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can control another part, open and close, respond to keys and be disabled. | Only this one has a button that can open a popup. Only CollapsibleTrigger · bits-ui has room for content in a button and room for content. |
| [MenuTrigger](../rhodist-pilot-bits-ui/bits-ui-menutrigger.md) | bits-ui | Svelte | 71.3 | Both have a button that can open a popup, control another part, open and close and respond to keys. | Only MenuTrigger has room for content in a button and room for content. Not found in MenuTrigger: what it is for. |
| [AccordionTrigger](radix-ui-react-accordion-accordiontrigger.md) | @radix-ui/react-accordion | React | 75.1 | Both are buttons. Both have a button that can control another part, open and close, be disabled and show content. | Only this one can appear only sometimes, and has a button that can open a popup and respond to keys. |
| [CollapsibleTrigger · @radix-ui/react-collapsible](radix-ui-react-collapsible-collapsibletrigger.md) | @radix-ui/react-collapsible | React | 76.3 | Both are buttons. Both have a button that can control another part, open and close, be disabled and show content. | Only this one can appear only sometimes, and has a button that can open a popup and respond to keys. |
