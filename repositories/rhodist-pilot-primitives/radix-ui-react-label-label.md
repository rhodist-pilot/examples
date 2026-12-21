---
name: Label
repository: rhodist-pilot/primitives
source: packages/react/label/src/label.tsx
framework: React
written or installed: written
owner: none
score: 75.9
findings:
  - accessibility tests
  - component description
  - composed content
  - edge case coverage
  - state coverage
  - style overrides
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - FieldLabel
  - FormLabel
component version: 2.1.17
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Label

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Label
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["Label"]{1.0000, 1.0000, 0.1000, 0.4000, 1.0000, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.label"] --> c["Label"]
  c --> u0["FormLabel"]
```

**Components built on Label**

- [FormLabel](radix-ui-react-form-formlabel.md)

## Similarity

```mermaid
quadrantChart
    title Label
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Label: [0.93, 0.50] radius: 8, color: #1a7f37
    FieldLabel: [0.79, 0.58]
    FormLabel: [0.79, 0.43]
    ResizeButton: [0.63, 0.35]
    ComboboxInternalDismissButton: [0.50, 0.60]
    AlertDialog.Description: [0.44, 0.46]
    AlertDialogDescription: [0.44, 0.46]
    AvatarFallback: [0.44, 0.72]
    CardTexts: [0.44, 0.29]
```

The most similar is FieldLabel. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FieldLabel](../mui-base-ui/base-ui-react-fieldlabel.md) | @base-ui/react | React | 80.7 | Both are text. Both have text that can be pressed and show content. | — |
| [FormLabel](radix-ui-react-form-formlabel.md) | @radix-ui/react-form | React | 72.0 | Both are text. Both have text that can be pressed and show content. | — |
| [ResizeButton](../rhodist-pilot-naive-ui/naive-ui-resizebutton.md) | naive-ui | Vue | 66.9 | Both are text. Both have text that can be pressed. | Only this one has text that can show content. |
| [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) | @base-ui/react | React | 81.8 | Both are text. Both have text that can be pressed and show content. | Only ComboboxInternalDismissButton has text that can take focus and carry a label. |
| [AlertDialog.Description](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-description.md) | @spark-ui/components | React | 73.3 | Both are text. Both have text that can show content. | Only this one has text that can be pressed. |
| [AlertDialogDescription](radix-ui-react-alert-dialog-alertdialogdescription.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are text. Both have text that can show content. | Only this one has text that can be pressed. |
| [AvatarFallback](../mui-base-ui/base-ui-react-avatarfallback.md) | @base-ui/react | React | 89.2 | Both are text. Both have text that can show content. | Only this one has text that can be pressed. |
| [CardTexts](../rhodist-pilot-spark-android/spark-catalog-catalog-examples-samples-toggles-checkboxexamples-cec96b75-cardtexts.md) | spark-catalog | Jetpack Compose | 63.3 | Both are text. Both have text that can show content. | Only this one has text that can be pressed. |
