---
name: UIControlStateLabel
repository: rhodist-pilot/spark-ios
source: Modules/Common/Sources/Core/Control/UIView/UIControlStateLabel.swift
framework: UIKit
written or installed: written
owner: none
score: 79.64
findings:
  - accessibility tests
  - composed content
  - edge case coverage
  - input defaults
  - input documentation
  - null tolerance
  - style overrides
  - text overflow handling
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# UIControlStateLabel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title UIControlStateLabel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["UIControlStateLabel"]{1.0000, 0.8500, 0.5952, 0.5800, 1.0000, 1.0000, 1.0000, 0.0000, 0.7500, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Input documentation.** Undocumented inputs: isText, textChanged, font, textColor. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title UIControlStateLabel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    UIControlStateLabel: [0.93, 0.50] radius: 8, color: #1a7f37
    A11YLabel: [0.27, 0.40]
    AlertDialog.Description: [0.27, 0.39]
    AlertDialogDescription: [0.27, 0.39]
    AvatarFallback · base-ui/react: [0.27, 0.68]
    AvatarFallback · radix-ui/react-avatar: [0.27, 0.38]
    BadgeView: [0.27, 0.65]
    BitsConfigDirectionTest: [0.27, 0.34]
    CardTexts: [0.27, 0.23]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11YLabel](spark-a11ylabel.md) | Spark | UIKit | 73.7 | Both are text. Both have text. | — |
| [AlertDialog.Description](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-description.md) | @spark-ui/components | React | 73.3 | Both are text. Both have text. | Only AlertDialog.Description has text that can show content. |
| [AlertDialogDescription](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogdescription.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are text. Both have text. | Only AlertDialogDescription has text that can show content. |
| [AvatarFallback · @base-ui/react](../mui-base-ui/base-ui-react-avatarfallback.md) | @base-ui/react | React | 90.3 | Both are text. Both have text. | Only AvatarFallback · @base-ui/react has text that can show content. |
| [AvatarFallback · @radix-ui/react-avatar](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarfallback.md) | @radix-ui/react-avatar | React | 72.5 | Both are text. Both have text. | Only AvatarFallback · @radix-ui/react-avatar can appear only sometimes, and has text that can show content. |
| [BadgeView](sparkcomponentbadge-badgeview.md) | SparkComponentBadge | SwiftUI | 88.5 | Both are text. Both have text. | Only BadgeView can appear only sometimes. |
| [BitsConfigDirectionTest](../rhodist-pilot-bits-ui/tests-bitsconfigdirectiontest.md) | tests | Svelte | 70.3 | Both are text. Both have text. | Only BitsConfigDirectionTest can appear only sometimes, and has text that can show content. |
| [CardTexts](../rhodist-pilot-spark-android/spark-catalog-catalog-examples-samples-toggles-checkboxexamples-cec96b75-cardtexts.md) | spark-catalog | Jetpack Compose | 63.3 | Both are text. Both have text. | Only CardTexts has text that can show content. |
