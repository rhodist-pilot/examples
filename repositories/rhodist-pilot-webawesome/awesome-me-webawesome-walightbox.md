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
rhodist version: source-104857db1256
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

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 214.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 42.3 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.4 KB of code from outside its repository, mostly from @shoelace-style/localize. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 31 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 1398 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Documented states.** States the documentation doesn't show: default, error. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._
- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: label. Add a type to each one. _Effort: medium._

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
