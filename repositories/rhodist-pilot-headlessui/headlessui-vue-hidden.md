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
rhodist version: source-104857db1256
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, features. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: features. Add a type to each one. _Effort: medium._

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
