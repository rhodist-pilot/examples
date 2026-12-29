---
name: PurePanel
repository: rhodist-pilot/ant-design
source: components/modal/PurePanel.tsx
framework: React
written or installed: written
owner: none
score: 76.06
findings:
  - component description
  - edge case coverage
  - element access
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - usage examples
  - usage guidance
very similar components:
  - Content
  - Panel
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# PurePanel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PurePanel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["PurePanel"]{1.0000, 0.6500, 0.2143, 0.8400, 0.5000, 1.0000, 1.0000, 0.1818, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 9 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, style, classNames, styles, type, footer, className, closeIcon, closable, title, children. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 213.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 25.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 484.0 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Panel"] --> c["PurePanel"]
```

## Similarity

```mermaid
quadrantChart
    title PurePanel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PurePanel: [0.93, 0.50] radius: 8, color: #1a7f37
    Content: [0.91, 0.39]
    Panel: [0.91, 0.44]
    NzModalConfirmContainer: [0.45, 0.57]
    Dialog · fixture/feature-react-composition: [0.43, 0.48]
    DrawerBodyWrapper: [0.43, 0.25]
    Drawer: [0.42, 0.33]
    NzModalContainer: [0.38, 0.50]
    Dialog · acme/react: [0.37, 0.58]
```

The most similar is Content. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Content](../react-component-dialog/rc-component-dialog-content.md) | @rc-component/dialog | React | 69.3 | Both are dialogs. Both have a dialog that can react to focus, take focus, be pressed and hold focus until dismissed. | — |
| [Panel](../react-component-dialog/rc-component-dialog-panel.md) | @rc-component/dialog | React | 72.7 | Both are dialogs. Both have a dialog that can react to focus, take focus, be pressed and hold focus until dismissed. | — |
| [NzModalConfirmContainer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmodalconfirmcontainer.md) | ng-zorro-antd | Angular | 80.5 | Both are dialogs. Both have a dialog that can take focus and be pressed, and have a button that can be disabled and show content. | Only this one has a dialog that can react to focus, hold focus until dismissed and carry a label. Only NzModalConfirmContainer can appear elsewhere on the page, has text that can show content, and has text in a document. |
| [Dialog · @fixture/feature-react-composition](../rhodist-pilot-known-components/fixture-feature-react-composition-dialog.md) | @fixture/feature-react-composition | React | 75.1 | Both are dialogs. Both have a dialog that can hold focus until dismissed, have a button that can show content and be pressed, and have a button in a dialog. | Only this one has a dialog that can react to focus, take focus and be pressed. Only Dialog · @fixture/feature-react-composition has a heading that can show content, and has a heading in a dialog and room for content in a button. |
| [DrawerBodyWrapper](../rhodist-pilot-naive-ui/naive-ui-drawerbodywrapper.md) | naive-ui | Vue | 61.0 | Both are dialogs. Both can react to focus, take focus and be pressed, and have a dialog that can hold focus until dismissed. | Only this one has a dialog that can carry a label, and has a button that can carry a label and be disabled. Only DrawerBodyWrapper can scroll, react to hover and be hidden. |
| [Drawer](../rhodist-pilot-naive-ui/naive-ui-drawer.md) | naive-ui | Vue | 65.7 | Both are dialogs. Both can react to focus, take focus and be pressed, and have a dialog that can hold focus until dismissed. | Only this one has a dialog that can carry a label, and has a button that can carry a label and be disabled. Only Drawer can scroll, react to hover and appear elsewhere on the page. |
| [NzModalContainer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmodalcontainer.md) | ng-zorro-antd | Angular | 76.1 | Both are dialogs. Both have a dialog that can take focus and be pressed, and have a button that can be pressed. | Only this one has a dialog that can react to focus, hold focus until dismissed and carry a label. Only NzModalContainer can appear elsewhere on the page, and has a button in a document and a document in a dialog. |
| [Dialog · @acme/react](../rhodist-pilot-acme-design-system/acme-react-dialog.md) | @acme/react | React | 81.1 | Both are dialogs. Both have a dialog that can carry a label, have a button that can be disabled and be pressed, and have a button in a dialog. | Only this one has a dialog that can react to focus, take focus and be pressed. Only Dialog · @acme/react has a dialog that can respond to keys, has a button that can show that it is busy, and has a heading that can show content. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
