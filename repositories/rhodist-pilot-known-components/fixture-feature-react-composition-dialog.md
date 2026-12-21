---
name: Dialog
repository: rhodist-pilot/known-components
source: feature-react-composition/src/Dialog/Dialog.tsx
framework: React
written or installed: written
owner: none
score: 75.13
findings:
  - controlled uncontrolled support
  - edge case coverage
  - few hardcoded values
  - few runtime dependencies
  - focus management
  - input documentation
  - null tolerance
  - spacing tokens
  - style overrides
  - test existence
  - text overflow handling
  - theme compatibility
  - token resolution safety
  - translatable text
  - usage examples
very similar components: none
component version: 1.0.0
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
  curve c["Dialog"]{0.9000, 0.8776, 0.8571, 0.8875, 0.0000, 0.9286, 1.0000, 1.0000, 0.5333, 0.5000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._
- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Design Token Compliance

- **Token resolution safety.** 7 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. _Effort: small._
- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. 2 found. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children. _Effort: small._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Button"] --> c["Dialog"]
  p1["DialogHeading"] --> c
  p2["Portal"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Dialog
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Dialog · fixture/feature-react-composition: [0.93, 0.50] radius: 8, color: #1a7f37
    DrawerBodyWrapper: [0.44, 0.26]
    Content: [0.43, 0.40]
    Panel: [0.43, 0.46]
    PurePanel: [0.43, 0.52]
    Drawer: [0.42, 0.34]
    Dialog · acme/react: [0.36, 0.60]
    WaDialog: [0.35, 0.48]
    WaDrawer: [0.35, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DrawerBodyWrapper](../rhodist-pilot-naive-ui/naive-ui-drawerbodywrapper.md) | naive-ui | Vue | 61.0 | Both are dialogs. Both can be pressed, have a dialog that can hold focus until dismissed, and have room for content in a dialog. | Only DrawerBodyWrapper can scroll, react to focus and react to hover. |
| [Content](../react-component-dialog/rc-component-dialog-content.md) | @rc-component/dialog | React | 69.3 | Both are dialogs. Both have a dialog that can hold focus until dismissed, have a button that can show content and be pressed, and have a button in a dialog. | Only this one has a heading that can show content, and has a heading in a dialog and room for content in a button. Only Content has a dialog that can react to focus, take focus and be pressed. |
| [Panel](../react-component-dialog/rc-component-dialog-panel.md) | @rc-component/dialog | React | 72.7 | Both are dialogs. Both have a dialog that can hold focus until dismissed, have a button that can show content and be pressed, and have a button in a dialog. | Only this one has a heading that can show content, and has a heading in a dialog and room for content in a button. Only Panel has a dialog that can react to focus, take focus and be pressed. |
| [PurePanel](../rhodist-pilot-ant-design/antd-components-modal-purepanel-purepanel.md) | antd | React | 76.1 | Both are dialogs. Both have a dialog that can hold focus until dismissed, have a button that can show content and be pressed, and have a button in a dialog. | Only this one has a heading that can show content, and has a heading in a dialog and room for content in a button. Only PurePanel has a dialog that can react to focus, take focus and be pressed. |
| [Drawer](../rhodist-pilot-naive-ui/naive-ui-drawer.md) | naive-ui | Vue | 65.7 | Both are dialogs. Both can be pressed, have a dialog that can hold focus until dismissed, and have room for content in a dialog. | Only Drawer can scroll, react to focus and react to hover. |
| [Dialog · @acme/react](../rhodist-pilot-acme-design-system/acme-react-dialog.md) | @acme/react | React | 81.1 | Both are dialogs. Both have a heading that can show content, have a button that can be pressed, and have a heading in a dialog and a button in a dialog. | Only this one has a dialog that can hold focus until dismissed, and has room for content in a button. Only Dialog · @acme/react has a dialog that can respond to keys and carry a label, and has a button that can show that it is busy. |
| [WaDialog](../rhodist-pilot-webawesome/awesome-me-webawesome-wadialog.md) | @awesome.me/webawesome | Lit | 73.7 | Both are dialogs. Both can be pressed, have a heading that can show content, and have a heading in a dialog and room for content in a dialog. | Only this one has a dialog that can hold focus until dismissed, and has a button that can show content and be pressed. Only WaDialog can be hidden, and has a dialog that can be pressed and carry a label. |
| [WaDrawer](../rhodist-pilot-webawesome/awesome-me-webawesome-wadrawer.md) | @awesome.me/webawesome | Lit | 73.8 | Both are dialogs. Both can be pressed, have a heading that can show content, and have a heading in a dialog and room for content in a dialog. | Only this one has a dialog that can hold focus until dismissed, and has a button that can show content and be pressed. Only WaDrawer can be hidden, and has a dialog that can be pressed and carry a label. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
