---
name: Drawer
repository: rhodist-pilot/naive-ui
source: src/drawer/src/Drawer.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 65.67
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - deprecation hygiene
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - style overrides
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Drawer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Drawer
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Drawer"]{1.0000, 1.0000, 0.6309, 0.2143, 0.0000, 0.5000, 0.7481, 1.0000, 0.8462, 0.3750, 0.6667, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: show, width, height, placement, maskClosable, showMask, to, displayDirective, nativeScrollbar, zIndex, onMaskClick, scrollbarProps, contentClass, contentStyle, trapFocus, onEsc, autoFocus, closeOnEsc, blockScroll, maxWidth, maxHeight, minWidth, minHeight, resizable, defaultWidth, defaultHeight, onUpdateWidth, onUpdateHeight, onUpdate:width, onUpdate:height, onUpdate:show, onUpdateShow, onAfterEnter, onAfterLeave, drawerStyle, drawerClass, target, onShow, onHide. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 82.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 159.1 KB of code from outside its repository, mostly from lodash-es, @juggle/resize-observer, seemly. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 11.8 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 39 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: width, height, placement, showMask, to, displayDirective, onMaskClick, scrollbarProps, contentStyle, onEsc, defaultWidth, defaultHeight, onUpdateWidth, onUpdateHeight, onUpdate:width, onUpdate:height, onUpdate:show, onUpdateShow, onAfterEnter, onAfterLeave, drawerStyle, target, onShow, onHide. Add a type to each one. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Versioning & Stability

- **Retired inputs.** Inputs being retired without saying so, or without naming what to use instead: drawerStyle. Mark each one as deprecated and name its replacement. _Effort: small._

#### Code Quality

- **Complexity.** One function has 28 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 397 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `Drawer.tsx:392`: The `autoFocus` attribute is found here, which can cause usability issues for sighted and non-sighted users.

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NDrawerBodyWrapper"] --> c["Drawer"]
  p1["VLazyTeleport"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Drawer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Drawer: [0.93, 0.50] radius: 8, color: #1a7f37
    DrawerBodyWrapper: [0.54, 0.42]
    Dialog: [0.42, 0.66]
    Content: [0.42, 0.56]
    Panel: [0.42, 0.62]
    PurePanel: [0.42, 0.67]
    NDialogEnvironment: [0.36, 0.40]
    NDialogProvider: [0.36, 0.47]
    ModalSample: [0.34, 0.32]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DrawerBodyWrapper](naive-ui-drawerbodywrapper.md) | naive-ui | Vue | 61.0 | Both are dialogs. Both can scroll, react to focus and react to hover, and have a dialog that can hold focus until dismissed. | Only this one can appear elsewhere on the page. |
| [Dialog](../rhodist-pilot-known-components/fixture-feature-react-composition-dialog.md) | @fixture/feature-react-composition | React | 75.1 | Both are dialogs. Both can be pressed, have a dialog that can hold focus until dismissed, and have room for content in a dialog. | Only this one can scroll, react to focus and react to hover. |
| [Content](../react-component-dialog/rc-component-dialog-content.md) | @rc-component/dialog | React | 69.3 | Both are dialogs. Both can react to focus, take focus and be pressed, and have a dialog that can hold focus until dismissed. | Only this one can scroll, react to hover and appear elsewhere on the page. Only Content has a dialog that can carry a label, and has a button that can carry a label and be disabled. |
| [Panel](../react-component-dialog/rc-component-dialog-panel.md) | @rc-component/dialog | React | 72.7 | Both are dialogs. Both can react to focus, take focus and be pressed, and have a dialog that can hold focus until dismissed. | Only this one can scroll, react to hover and appear elsewhere on the page. Only Panel has a dialog that can carry a label, and has a button that can carry a label and be disabled. |
| [PurePanel](../rhodist-pilot-ant-design/antd-components-modal-purepanel-purepanel.md) | antd | React | 76.1 | Both are dialogs. Both can react to focus, take focus and be pressed, and have a dialog that can hold focus until dismissed. | Only this one can scroll, react to hover and appear elsewhere on the page. Only PurePanel has a dialog that can carry a label, and has a button that can carry a label and be disabled. |
| [NDialogEnvironment](naive-ui-ndialogenvironment.md) | naive-ui | Vue | 59.6 | Both are dialogs. Both can scroll, react to focus, react to hover and appear elsewhere on the page. | Only this one has a dialog that can hold focus until dismissed. Only NDialogEnvironment can work in a form, has a button that can respond to keys, and has text that can be disabled. |
| [NDialogProvider](naive-ui-ndialogprovider.md) | naive-ui | Vue | 63.9 | Both are dialogs. Both can scroll, react to focus, react to hover and appear elsewhere on the page. | Only this one has a dialog that can hold focus until dismissed. Only NDialogProvider can work in a form, has a button that can respond to keys, and has text that can be disabled. |
| [ModalSample](../rhodist-pilot-spark-android/spark-catalog-modalsample.md) | spark-catalog | Jetpack Compose | 54.8 | Both are dialogs. Both can scroll, react to focus, appear elsewhere on the page and be pressed. | Only this one can react to hover and be hidden, and has a dialog that can hold focus until dismissed. Only ModalSample has a text field that can change a value and hold a value, and has an image that can show an image or media. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
