---
name: ToastView
repository: rhodist-pilot/spark-ios
source: Demo/Sources/Core/Scene/Components/Common/Toast/ToastView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 69.49
findings:
  - border tokens
  - color tokens
  - component description
  - composed content
  - edge case coverage
  - few hardcoded values
  - input documentation
  - spacing tokens
  - style overrides
  - text overflow handling
  - theme compatibility
  - translatable text
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ToastView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToastView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["ToastView"]{0.2838, 1.0000, 0.2857, 0.9200, 1.0000, 1.0000, 1.0000, 0.3333, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Design Token Compliance

- **Border tokens.** Some borders are hardcoded, so they won't change with the design system. Use design tokens for borders. _Effort: small._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Hardcoded values.** The styles contain 7 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: text. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title ToastView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ToastView: [0.93, 0.50] radius: 8, color: #1a7f37
    A11YLabel: [0.27, 0.57]
    AlertDialog.Description: [0.27, 0.56]
    AlertDialogDescription: [0.27, 0.56]
    AvatarFallback · base-ui/react: [0.27, 0.85]
    AvatarFallback · radix-ui/react-avatar: [0.27, 0.55]
    BadgeView: [0.27, 0.77]
    BitsConfigDirectionTest: [0.27, 0.51]
    CardTexts: [0.27, 0.40]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11YLabel](spark-a11ylabel.md) | Spark | UIKit | 73.7 | Both are text. Both have text. | — |
| [AlertDialog.Description](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-description.md) | @spark-ui/components | React | 73.3 | Both are text. Both have text. | Only AlertDialog.Description has text that can show content. |
| [AlertDialogDescription](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogdescription.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are text. Both have text. | Only AlertDialogDescription has text that can show content. |
| [AvatarFallback · @base-ui/react](../mui-base-ui/base-ui-react-avatarfallback.md) | @base-ui/react | React | 90.3 | Both are text. Both have text. | Only AvatarFallback · @base-ui/react has text that can show content. |
| [AvatarFallback · @radix-ui/react-avatar](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarfallback.md) | @radix-ui/react-avatar | React | 72.5 | Both are text. Both have text. | Only AvatarFallback · @radix-ui/react-avatar can appear only sometimes, and has text that can show content. |
| [BadgeView](sparkcomponentbadge-badgeview.md) | SparkComponentBadge | SwiftUI | 85.4 | Both are text. Both have text. | Only BadgeView can appear only sometimes. |
| [BitsConfigDirectionTest](../rhodist-pilot-bits-ui/tests-bitsconfigdirectiontest.md) | tests | Svelte | 70.3 | Both are text. Both have text. | Only BitsConfigDirectionTest can appear only sometimes, and has text that can show content. |
| [CardTexts](../rhodist-pilot-spark-android/spark-catalog-catalog-examples-samples-toggles-checkboxexamples-cec96b75-cardtexts.md) | spark-catalog | Jetpack Compose | 63.3 | Both are text. Both have text. | Only CardTexts has text that can show content. |
