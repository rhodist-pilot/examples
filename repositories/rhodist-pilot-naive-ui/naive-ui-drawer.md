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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: show, width, height, placement, maskClosable, showMask, to, displayDirective, nativeScrollbar, zIndex, onMaskClick, scrollbarProps, contentClass, contentStyle, trapFocus, onEsc, autoFocus, closeOnEsc, blockScroll, maxWidth, maxHeight, minWidth, minHeight, resizable, defaultWidth, defaultHeight, onUpdateWidth, onUpdateHeight, onUpdate:width, onUpdate:height, onUpdate:show, onUpdateShow, onAfterEnter, onAfterLeave, drawerStyle, drawerClass, target, onShow, onHide. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 82680 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 159.1 KB of code from outside its repository, most of it from lodash-es, @juggle/resize-observer, seemly. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 11764 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 39 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: width, height, placement, showMask, to, displayDirective, onMaskClick, scrollbarProps, contentStyle, onEsc, defaultWidth, defaultHeight, onUpdateWidth, onUpdateHeight, onUpdate:width, onUpdate:height, onUpdate:show, onUpdateShow, onAfterEnter, onAfterLeave, drawerStyle, target, onShow, onHide. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Versioning & Stability

- **Deprecations.** Annotate deprecated inputs and include migration guidance naming what to use instead: drawerStyle. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 28. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 397 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `Drawer.tsx:392`: The `autoFocus` attribute is found here, which can cause usability issues for sighted and non-sighted users.

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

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
