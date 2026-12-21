---
name: SparkSelectTrailingIcon
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/textfields/Dropdown.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 79.81
findings:
  - button name
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - error containment
  - few runtime dependencies
  - input documentation
  - loading state handling
  - small files
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SparkSelectTrailingIcon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkSelectTrailingIcon
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkSelectTrailingIcon"]{0.7647, 1.0000, 0.8571, 0.4583, 0.8923, 0.3334, 0.9208, 1.0000, 0.5000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, onClick. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: boundary. _Effort: medium._

#### Code Quality

- **File size.** The component is 585 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["SparkSelectTrailingIcon"] --> u0["Dropdown"]
  c --> u1["MultiChoiceDropdown"]
  c --> u2["SelectTextField"]
  c --> u3["SingleChoiceDropdown"]
  c --> u4["TextFieldWithDropdown"]
```

**Components built on SparkSelectTrailingIcon**

- [Dropdown](spark-com-adevinta-spark-components-textfields-dropdown-355f2820-dropdown.md)
- [MultiChoiceDropdown](spark-multichoicedropdown.md)
- [SelectTextField](spark-selecttextfield.md)
- [SingleChoiceDropdown](spark-singlechoicedropdown.md)
- [TextFieldWithDropdown](spark-catalog-textfieldwithdropdown.md)

## Similarity

```mermaid
quadrantChart
    title SparkSelectTrailingIcon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkSelectTrailingIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    UpNavigationIcon: [0.66, 0.50]
    RatingStar: [0.60, 0.59]
    DismissIcon: [0.58, 0.41]
    CloseIconButton: [0.58, 0.42]
    DisplayModeToggle: [0.58, 0.60]
    ActiveIcon: [0.56, 0.29]
    AppIcon: [0.56, 0.03]
    Icon: [0.56, 0.67]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [UpNavigationIcon](spark-upnavigationicon.md) | spark | Jetpack Compose | 80.0 | Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | This one is an image and UpNavigationIcon is a button. Only this one can appear only sometimes. |
| [RatingStar](spark-ratingstar.md) | spark | Jetpack Compose | 85.3 | Both are images. Both can appear only sometimes, and have an image that can show an image or media and carry a label. | Only this one has a button that can be pressed, and has an image in a button. |
| [DismissIcon](spark-dismissicon.md) | spark | Jetpack Compose | 74.7 | Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | Only this one can appear only sometimes, and has an image. Only DismissIcon has text in a tooltip, a tooltip and room for content. Not found in DismissIcon: what it is for. |
| [CloseIconButton](spark-com-adevinta-spark-components-dialog-modalscaffold-f93cdaf2-closeiconbutton.md) | spark | Jetpack Compose | 75.0 | Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | This one is an image and CloseIconButton is a button. Only this one can appear only sometimes. Only CloseIconButton can appear elsewhere on the page. |
| [DisplayModeToggle](../compose-material3/material3-displaymodetoggle.md) | material3 | Jetpack Compose | 85.8 | Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | This one is an image and DisplayModeToggle is a button. Only this one can appear only sometimes. Only DisplayModeToggle can appear elsewhere on the page. |
| [ActiveIcon](../compose-material3/material3-activeicon.md) | material3 | Jetpack Compose | 67.0 | Both are images. Both have an image that can show an image or media and carry a label. | Only this one can appear only sometimes, has a button that can be pressed, and has an image in a button. |
| [AppIcon](spark-catalog-appicon.md) | spark-catalog | Jetpack Compose | 48.8 | Both are images. Both have an image that can show an image or media and carry a label. | Only this one can appear only sometimes, has a button that can be pressed, and has an image in a button. |
| [Icon](../compose-material3/material3-commonmain-androidx-compose-material3-icon-icon.md) | material3 | Jetpack Compose | 90.1 | Both are images. Both have an image that can show an image or media and carry a label. | Only this one can appear only sometimes, has a button that can be pressed, and has an image in a button. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
