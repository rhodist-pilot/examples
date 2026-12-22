---
name: WaLightbox
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/lightbox/lightbox.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 72.27
findings:
  - changelog
  - edge case coverage
  - error containment
  - few runtime dependencies
  - focus management
  - import hygiene
  - keyboard operability
  - loading state handling
  - no known vulnerabilities
  - semantic elements
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - translatable text
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - validated urls
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# WaLightbox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaLightbox
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["WaLightbox"]{0.9456, 1.0000, 0.9583, 0.5000, 0.7692, 0.1667, 0.5000, 0.5000, 0.6667, 0.5000, 0.6250, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 214558 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 42273 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.4 KB of code from outside its repository, most of it from @shoelace-style/localize. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 31. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 1398 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default, error. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._
- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: label. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaLightbox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaLightbox: [0.93, 0.50] radius: 8, color: #1a7f37
    NDialogEnvironment: [0.36, 0.29]
    NDialogProvider: [0.36, 0.36]
    Content: [0.33, 0.45]
    Panel: [0.33, 0.51]
    PurePanel: [0.33, 0.56]
    Dialog: [0.33, 0.65]
    NDialog: [0.31, 0.46]
    DrawerBodyWrapper: [0.30, 0.31]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NDialogEnvironment](../rhodist-pilot-naive-ui/naive-ui-ndialogenvironment.md) | naive-ui | Vue | 59.6 | Both are dialogs. Both can scroll and react to hover, have text that can be hidden, and have a button that can be disabled. | Only this one has a tab that can carry a label, and has a dialog that can respond to keys and carry a label. Only NDialogEnvironment has a dialog that can show content, has a button that can react to focus, and has a heading that can show content. |
| [NDialogProvider](../rhodist-pilot-naive-ui/naive-ui-ndialogprovider.md) | naive-ui | Vue | 63.9 | Both are dialogs. Both can scroll and react to hover, have text that can be hidden, and have a button that can be disabled. | Only this one has a tab that can carry a label, and has a dialog that can respond to keys and carry a label. Only NDialogProvider has a dialog that can show content, has a button that can react to focus, and has a heading that can show content. |
| [Content](../react-component-dialog/rc-component-dialog-content.md) | @rc-component/dialog | React | 69.3 | Both are dialogs. Both have a dialog that can take focus, be pressed and carry a label, and have a button that can carry a label. | Only this one has a tab list that can be hidden, has a tab that can carry a label, and has a dialog that can respond to keys. Only Content has a dialog that can react to focus and hold focus until dismissed. |
| [Panel](../react-component-dialog/rc-component-dialog-panel.md) | @rc-component/dialog | React | 72.7 | Both are dialogs. Both have a dialog that can take focus, be pressed and carry a label, and have a button that can carry a label. | Only this one has a tab list that can be hidden, has a tab that can carry a label, and has a dialog that can respond to keys. Only Panel has a dialog that can react to focus and hold focus until dismissed. |
| [PurePanel](../rhodist-pilot-ant-design/antd-components-modal-purepanel-purepanel.md) | antd | React | 76.1 | Both are dialogs. Both have a dialog that can take focus, be pressed and carry a label, and have a button that can carry a label. | Only this one has a tab list that can be hidden, has a tab that can carry a label, and has a dialog that can respond to keys. Only PurePanel has a dialog that can react to focus and hold focus until dismissed. |
| [Dialog](../rhodist-pilot-acme-design-system/acme-react-dialog.md) | @acme/react | React | 81.1 | Both are dialogs. Both have a dialog that can respond to keys and carry a label, have text that can be hidden, and have a button that can be disabled. | Only this one has a tab list that can be hidden, has a tab that can carry a label, and has a dialog that can take focus. Only Dialog has a button that can show that it is busy, has a heading that can show content, and has text in a button. |
| [NDialog](../rhodist-pilot-naive-ui/naive-ui-ndialog.md) | naive-ui | Vue | 70.2 | Both are dialogs. Both can respond to keys, have text that can be hidden, and have a button that can be disabled and be pressed. | Only this one has a tab list that can be hidden, has a tab that can carry a label, and has a dialog that can respond to keys. Only NDialog has a button that can react to focus and respond to keys, and has text that can be disabled. |
| [DrawerBodyWrapper](../rhodist-pilot-naive-ui/naive-ui-drawerbodywrapper.md) | naive-ui | Vue | 61.0 | Both are dialogs. Both can scroll, react to hover, be hidden and take focus. | Only this one has a tab that can carry a label, and has a dialog that can respond to keys and carry a label. Only DrawerBodyWrapper can react to focus, and has a dialog that can hold focus until dismissed. |
