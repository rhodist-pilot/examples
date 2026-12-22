---
name: WaDialog
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/dialog/dialog.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 73.68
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
  - WaDrawer
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# WaDialog

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaDialog
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaDialog"]{1.0000, 1.0000, 0.9028, 0.5000, 0.7000, 0.1667, 0.9167, 0.5000, 0.0000, 0.5000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 188944 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 37097 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.4 KB of code from outside its repository, most of it from @shoelace-style/localize. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: withFooter / withLabel. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: label. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaDialog
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaDialog: [0.93, 0.50] radius: 8, color: #1a7f37
    WaDrawer: [0.88, 0.50]
    Dialog · acme/react: [0.42, 0.62]
    Content: [0.36, 0.43]
    Panel: [0.36, 0.48]
    PurePanel: [0.36, 0.54]
    Dialog · fixture/feature-react-composition: [0.35, 0.52]
    WaPopover: [0.34, 0.48]
    BottomSheetScaffold: [0.33, 0.64]
```

The most similar is WaDrawer. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaDrawer](awesome-me-webawesome-wadrawer.md) | @awesome.me/webawesome | Lit | 73.8 | Both are dialogs. Both can be hidden, have a dialog that can be pressed and carry a label, and have a heading that can show content. | — |
| [Dialog · @acme/react](../rhodist-pilot-acme-design-system/acme-react-dialog.md) | @acme/react | React | 81.1 | Both are dialogs. Both can be hidden and be pressed, have a dialog that can carry a label, and have a heading that can show content. | Only this one has a dialog that can be pressed, and has room for content in a heading. Only Dialog · @acme/react has a dialog that can respond to keys, has a button that can show that it is busy, and has text that can be hidden. |
| [Content](../react-component-dialog/rc-component-dialog-content.md) | @rc-component/dialog | React | 69.3 | Both are dialogs. Both have a dialog that can be pressed and carry a label, and have room for content in a dialog. | Only this one can be hidden, has a heading that can show content, and has a heading in a dialog. Only Content has a dialog that can react to focus, take focus and hold focus until dismissed. |
| [Panel](../react-component-dialog/rc-component-dialog-panel.md) | @rc-component/dialog | React | 72.7 | Both are dialogs. Both have a dialog that can be pressed and carry a label, and have room for content in a dialog. | Only this one can be hidden, has a heading that can show content, and has a heading in a dialog. Only Panel has a dialog that can react to focus, take focus and hold focus until dismissed. |
| [PurePanel](../rhodist-pilot-ant-design/antd-components-modal-purepanel-purepanel.md) | antd | React | 76.1 | Both are dialogs. Both have a dialog that can be pressed and carry a label, and have room for content in a dialog. | Only this one can be hidden, has a heading that can show content, and has a heading in a dialog. Only PurePanel has a dialog that can react to focus, take focus and hold focus until dismissed. |
| [Dialog · @fixture/feature-react-composition](../rhodist-pilot-known-components/fixture-feature-react-composition-dialog.md) | @fixture/feature-react-composition | React | 75.1 | Both are dialogs. Both can be pressed, have a heading that can show content, and have a heading in a dialog and room for content in a dialog. | Only this one can be hidden, and has a dialog that can be pressed and carry a label. Only Dialog · @fixture/feature-react-composition has a dialog that can hold focus until dismissed, and has a button that can show content and be pressed. |
| [WaPopover](awesome-me-webawesome-wapopover.md) | @awesome.me/webawesome | Lit | 72.7 | Both are dialogs. Both can be pressed and show content, and have a dialog. | Only this one can be hidden and appear only sometimes, and has a dialog that can carry a label. |
| [BottomSheetScaffold](../rhodist-pilot-spark-android/spark-bottomsheetscaffold.md) | spark | Jetpack Compose | 82.1 | Both are dialogs. Both can carry a label and appear only sometimes, and have room for content in a dialog and a dialog. | Only this one can be hidden, has a dialog that can be pressed, and has a heading that can show content. Only BottomSheetScaffold has a dialog that can show content. |
