---
name: PopoverTrigger
repository: rhodist-pilot/primitives
source: packages/react/popover/src/popover.tsx
framework: React
written or installed: written
owner: none
score: 74.87
findings:
  - component description
  - composed content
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
rhodist version: source-42e1f44fabbe
---

# PopoverTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PopoverTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["PopoverTrigger"]{1.0000, 1.0000, 0.8000, 0.0714, 0.7692, 0.5000, 0.9292, 1.0000, 0.0000, 0.7500, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopePopover. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 15 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **File size.** The component is 495 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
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
    AlertDialogTrigger: [0.86, 0.47]
    DialogTrigger · radix-ui/react-dialog: [0.86, 0.49]
    DropdownMenuTrigger: [0.72, 0.57]
    AccordionTrigger · base-ui/react: [0.69, 0.62]
    Collapsible.Trigger: [0.69, 0.59]
    CollapsibleTrigger: [0.69, 0.68]
    DialogTrigger · bits-ui: [0.66, 0.36]
    AccordionTrigger · radix-ui/react-accordion: [0.64, 0.50]
```

The most similar is AlertDialogTrigger. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialogTrigger](radix-ui-react-alert-dialog-alertdialogtrigger.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can open a popup, control another part, open and close and show content. | Only this one can appear only sometimes. |
| [DialogTrigger · @radix-ui/react-dialog](radix-ui-react-dialog-dialogtrigger.md) | @radix-ui/react-dialog | React | 74.5 | Both are buttons. Both have a button that can open a popup, control another part, open and close and show content. | Only this one can appear only sometimes. |
| [DropdownMenuTrigger](radix-ui-react-dropdown-menu-dropdownmenutrigger.md) | @radix-ui/react-dropdown-menu | React | 78.9 | Both are buttons. Both have a button that can open a popup, control another part, open and close and show content. | Only DropdownMenuTrigger has a button that can respond to keys and be disabled. |
| [AccordionTrigger · @base-ui/react](../mui-base-ui/base-ui-react-accordiontrigger.md) | @base-ui/react | React | 81.9 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one can appear only sometimes, and has a button that can open a popup. |
| [Collapsible.Trigger](../rhodist-pilot-spark-web/spark-ui-components-collapsible-trigger.md) | @spark-ui/components | React | 80.1 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one can appear only sometimes, and has a button that can open a popup. |
| [CollapsibleTrigger](../mui-base-ui/base-ui-react-collapsibletrigger.md) | @base-ui/react | React | 85.7 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one can appear only sometimes, and has a button that can open a popup. |
| [DialogTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-dialogtrigger.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can open a popup, control another part, open and close and show content. | Only DialogTrigger · bits-ui has a button that can respond to keys and be disabled, and has room for content in a button. |
| [AccordionTrigger · @radix-ui/react-accordion](radix-ui-react-accordion-accordiontrigger.md) | @radix-ui/react-accordion | React | 75.1 | Both are buttons. Both have a button that can control another part, open and close, show content and be pressed. | Only this one can appear only sometimes, and has a button that can open a popup. Only AccordionTrigger · @radix-ui/react-accordion has a button that can be disabled. |
