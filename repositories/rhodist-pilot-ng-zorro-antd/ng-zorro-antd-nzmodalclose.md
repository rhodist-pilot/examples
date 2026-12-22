---
name: NzModalClose
repository: rhodist-pilot/ng-zorro-antd
source: components/modal/modal-close.component.ts
framework: Angular
written or installed: written
owner: "@hsuanxyz"
score: 81.64
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# NzModalClose

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzModalClose
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzModalClose"]{1.0000, 1.0000, 1.0000, 0.0000, 0.7692, 0.5952, 0.9167, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 37180 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzModalClose
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzModalClose: [0.93, 0.50] radius: 8, color: #1a7f37
    CopyCodeButton: [0.72, 0.26]
    SparkTextLink: [0.71, 0.52]
    Carousel.PageIndicator: [0.63, 0.53]
    AddButton: [0.62, 0.35]
    RepeatableIconButton: [0.58, 0.40]
    TabItemViewDeprecated: [0.56, 0.49]
    TabSingleItemDeprecated: [0.56, 0.57]
    TextFieldClearButton: [0.54, 0.21]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CopyCodeButton](../rhodist-pilot-bits-ui/docs-copycodebutton.md) | docs | Svelte | 67.1 | Both are buttons. Both have a button that can carry a label and be pressed. | Only this one has text in a button. Only CopyCodeButton can appear only sometimes. |
| [SparkTextLink](../rhodist-pilot-spark-ios/sparkcomponenttextlink-sparktextlink.md) | SparkComponentTextLink | SwiftUI | 83.1 | Both are buttons. Both have a button that can carry a label and be pressed, and have text in a button. | Only SparkTextLink can be hidden and appear only sometimes. |
| [Carousel.PageIndicator](../rhodist-pilot-spark-web/spark-ui-components-carousel-pageindicator.md) | @spark-ui/components | React | 83.1 | Both are buttons. Both have a button that can carry a label and be pressed. | Only this one has text in a button. Only Carousel.PageIndicator has a button that can show content, and has room for content in a button. |
| [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) | @rc-component/tabs | React | 72.6 | Both are buttons. Both have a button that can carry a label and be pressed. | Only this one has text in a button. Only AddButton can appear only sometimes, and has a button that can show content. |
| [RepeatableIconButton](../rhodist-pilot-spark-android/spark-repeatableiconbutton.md) | spark | Jetpack Compose | 75.8 | Both are buttons. Both have a button that can carry a label and be pressed. | Only this one has text in a button. Only RepeatableIconButton has a button that can be disabled. |
| [TabItemViewDeprecated](../rhodist-pilot-spark-ios/sparkcomponenttab-tabitemviewdeprecated.md) | SparkComponentTab | SwiftUI | 80.8 | Both are buttons. Both can carry a label, have a button that can be pressed, and have text. | Only TabItemViewDeprecated can appear elsewhere on the page and appear only sometimes. |
| [TabSingleItemDeprecated](../rhodist-pilot-spark-ios/sparkcomponenttab-tabsingleitemdeprecated.md) | SparkComponentTab | SwiftUI | 86.1 | Both are buttons. Both can carry a label, have a button that can be pressed, and have text. | Only TabSingleItemDeprecated can appear elsewhere on the page and appear only sometimes. |
| [TextFieldClearButton](../rhodist-pilot-spark-ios/sparkcomponenttextinput-textfieldclearbutton.md) | SparkComponentTextInput | SwiftUI | 64.3 | Both are buttons. Both have a button that can carry a label and be pressed. | Only this one has text in a button. Only TextFieldClearButton has an image that can show an image or media, and has an image in a button. |
