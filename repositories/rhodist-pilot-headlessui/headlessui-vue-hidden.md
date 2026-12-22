---
name: Hidden
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/internal/hidden.ts
framework: Vue
written or installed: written
owner: none
score: 70.24
findings:
  - component description
  - edge case coverage
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Hidden

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Hidden
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Hidden"]{1.0000, 1.0000, 0.7000, 0.0714, 0.0000, 1.0000, 1.0000, 1.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, features. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: features. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Hidden"] --> u0["FocusSentinel"]
  c --> u1["PopoverButton"]
  c --> u2["PopoverPanel"]
  c --> u3["Switch"]
  c --> u4["TabPanel"]
```

**Components built on Hidden**

- [FocusSentinel](headlessui-vue-focussentinel.md)
- [PopoverButton](headlessui-vue-popoverbutton.md)
- [PopoverPanel](headlessui-vue-popoverpanel.md)
- [Switch](headlessui-vue-switch.md)
- [TabPanel](headlessui-vue-tabpanel.md)

## Similarity

```mermaid
quadrantChart
    title Hidden
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Hidden: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Overlay: [0.46, 0.57]
    Avatar.Placeholder: [0.46, 0.68]
    Carousel.Slide: [0.46, 0.68]
    CollapsibleContent: [0.46, 0.63]
    ComboboxArrow: [0.46, 0.74]
    ComboboxBackdrop: [0.46, 0.74]
    ComboboxGroupLabel: [0.46, 0.69]
    Dialog.Overlay: [0.46, 0.57]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Overlay](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-overlay.md) | @spark-ui/components | React | 74.6 | Both can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [Avatar.Placeholder](../rhodist-pilot-spark-web/spark-ui-components-avatar-placeholder.md) | @spark-ui/components | React | 81.1 | Both can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [Carousel.Slide](../rhodist-pilot-spark-web/spark-ui-components-carousel-slide.md) | @spark-ui/components | React | 81.0 | Both can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in Carousel.Slide: what it is for. |
| [CollapsibleContent](../rhodist-pilot-primitives/radix-ui-react-collapsible-collapsiblecontent.md) | @radix-ui/react-collapsible | React | 78.0 | Both can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [ComboboxArrow](../mui-base-ui/base-ui-react-comboboxarrow.md) | @base-ui/react | React | 84.6 | Both can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [ComboboxBackdrop](../mui-base-ui/base-ui-react-comboboxbackdrop.md) | @base-ui/react | React | 84.6 | Both can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [ComboboxGroupLabel](../mui-base-ui/base-ui-react-comboboxgrouplabel.md) | @base-ui/react | React | 81.9 | Both can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [Dialog.Overlay](../rhodist-pilot-spark-web/spark-ui-components-dialog-overlay.md) | @spark-ui/components | React | 74.6 | Both can be hidden and show content. | Not found in either: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
