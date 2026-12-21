---
name: CollapsibleContent
repository: rhodist-pilot/primitives
source: packages/react/collapsible/src/collapsible.tsx
framework: React
written or installed: written
owner: none
score: 77.99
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
very similar components: none
component version: 1.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# CollapsibleContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CollapsibleContent
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["CollapsibleContent"]{1.0000, 0.8000, 0.2143, 0.7000, 0.6429, 1.0000, 1.0000, 1.0000, 0.5000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeCollapsible. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 8 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CollapsibleContentImpl"] --> c["CollapsibleContent"]
  p1["Presence"] --> c
  p2["Primitive.div"] --> c
  c --> u0["AccordionContent"]
```

**Components built on CollapsibleContent**

- [AccordionContent](radix-ui-react-accordion-accordioncontent.md)

## Similarity

```mermaid
quadrantChart
    title CollapsibleContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CollapsibleContent: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Overlay: [0.46, 0.44]
    Avatar.Placeholder: [0.46, 0.55]
    Carousel.Slide: [0.46, 0.55]
    ComboboxArrow: [0.46, 0.59]
    ComboboxBackdrop: [0.46, 0.59]
    ComboboxGroupLabel: [0.46, 0.55]
    Dialog.Overlay: [0.46, 0.44]
    DialogBackdrop: [0.46, 0.63]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialog.Overlay](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-overlay.md) | @spark-ui/components | React | 74.6 | Both can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [Avatar.Placeholder](../rhodist-pilot-spark-web/spark-ui-components-avatar-placeholder.md) | @spark-ui/components | React | 81.1 | Both can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [Carousel.Slide](../rhodist-pilot-spark-web/spark-ui-components-carousel-slide.md) | @spark-ui/components | React | 81.0 | Both can be hidden and show content. | Not found in this one: what it is for and what it is made of. Not found in Carousel.Slide: what it is for. |
| [ComboboxArrow](../mui-base-ui/base-ui-react-comboboxarrow.md) | @base-ui/react | React | 83.7 | Both can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [ComboboxBackdrop](../mui-base-ui/base-ui-react-comboboxbackdrop.md) | @base-ui/react | React | 83.7 | Both can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [ComboboxGroupLabel](../mui-base-ui/base-ui-react-comboboxgrouplabel.md) | @base-ui/react | React | 81.0 | Both can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [Dialog.Overlay](../rhodist-pilot-spark-web/spark-ui-components-dialog-overlay.md) | @spark-ui/components | React | 74.6 | Both can be hidden and show content. | Not found in either: what it is for and what it is made of. |
| [DialogBackdrop](../mui-base-ui/base-ui-react-dialogbackdrop.md) | @base-ui/react | React | 85.9 | Both can be hidden and show content. | Not found in either: what it is for and what it is made of. |
