---
name: CollapsibleTrigger
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/collapsible/components/collapsible-trigger.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 66.64
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components:
  - DialogTrigger
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# CollapsibleTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CollapsibleTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["CollapsibleTrigger"]{1.0000, 1.0000, 0.4000, 0.0714, 0.0000, 0.7857, 0.9167, 1.0000, 0.4000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, child, ref, id, disabled. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: children, child, ref, id, disabled. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 79.1 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title CollapsibleTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CollapsibleTrigger · bits-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    DialogTrigger: [0.77, 0.50]
    DropdownMenuTrigger: [0.70, 0.72]
    AccordionTrigger · bits-ui: [0.70, 0.51]
    AccordionTrigger · radix-ui/react-accordion: [0.70, 0.64]
    CollapsibleTrigger · radix-ui/react-collapsible: [0.70, 0.68]
    NavigationMenuTrigger: [0.63, 0.58]
    PaginationNextButton: [0.62, 0.51]
    PaginationPrevButton: [0.62, 0.51]
```

The most similar is DialogTrigger. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DialogTrigger](bits-ui-dialogtrigger.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can control another part, open and close, respond to keys and be disabled. | Only DialogTrigger has a button that can open a popup. |
| [DropdownMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenutrigger.md) | @radix-ui/react-dropdown-menu | React | 79.7 | Both are buttons. Both have a button that can control another part, open and close, respond to keys and be disabled. | Only this one has room for content in a button and room for content. Only DropdownMenuTrigger has a button that can open a popup. |
| [AccordionTrigger · bits-ui](bits-ui-accordiontrigger.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both have a button that can open and close, respond to keys, be disabled and show content. | Only this one has a button that can control another part. Only AccordionTrigger · bits-ui has a button that can take focus. |
| [AccordionTrigger · @radix-ui/react-accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordiontrigger.md) | @radix-ui/react-accordion | React | 75.1 | Both are buttons. Both have a button that can control another part, open and close, be disabled and show content. | Only this one can appear only sometimes, has a button that can respond to keys, and has room for content in a button. |
| [CollapsibleTrigger · @radix-ui/react-collapsible](../rhodist-pilot-primitives/radix-ui-react-collapsible-collapsibletrigger.md) | @radix-ui/react-collapsible | React | 77.6 | Both are buttons. Both have a button that can control another part, open and close, be disabled and show content. | Only this one can appear only sometimes, has a button that can respond to keys, and has room for content in a button. |
| [NavigationMenuTrigger](bits-ui-navigationmenutrigger.md) | bits-ui | Svelte | 71.3 | Both are buttons. Both have a button that can control another part, open and close, respond to keys and be disabled. | Only NavigationMenuTrigger has a button that can react to hover and take focus, and has text that can control another part. |
| [PaginationNextButton](bits-ui-paginationnextbutton.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both have a button that can respond to keys, be disabled, show content and be pressed. | Only this one has a button that can control another part and open and close. |
| [PaginationPrevButton](bits-ui-paginationprevbutton.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both have a button that can respond to keys, be disabled, show content and be pressed. | Only this one has a button that can control another part and open and close. |
