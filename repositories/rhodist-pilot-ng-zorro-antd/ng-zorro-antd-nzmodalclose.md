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
rhodist version: source-253f0ffe9790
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 37.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
    AddButton: [0.62, 0.41]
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
| [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) | @rc-component/tabs | React | 76.2 | Both are buttons. Both have a button that can carry a label and be pressed. | Only this one has text in a button. Only AddButton can appear only sometimes, and has a button that can show content. |
| [RepeatableIconButton](../rhodist-pilot-spark-android/spark-repeatableiconbutton.md) | spark | Jetpack Compose | 75.8 | Both are buttons. Both have a button that can carry a label and be pressed. | Only this one has text in a button. Only RepeatableIconButton has a button that can be disabled. |
| [TabItemViewDeprecated](../rhodist-pilot-spark-ios/sparkcomponenttab-tabitemviewdeprecated.md) | SparkComponentTab | SwiftUI | 80.8 | Both are buttons. Both can carry a label, have a button that can be pressed, and have text. | Only TabItemViewDeprecated can appear elsewhere on the page and appear only sometimes. |
| [TabSingleItemDeprecated](../rhodist-pilot-spark-ios/sparkcomponenttab-tabsingleitemdeprecated.md) | SparkComponentTab | SwiftUI | 86.1 | Both are buttons. Both can carry a label, have a button that can be pressed, and have text. | Only TabSingleItemDeprecated can appear elsewhere on the page and appear only sometimes. |
| [TextFieldClearButton](../rhodist-pilot-spark-ios/sparkcomponenttextinput-textfieldclearbutton.md) | SparkComponentTextInput | SwiftUI | 64.3 | Both are buttons. Both have a button that can carry a label and be pressed. | Only this one has text in a button. Only TextFieldClearButton has an image that can show an image or media, and has an image in a button. |
