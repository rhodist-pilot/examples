---
name: NzModalContainer
repository: rhodist-pilot/ng-zorro-antd
source: components/modal/modal-container.component.ts
framework: Angular
written or installed: written
owner: "@hsuanxyz"
score: 76.14
findings:
  - button name
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - focus management
  - import hygiene
  - semantic elements
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzModalContainer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzModalContainer
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzModalContainer"]{0.6667, 1.0000, 1.0000, 0.0000, 0.7692, 0.5952, 0.9167, 1.0000, 0.7500, 1.0000, 1.0000}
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
- **Bundle size.** The component's code is 160.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 371.4 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 25.9 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._
- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzModalContainer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzModalContainer: [0.93, 0.50] radius: 8, color: #1a7f37
    NzModalConfirmContainer: [0.66, 0.57]
    Content: [0.38, 0.39]
    Panel: [0.38, 0.44]
    PurePanel: [0.38, 0.50]
    WaDialog: [0.32, 0.46]
    WaDrawer: [0.32, 0.46]
    Drawer: [0.32, 0.33]
    ColorSelector: [0.30, 0.24]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzModalConfirmContainer](ng-zorro-antd-nzmodalconfirmcontainer.md) | ng-zorro-antd | Angular | 80.5 | Both are dialogs. Both can appear elsewhere on the page, have a dialog that can take focus and be pressed, and have a button that can be pressed. | Only NzModalConfirmContainer has a button that can be disabled and show content, and has text that can show content. |
| [Content](../react-component-dialog/rc-component-dialog-content.md) | @rc-component/dialog | React | 69.3 | Both are dialogs. Both have a dialog that can take focus and be pressed, and have a button that can be pressed. | Only this one can appear elsewhere on the page, and has a button in a document and a document in a dialog. Only Content has a dialog that can react to focus, hold focus until dismissed and carry a label. |
| [Panel](../react-component-dialog/rc-component-dialog-panel.md) | @rc-component/dialog | React | 72.7 | Both are dialogs. Both have a dialog that can take focus and be pressed, and have a button that can be pressed. | Only this one can appear elsewhere on the page, and has a button in a document and a document in a dialog. Only Panel has a dialog that can react to focus, hold focus until dismissed and carry a label. |
| [PurePanel](../rhodist-pilot-ant-design/antd-components-modal-purepanel-purepanel.md) | antd | React | 76.1 | Both are dialogs. Both have a dialog that can take focus and be pressed, and have a button that can be pressed. | Only this one can appear elsewhere on the page, and has a button in a document and a document in a dialog. Only PurePanel has a dialog that can react to focus, hold focus until dismissed and carry a label. |
| [WaDialog](../rhodist-pilot-webawesome/awesome-me-webawesome-wadialog.md) | @awesome.me/webawesome | Lit | 73.7 | Both are dialogs. Both can appear only sometimes and show content, and have a dialog that can be pressed. | Only this one can appear elsewhere on the page, has a dialog that can take focus, and has a button that can be pressed. Only WaDialog can be hidden, has a dialog that can carry a label, and has a heading that can show content. |
| [WaDrawer](../rhodist-pilot-webawesome/awesome-me-webawesome-wadrawer.md) | @awesome.me/webawesome | Lit | 73.8 | Both are dialogs. Both can appear only sometimes and show content, and have a dialog that can be pressed. | Only this one can appear elsewhere on the page, has a dialog that can take focus, and has a button that can be pressed. Only WaDrawer can be hidden, has a dialog that can carry a label, and has a heading that can show content. |
| [Drawer](../rhodist-pilot-naive-ui/naive-ui-drawer.md) | naive-ui | Vue | 65.7 | Both are dialogs. Both can appear elsewhere on the page, take focus and be pressed, and have a dialog. | Only Drawer can scroll and react to focus, and has a dialog that can hold focus until dismissed. |
| [ColorSelector](../rhodist-pilot-spark-android/spark-catalog-colorselector.md) | spark-catalog | Jetpack Compose | 60.3 | Both are dialogs. Both can appear elsewhere on the page, be pressed and appear only sometimes, and have a dialog. | Only this one has a dialog that can take focus, and has a button in a document and a document in a dialog. Only ColorSelector has a navigation that can show content, has a region that can show content, and has text that can show content. |
