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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 160455 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 371.4 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 25859 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._
- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
