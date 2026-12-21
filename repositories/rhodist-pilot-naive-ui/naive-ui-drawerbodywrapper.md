---
name: DrawerBodyWrapper
repository: rhodist-pilot/naive-ui
source: src/drawer/src/DrawerBodyWrapper.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 61
findings:
  - component description
  - composed content
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - focus management
  - input defaults
  - input documentation
  - null tolerance
  - required input defaults
  - semantic elements
  - simple functions
  - small files
  - ssr compatibility
  - style overrides
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# DrawerBodyWrapper

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DrawerBodyWrapper
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["DrawerBodyWrapper"]{0.7843, 1.0000, 0.6905, 0.2143, 0.0000, 0.5000, 0.7908, 1.0000, 0.5833, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: blockScroll, show, displayDirective, placement, contentClass, contentStyle, nativeScrollbar, scrollbarProps, trapFocus, autoFocus, showMask, maxWidth, maxHeight, minWidth, minHeight, resizable, onClickoutside, onAfterLeave, onAfterEnter, onEsc. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 152.0 KB of code from outside its repository, most of it from lodash-es, @juggle/resize-observer, seemly. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 59777 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'displayDirective', 'placement', 'showMask', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Input count.** The component takes 20 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: show, displayDirective, placement, contentStyle, scrollbarProps, showMask, onClickoutside, onAfterLeave, onAfterEnter, onEsc. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._
- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 26. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 333 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `DrawerBodyWrapper.tsx:252`: The `autoFocus` attribute is found here, which can cause usability issues for sighted and non-sighted users.

### Impact

```mermaid
flowchart LR
  p0["NScrollbar"] --> c["DrawerBodyWrapper"]
  p1["VFocusTrap"] --> c
  c --> u0["Drawer"]
```

**Components built on DrawerBodyWrapper**

- [Drawer](naive-ui-drawer.md)

## Similarity

```mermaid
quadrantChart
    title DrawerBodyWrapper
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DrawerBodyWrapper: [0.93, 0.50] radius: 8, color: #1a7f37
    Drawer: [0.54, 0.58]
    Dialog: [0.44, 0.74]
    Content: [0.43, 0.64]
    Panel: [0.43, 0.69]
    PurePanel: [0.43, 0.75]
    NDialogEnvironment: [0.34, 0.48]
    NDialogProvider: [0.34, 0.55]
    ModalSample: [0.31, 0.40]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Drawer](naive-ui-drawer.md) | naive-ui | Vue | 65.7 | Both are dialogs. Both can scroll, react to focus and react to hover, and have a dialog that can hold focus until dismissed. | Only Drawer can appear elsewhere on the page. |
| [Dialog](../rhodist-pilot-known-components/fixture-feature-react-composition-dialog.md) | @fixture/feature-react-composition | React | 75.1 | Both are dialogs. Both can be pressed, have a dialog that can hold focus until dismissed, and have room for content in a dialog. | Only this one can scroll, react to focus and react to hover. |
| [Content](../react-component-dialog/rc-component-dialog-content.md) | @rc-component/dialog | React | 69.3 | Both are dialogs. Both can react to focus, take focus and be pressed, and have a dialog that can hold focus until dismissed. | Only this one can scroll, react to hover and be hidden. Only Content has a dialog that can carry a label, and has a button that can carry a label and be disabled. |
| [Panel](../react-component-dialog/rc-component-dialog-panel.md) | @rc-component/dialog | React | 72.7 | Both are dialogs. Both can react to focus, take focus and be pressed, and have a dialog that can hold focus until dismissed. | Only this one can scroll, react to hover and be hidden. Only Panel has a dialog that can carry a label, and has a button that can carry a label and be disabled. |
| [PurePanel](../rhodist-pilot-ant-design/antd-components-modal-purepanel-purepanel.md) | antd | React | 76.1 | Both are dialogs. Both can react to focus, take focus and be pressed, and have a dialog that can hold focus until dismissed. | Only this one can scroll, react to hover and be hidden. Only PurePanel has a dialog that can carry a label, and has a button that can carry a label and be disabled. |
| [NDialogEnvironment](naive-ui-ndialogenvironment.md) | naive-ui | Vue | 59.6 | Both are dialogs. Both can scroll, react to focus, react to hover and be hidden. | Only this one has a dialog that can hold focus until dismissed. Only NDialogEnvironment can work in a form, has a button that can respond to keys, and has text that can be disabled. |
| [NDialogProvider](naive-ui-ndialogprovider.md) | naive-ui | Vue | 63.9 | Both are dialogs. Both can scroll, react to focus, react to hover and be hidden. | Only this one has a dialog that can hold focus until dismissed. Only NDialogProvider can work in a form, has a button that can respond to keys, and has text that can be disabled. |
| [ModalSample](../rhodist-pilot-spark-android/spark-catalog-modalsample.md) | spark-catalog | Jetpack Compose | 54.8 | Both are dialogs. Both can scroll, react to focus and be pressed, and have room for content in a dialog. | Only this one can react to hover and be hidden, and has a dialog that can hold focus until dismissed. Only ModalSample has a text field that can change a value and hold a value, and has an image that can show an image or media. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
