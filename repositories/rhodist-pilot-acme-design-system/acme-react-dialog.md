---
name: Dialog
repository: rhodist-pilot/acme-design-system
source: src/Dialog/Dialog.tsx
framework: React
written or installed: written
owner: none
score: 81.12
findings:
  - border tokens
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few hardcoded values
  - focus management
  - state coverage
  - style overrides
  - text overflow handling
  - theme compatibility
  - token resolution safety
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 2.4.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Dialog

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Dialog
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Dialog"]{0.7500, 0.8800, 0.7143, 0.5714, 0.7692, 1.0000, 1.0000, 1.0000, 0.6667, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Design Token Compliance

- **Token fallbacks.** The styles have 10 design token references with no fallback, so a renamed or removed token could show the wrong style. Add a fallback value for each one, or use references the build checks. _Effort: small._
- **Border tokens.** Some borders are hardcoded, so they won't change with the design system. Use design tokens for borders. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 0.4 KB of code from outside its repository, mostly from clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Button"] --> c["Dialog"]
```

## Similarity

```mermaid
quadrantChart
    title Dialog
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Dialog: [0.93, 0.50] radius: 8, color: #1a7f37
    WaDialog: [0.42, 0.43]
    WaDrawer: [0.42, 0.43]
    NDialog: [0.41, 0.32]
    NDialogEnvironment: [0.38, 0.14]
    NDialogProvider: [0.38, 0.21]
    Button: [0.37, 0.70]
    Content: [0.37, 0.30]
    Panel: [0.37, 0.36]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaDialog](../rhodist-pilot-webawesome/awesome-me-webawesome-wadialog.md) | @awesome.me/webawesome | Lit | 76.8 | Both are dialogs. Both can be hidden and be pressed, have a dialog that can carry a label, and have a heading that can show content. | Only this one has a dialog that can respond to keys, has a button that can show that it is busy, and has text that can be hidden. Only WaDialog has a dialog that can be pressed, and has room for content in a heading. |
| [WaDrawer](../rhodist-pilot-webawesome/awesome-me-webawesome-wadrawer.md) | @awesome.me/webawesome | Lit | 76.9 | Both are dialogs. Both can be hidden and be pressed, have a dialog that can carry a label, and have a heading that can show content. | Only this one has a dialog that can respond to keys, has a button that can show that it is busy, and has text that can be hidden. Only WaDrawer has a dialog that can be pressed, and has room for content in a heading. |
| [NDialog](../rhodist-pilot-naive-ui/naive-ui-ndialog.md) | naive-ui | Vue | 70.2 | Both are dialogs. Both can respond to keys, have text that can be hidden, and have a button that can be disabled and be pressed. | Only this one has a dialog that can respond to keys and carry a label, and has a button that can show that it is busy. Only NDialog has a button that can react to focus and respond to keys, and has text that can be disabled. |
| [NDialogEnvironment](../rhodist-pilot-naive-ui/naive-ui-ndialogenvironment.md) | naive-ui | Vue | 59.6 | Both are dialogs. Both can respond to keys, have a heading that can show content, have text that can be hidden, and have a button that can be disabled. | Only this one has a dialog that can respond to keys and carry a label, and has a button that can show that it is busy. Only NDialogEnvironment has a button that can react to focus and respond to keys, and has text that can be disabled. |
| [NDialogProvider](../rhodist-pilot-naive-ui/naive-ui-ndialogprovider.md) | naive-ui | Vue | 63.9 | Both are dialogs. Both can respond to keys, have a heading that can show content, have text that can be hidden, and have a button that can be disabled. | Only this one has a dialog that can respond to keys and carry a label, and has a button that can show that it is busy. Only NDialogProvider has a button that can react to focus and respond to keys, and has text that can be disabled. |
| [Button](acme-react-button.md) | @acme/react | React | 93.3 | Both have a button that can show that it is busy, be disabled and be pressed, and have text that can be hidden. | This one is a dialog and Button is a button. Only this one has a dialog that can respond to keys and carry a label, and has a heading that can show content. |
| [Content](../react-component-dialog/rc-component-dialog-content.md) | @rc-component/dialog | React | 69.3 | Both are dialogs. Both have a dialog that can carry a label, have a button that can be disabled and be pressed, and have a button in a dialog. | Only this one has a dialog that can respond to keys, has a button that can show that it is busy, and has a heading that can show content. Only Content has a dialog that can react to focus, take focus and be pressed. |
| [Panel](../react-component-dialog/rc-component-dialog-panel.md) | @rc-component/dialog | React | 72.7 | Both are dialogs. Both have a dialog that can carry a label, have a button that can be disabled and be pressed, and have a button in a dialog. | Only this one has a dialog that can respond to keys, has a button that can show that it is busy, and has a heading that can show content. Only Panel has a dialog that can react to focus, take focus and be pressed. |
