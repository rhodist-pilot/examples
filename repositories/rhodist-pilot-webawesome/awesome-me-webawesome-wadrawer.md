---
name: WaDrawer
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/drawer/drawer.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 73.76
findings:
  - boolean input hygiene
  - changelog
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - loading state handling
  - no known vulnerabilities
  - ssr compatibility
  - state coverage
  - translatable text
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - WaDialog
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# WaDrawer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaDrawer
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaDrawer"]{1.0000, 1.0000, 0.9107, 0.5000, 0.7000, 0.1667, 0.9167, 0.5000, 0.0000, 0.5000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 190.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 37.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.4 KB of code from outside its repository, mostly from @shoelace-style/localize. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **On/off inputs.** Some on/off inputs look like one choice split into several: withFooter / withLabel. Combine them into a single input that lists the options. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: label. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaDrawer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaDrawer: [0.93, 0.50] radius: 8, color: #1a7f37
    WaDialog: [0.88, 0.50]
    Dialog · acme/react: [0.42, 0.62]
    Content: [0.36, 0.43]
    Panel: [0.36, 0.48]
    PurePanel: [0.36, 0.54]
    Dialog · fixture/feature-react-composition: [0.35, 0.52]
    WaPopover: [0.34, 0.48]
    BottomSheetScaffold: [0.33, 0.64]
```

The most similar is WaDialog. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaDialog](awesome-me-webawesome-wadialog.md) | @awesome.me/webawesome | Lit | 73.7 | Both are dialogs. Both can be hidden, have a dialog that can be pressed and carry a label, and have a heading that can show content. | — |
| [Dialog · @acme/react](../rhodist-pilot-acme-design-system/acme-react-dialog.md) | @acme/react | React | 81.1 | Both are dialogs. Both can be hidden and be pressed, have a dialog that can carry a label, and have a heading that can show content. | Only this one has a dialog that can be pressed, and has room for content in a heading. Only Dialog · @acme/react has a dialog that can respond to keys, has a button that can show that it is busy, and has text that can be hidden. |
| [Content](../react-component-dialog/rc-component-dialog-content.md) | @rc-component/dialog | React | 69.3 | Both are dialogs. Both have a dialog that can be pressed and carry a label, and have room for content in a dialog. | Only this one can be hidden, has a heading that can show content, and has a heading in a dialog. Only Content has a dialog that can react to focus, take focus and hold focus until dismissed. |
| [Panel](../react-component-dialog/rc-component-dialog-panel.md) | @rc-component/dialog | React | 72.7 | Both are dialogs. Both have a dialog that can be pressed and carry a label, and have room for content in a dialog. | Only this one can be hidden, has a heading that can show content, and has a heading in a dialog. Only Panel has a dialog that can react to focus, take focus and hold focus until dismissed. |
| [PurePanel](../rhodist-pilot-ant-design/antd-components-modal-purepanel-purepanel.md) | antd | React | 76.1 | Both are dialogs. Both have a dialog that can be pressed and carry a label, and have room for content in a dialog. | Only this one can be hidden, has a heading that can show content, and has a heading in a dialog. Only PurePanel has a dialog that can react to focus, take focus and hold focus until dismissed. |
| [Dialog · @fixture/feature-react-composition](../rhodist-pilot-known-components/fixture-feature-react-composition-dialog.md) | @fixture/feature-react-composition | React | 75.1 | Both are dialogs. Both can be pressed, have a heading that can show content, and have a heading in a dialog and room for content in a dialog. | Only this one can be hidden, and has a dialog that can be pressed and carry a label. Only Dialog · @fixture/feature-react-composition has a dialog that can hold focus until dismissed, and has a button that can show content and be pressed. |
| [WaPopover](awesome-me-webawesome-wapopover.md) | @awesome.me/webawesome | Lit | 72.7 | Both are dialogs. Both can be pressed and show content, and have a dialog. | Only this one can be hidden and appear only sometimes, and has a dialog that can carry a label. |
| [BottomSheetScaffold](../rhodist-pilot-spark-android/spark-bottomsheetscaffold.md) | spark | Jetpack Compose | 82.1 | Both are dialogs. Both can carry a label and appear only sometimes, and have room for content in a dialog and a dialog. | Only this one can be hidden, has a dialog that can be pressed, and has a heading that can show content. Only BottomSheetScaffold has a dialog that can show content. |
