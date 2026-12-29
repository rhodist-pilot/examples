---
name: PopoverClose
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/popover/components/popover-close.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 65.6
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
rhodist version: source-104857db1256
---

# PopoverClose

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PopoverClose
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["PopoverClose"]{1.0000, 1.0000, 0.3750, 0.0714, 0.0000, 0.7857, 0.9167, 1.0000, 0.2500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: child, children, id, ref. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: child, children, id, ref. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 79.1 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title PopoverClose
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PopoverClose: [0.93, 0.50] radius: 8, color: #1a7f37
    PaginationPage: [0.72, 0.54]
    PaginationNextButton: [0.72, 0.53]
    PaginationPrevButton: [0.72, 0.53]
    DialogClose: [0.63, 0.52]
    ToolbarButton: [0.63, 0.60]
    ComboboxChipRemove: [0.62, 0.86]
    AlertDialogAction: [0.60, 0.50]
    AlertDialogCancel: [0.60, 0.52]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PaginationPage](bits-ui-paginationpage.md) | bits-ui | Svelte | 68.0 | Both are buttons. Both can appear only sometimes, and have a button that can respond to keys, show content and be pressed. | Only PaginationPage has a button that can carry a label. |
| [PaginationNextButton](bits-ui-paginationnextbutton.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both can appear only sometimes, and have a button that can respond to keys, show content and be pressed. | Only PaginationNextButton has a button that can be disabled. |
| [PaginationPrevButton](bits-ui-paginationprevbutton.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both can appear only sometimes, and have a button that can respond to keys, show content and be pressed. | Only PaginationPrevButton has a button that can be disabled. |
| [DialogClose](bits-ui-dialogclose.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both can appear only sometimes, and have a button that can respond to keys, show content and be pressed. | Only DialogClose has a button that can take focus and be disabled. |
| [ToolbarButton](bits-ui-toolbarbutton.md) | bits-ui | Svelte | 71.3 | Both are buttons. Both can appear only sometimes, and have a button that can respond to keys, show content and be pressed. | Only ToolbarButton has a button that can take focus and be disabled. |
| [ComboboxChipRemove](../mui-base-ui/base-ui-react-comboboxchipremove.md) | @base-ui/react | React | 87.2 | Both are buttons. Both have a button that can respond to keys, show content and be pressed. | Only this one can appear only sometimes, and has room for content in a button and room for content. Only ComboboxChipRemove has a button that can take focus. |
| [AlertDialogAction](bits-ui-alertdialogaction.md) | bits-ui | Svelte | 65.6 | Both are buttons. Both can appear only sometimes, have a button that can show content and be pressed, and have room for content in a button. | Only this one has a button that can respond to keys. |
| [AlertDialogCancel](bits-ui-alertdialogcancel.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both can appear only sometimes, have a button that can show content and be pressed, and have room for content in a button. | Only this one has a button that can respond to keys. |
