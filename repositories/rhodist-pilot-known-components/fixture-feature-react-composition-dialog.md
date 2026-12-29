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
rhodist version: source-104857db1256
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Design Token Compliance

- **Token fallbacks.** The styles have 7 design token references with no fallback, so a renamed or removed token could show the wrong style. Add a fallback value for each one, or use references the build checks. _Effort: small._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Documentation

- **Usage examples.** The documentation has only 2 usage examples. Add examples of common uses. _Effort: small._
- **Input documentation.** Undocumented inputs: children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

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
