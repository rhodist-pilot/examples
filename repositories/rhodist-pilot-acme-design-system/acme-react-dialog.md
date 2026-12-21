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
rhodist version: source-42e1f44fabbe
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

- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Design Token Compliance

- **Token resolution safety.** 10 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. _Effort: small._
- **Border tokens.** Replace hardcoded border properties with border tokens. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 0.4 KB of code from outside its repository, most of it from clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
    WaDialog: [0.42, 0.38]
    WaDrawer: [0.42, 0.38]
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
| [WaDialog](../rhodist-pilot-webawesome/awesome-me-webawesome-wadialog.md) | @awesome.me/webawesome | Lit | 73.7 | Both are dialogs. Both can be hidden and be pressed, have a dialog that can carry a label, and have a heading that can show content. | Only this one has a dialog that can respond to keys, has a button that can show that it is busy, and has text that can be hidden. Only WaDialog has a dialog that can be pressed, and has room for content in a heading. |
| [WaDrawer](../rhodist-pilot-webawesome/awesome-me-webawesome-wadrawer.md) | @awesome.me/webawesome | Lit | 73.8 | Both are dialogs. Both can be hidden and be pressed, have a dialog that can carry a label, and have a heading that can show content. | Only this one has a dialog that can respond to keys, has a button that can show that it is busy, and has text that can be hidden. Only WaDrawer has a dialog that can be pressed, and has room for content in a heading. |
| [NDialog](../rhodist-pilot-naive-ui/naive-ui-ndialog.md) | naive-ui | Vue | 70.2 | Both are dialogs. Both can respond to keys, have text that can be hidden, and have a button that can be disabled and be pressed. | Only this one has a dialog that can respond to keys and carry a label, and has a button that can show that it is busy. Only NDialog has a button that can react to focus and respond to keys, and has text that can be disabled. |
| [NDialogEnvironment](../rhodist-pilot-naive-ui/naive-ui-ndialogenvironment.md) | naive-ui | Vue | 59.6 | Both are dialogs. Both can respond to keys, have a heading that can show content, have text that can be hidden, and have a button that can be disabled. | Only this one has a dialog that can respond to keys and carry a label, and has a button that can show that it is busy. Only NDialogEnvironment has a button that can react to focus and respond to keys, and has text that can be disabled. |
| [NDialogProvider](../rhodist-pilot-naive-ui/naive-ui-ndialogprovider.md) | naive-ui | Vue | 63.9 | Both are dialogs. Both can respond to keys, have a heading that can show content, have text that can be hidden, and have a button that can be disabled. | Only this one has a dialog that can respond to keys and carry a label, and has a button that can show that it is busy. Only NDialogProvider has a button that can react to focus and respond to keys, and has text that can be disabled. |
| [Button](acme-react-button.md) | @acme/react | React | 93.3 | Both have a button that can show that it is busy, be disabled and be pressed, and have text that can be hidden. | This one is a dialog and Button is a button. Only this one has a dialog that can respond to keys and carry a label, and has a heading that can show content. |
| [Content](../react-component-dialog/rc-component-dialog-content.md) | @rc-component/dialog | React | 69.3 | Both are dialogs. Both have a dialog that can carry a label, have a button that can be disabled and be pressed, and have a button in a dialog. | Only this one has a dialog that can respond to keys, has a button that can show that it is busy, and has a heading that can show content. Only Content has a dialog that can react to focus, take focus and be pressed. |
| [Panel](../react-component-dialog/rc-component-dialog-panel.md) | @rc-component/dialog | React | 72.7 | Both are dialogs. Both have a dialog that can carry a label, have a button that can be disabled and be pressed, and have a button in a dialog. | Only this one has a dialog that can respond to keys, has a button that can show that it is busy, and has a heading that can show content. Only Panel has a dialog that can react to focus, take focus and be pressed. |
