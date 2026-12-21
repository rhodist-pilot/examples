---
name: AccordionTrigger
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/accordion/components/accordion-trigger.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 67.34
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
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# AccordionTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AccordionTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["AccordionTrigger"]{1.0000, 1.0000, 0.4167, 0.0714, 0.0000, 0.7857, 0.9167, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: disabled, ref, id, tabindex, children, child. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: disabled, ref, id, tabindex, children, child. _Effort: medium._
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
    title AccordionTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AccordionTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    DialogClose: [0.74, 0.49]
    ToolbarButton: [0.74, 0.57]
    CollapsibleTrigger: [0.70, 0.49]
    PaginationNextButton: [0.65, 0.50]
    PaginationPrevButton: [0.65, 0.50]
    DialogTrigger: [0.63, 0.49]
    NavigationMenuTrigger: [0.60, 0.57]
    ToggleGroupItem: [0.59, 0.57]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DialogClose](bits-ui-dialogclose.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can respond to keys, take focus, be disabled and show content. | Only this one has a button that can open and close. |
| [ToolbarButton](bits-ui-toolbarbutton.md) | bits-ui | Svelte | 71.3 | Both are buttons. Both have a button that can respond to keys, take focus, be disabled and show content. | Only this one has a button that can open and close. |
| [CollapsibleTrigger](bits-ui-collapsibletrigger.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can open and close, respond to keys, be disabled and show content. | Only this one has a button that can take focus. Only CollapsibleTrigger has a button that can control another part. |
| [PaginationNextButton](bits-ui-paginationnextbutton.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both have a button that can respond to keys, be disabled, show content and be pressed. | Only this one has a button that can open and close and take focus. |
| [PaginationPrevButton](bits-ui-paginationprevbutton.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both have a button that can respond to keys, be disabled, show content and be pressed. | Only this one has a button that can open and close and take focus. |
| [DialogTrigger](bits-ui-dialogtrigger.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can open and close, respond to keys, be disabled and show content. | Only this one has a button that can take focus. Only DialogTrigger has a button that can open a popup and control another part. |
| [NavigationMenuTrigger](bits-ui-navigationmenutrigger.md) | bits-ui | Svelte | 71.3 | Both are buttons. Both have a button that can open and close, respond to keys, take focus and be disabled. | Only NavigationMenuTrigger has a button that can react to hover and control another part, and has text that can control another part. |
| [ToggleGroupItem](bits-ui-togglegroupitem.md) | bits-ui | Svelte | 71.7 | Both are buttons. Both have a button that can respond to keys, take focus, be disabled and show content. | Only this one has a button that can open and close. Only ToggleGroupItem has a button that can be on or off and stay pressed. |
