---
name: WaPopover
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/popover/popover.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 72.65
findings:
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - loading state handling
  - no known vulnerabilities
  - ssr compatibility
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# WaPopover

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaPopover
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["WaPopover"]{1.0000, 1.0000, 0.2857, 0.7000, 0.1667, 0.9167, 0.5000, 0.5000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 52.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 10.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 78.7 KB of code from outside its repository, mostly from @floating-ui/core, @floating-ui/dom, @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaPopover
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaPopover: [0.93, 0.50] radius: 8, color: #1a7f37
    WaDialog: [0.34, 0.57]
    WaDrawer: [0.34, 0.57]
    Dialog: [0.34, 0.54]
    ColorSelector: [0.31, 0.29]
    NzModalContainer: [0.30, 0.56]
    Content: [0.30, 0.44]
    Panel: [0.30, 0.50]
    PurePanel: [0.30, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaDialog](awesome-me-webawesome-wadialog.md) | @awesome.me/webawesome | Lit | 76.8 | Both are dialogs. Both can be pressed and show content, and have a dialog. | Only WaDialog can be hidden and appear only sometimes, and has a dialog that can carry a label. |
| [WaDrawer](awesome-me-webawesome-wadrawer.md) | @awesome.me/webawesome | Lit | 76.9 | Both are dialogs. Both can be pressed and show content, and have a dialog. | Only WaDrawer can be hidden and appear only sometimes, and has a dialog that can carry a label. |
| [Dialog](../rhodist-pilot-known-components/fixture-feature-react-composition-dialog.md) | @fixture/feature-react-composition | React | 75.1 | Both are dialogs. Both can be pressed and show content, and have a dialog. | Only Dialog can appear only sometimes, and has a dialog that can hold focus until dismissed. |
| [ColorSelector](../rhodist-pilot-spark-android/spark-catalog-colorselector.md) | spark-catalog | Jetpack Compose | 60.3 | Both are dialogs. Both can be pressed and show content, and have a dialog. | Only ColorSelector can appear elsewhere on the page and appear only sometimes, and has a navigation in a region. |
| [NzModalContainer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmodalcontainer.md) | ng-zorro-antd | Angular | 76.1 | Both are dialogs. Both can be pressed and show content, and have a dialog. | Only NzModalContainer can appear elsewhere on the page, has a dialog that can take focus, and has a button in a document. |
| [Content](../react-component-dialog/rc-component-dialog-content.md) | @rc-component/dialog | React | 69.3 | Both are dialogs. Both can be pressed and show content, and have a dialog. | Only Content has a dialog that can react to focus, take focus and hold focus until dismissed. |
| [Panel](../react-component-dialog/rc-component-dialog-panel.md) | @rc-component/dialog | React | 72.7 | Both are dialogs. Both can be pressed and show content, and have a dialog. | Only Panel has a dialog that can react to focus, take focus and hold focus until dismissed. |
| [PurePanel](../rhodist-pilot-ant-design/antd-components-modal-purepanel-purepanel.md) | antd | React | 76.1 | Both are dialogs. Both can be pressed and show content, and have a dialog. | Only PurePanel has a dialog that can react to focus, take focus and hold focus until dismissed. |
