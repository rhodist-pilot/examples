---
name: NzModalConfirmContainer
repository: rhodist-pilot/ng-zorro-antd
source: components/modal/modal-confirm-container.component.ts
framework: Angular
written or installed: written
owner: "@hsuanxyz"
score: 80.46
findings:
  - button name
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - focus management
  - import hygiene
  - input documentation
  - semantic elements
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

# NzModalConfirmContainer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzModalConfirmContainer
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzModalConfirmContainer"]{0.8111, 1.0000, 1.0000, 0.0000, 0.7692, 0.5952, 0.9167, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: onCancelTriggered, onOkTriggered. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 156.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 25.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 253.2 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._
- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._

#### Code Quality

- **Import structure.** The code has 7 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzModalConfirmContainer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzModalConfirmContainer: [0.93, 0.50] radius: 8, color: #1a7f37
    NzModalContainer: [0.66, 0.43]
    Content: [0.45, 0.31]
    Panel: [0.45, 0.37]
    PurePanel: [0.45, 0.43]
    NzPopconfirm: [0.33, 0.35]
    ColorSelector: [0.32, 0.16]
    Nudger: [0.31, 0.58]
    SparkNudger: [0.31, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzModalContainer](ng-zorro-antd-nzmodalcontainer.md) | ng-zorro-antd | Angular | 76.1 | Both are dialogs. Both can appear elsewhere on the page, have a dialog that can take focus and be pressed, and have a button that can be pressed. | Only this one has a button that can be disabled and show content, and has text that can show content. |
| [Content](../react-component-dialog/rc-component-dialog-content.md) | @rc-component/dialog | React | 69.3 | Both are dialogs. Both have a dialog that can take focus and be pressed, and have a button that can be disabled and show content. | Only this one can appear elsewhere on the page, has text that can show content, and has text in a document. Only Content has a dialog that can react to focus, hold focus until dismissed and carry a label. |
| [Panel](../react-component-dialog/rc-component-dialog-panel.md) | @rc-component/dialog | React | 72.7 | Both are dialogs. Both have a dialog that can take focus and be pressed, and have a button that can be disabled and show content. | Only this one can appear elsewhere on the page, has text that can show content, and has text in a document. Only Panel has a dialog that can react to focus, hold focus until dismissed and carry a label. |
| [PurePanel](../rhodist-pilot-ant-design/antd-components-modal-purepanel-purepanel.md) | antd | React | 76.1 | Both are dialogs. Both have a dialog that can take focus and be pressed, and have a button that can be disabled and show content. | Only this one can appear elsewhere on the page, has text that can show content, and has text in a document. Only PurePanel has a dialog that can react to focus, hold focus until dismissed and carry a label. |
| [NzPopconfirm](ng-zorro-antd-nzpopconfirm.md) | ng-zorro-antd | Angular | 71.6 | Both can appear elsewhere on the page, and have a button that can be disabled, show content and be pressed. | Only this one has a dialog that can take focus and be pressed, and has text that can show content. Only NzPopconfirm has a button and text. Not found in NzPopconfirm: what it is for. |
| [ColorSelector](../rhodist-pilot-spark-android/spark-catalog-colorselector.md) | spark-catalog | Jetpack Compose | 60.3 | Both are dialogs. Both can appear elsewhere on the page and be pressed, have text that can show content, and have a dialog. | Only this one has a dialog that can take focus, and has a button that can be disabled and show content. Only ColorSelector has a navigation that can show content, has a region that can show content, and has a navigation in a dialog. |
| [Nudger](../rhodist-pilot-spark-android/spark-nudger.md) | spark | Jetpack Compose | 85.4 | Both can take focus, have a button that can be disabled and be pressed, and have text that can show content. | Only this one can appear elsewhere on the page, has a dialog that can be pressed, and has a button that can show content. Only Nudger has a button that can carry a label. Not found in Nudger: what it is for. |
| [SparkNudger](../rhodist-pilot-spark-android/spark-sparknudger.md) | spark | Jetpack Compose | 80.6 | Both can take focus, have a button that can be disabled and be pressed, and have text that can show content. | Only this one can appear elsewhere on the page, has a dialog that can be pressed, and has a button that can show content. Only SparkNudger has a button that can carry a label. Not found in SparkNudger: what it is for. |
