---
name: LargeFloatingActionButton
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/buttons/FloatingActionButton.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 83.72
findings:
  - button name
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - image name
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - FloatingActionButton
  - SmallFloatingActionButton
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# LargeFloatingActionButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title LargeFloatingActionButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["LargeFloatingActionButton"]{0.6000, 1.0000, 1.0000, 0.6250, 0.8923, 0.3334, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._
- **Image names.** Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. _Effort: small._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title LargeFloatingActionButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    LargeFloatingActionButton: [0.93, 0.50] radius: 8, color: #1a7f37
    FloatingActionButton: [0.84, 0.50]
    SmallFloatingActionButton: [0.84, 0.50]
    UpNavigationIcon: [0.70, 0.44]
    TextFieldClearButton: [0.67, 0.18]
    SparkUITextLink: [0.67, 0.55]
    QuantityStepper: [0.65, 0.17]
    CloseIconButton: [0.64, 0.36]
    DisplayModeToggle: [0.64, 0.53]
```

The most similar is FloatingActionButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FloatingActionButton](spark-floatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | — |
| [SmallFloatingActionButton](spark-smallfloatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both are buttons. Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | — |
| [UpNavigationIcon](spark-upnavigationicon.md) | spark | Jetpack Compose | 80.0 | Both are buttons. Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only UpNavigationIcon has an image that can carry a label. |
| [TextFieldClearButton](../rhodist-pilot-spark-ios/sparkcomponenttextinput-textfieldclearbutton.md) | SparkComponentTextInput | SwiftUI | 64.3 | Both are buttons. Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only TextFieldClearButton has a button that can carry a label. |
| [SparkUITextLink](../rhodist-pilot-spark-ios/spark-sparkuitextlink.md) | Spark | UIKit | 86.9 | Both are buttons. Both have an image that can show an image or media, and have a button that can be pressed. | Only this one has an image in a button. Only SparkUITextLink can be hidden, and has text in a button. |
| [QuantityStepper](../rhodist-pilot-acme-ios/acmeui-quantitystepper.md) | AcmeUI | SwiftUI | 64.0 | Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only QuantityStepper has text. Not found in QuantityStepper: what it is for. |
| [CloseIconButton](spark-com-adevinta-spark-components-dialog-modalscaffold-f93cdaf2-closeiconbutton.md) | spark | Jetpack Compose | 75.0 | Both are buttons. Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only CloseIconButton can appear elsewhere on the page, and has an image that can carry a label. |
| [DisplayModeToggle](../compose-material3/material3-displaymodetoggle.md) | material3 | Jetpack Compose | 85.8 | Both are buttons. Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only DisplayModeToggle can appear elsewhere on the page, and has an image that can carry a label. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
