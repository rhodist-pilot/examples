---
name: Content
repository: react-component/dialog
source: es/Dialog/Content/index.js
framework: React
written or installed: installed
author: yiminghe@gmail.com
score: 69.33
findings:
  - component description
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - tree shakability
very similar components:
  - Panel
  - PurePanel
component version: 1.10.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Content

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Content
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["Content"]{1.0000, 0.6548, 0.0233, 0.5952, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 45 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: motionName, ariaId, onVisibleChanged, prefixCls, onMouseDown, onMouseUp, holderRef, className, keyboard, style, rootStyle, mask, children, afterClose, afterOpenChange, onClose, closable, maskClosable, visible, destroyOnHidden, mousePosition, title, footer, transitionName, maskTransitionName, animation, maskAnimation, wrapStyle, bodyStyle, maskStyle, wrapClassName, width, height, zIndex, bodyProps, maskProps, rootClassName, classNames, styles, wrapProps, getContainer, closeIcon, modalRender, forceRender, focusTriggerAfterClose, focusTrap, panelRef. _Effort: small._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 67.4 KB of code from outside its repository, most of it from @rc-component/util, @rc-component/motion, react-is. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 49 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: afterOpenChange (event), title (slot), footer (slot), closeIcon (slot), modalRender (slot). _Effort: large._

#### Code Quality

- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `index.js:1`: '\_extends' is a function.

### Impact

```mermaid
flowchart LR
  p0["CSSMotion"] --> c["Content"]
  p1["Panel"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Content
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Content: [0.93, 0.50] radius: 8, color: #1a7f37
    Panel: [0.91, 0.56]
    PurePanel: [0.91, 0.61]
    NzModalConfirmContainer: [0.45, 0.69]
    Dialog · fixture/feature-react-composition: [0.43, 0.60]
    DrawerBodyWrapper: [0.43, 0.36]
    Drawer: [0.42, 0.44]
    NzModalContainer: [0.38, 0.61]
    Dialog · acme/react: [0.37, 0.70]
```

The most similar is Panel. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Panel](rc-component-dialog-panel.md) | @rc-component/dialog | React | 72.7 | Both are dialogs. Both have a dialog that can react to focus, take focus, be pressed and hold focus until dismissed. | — |
| [PurePanel](../rhodist-pilot-ant-design/antd-components-modal-purepanel-purepanel.md) | antd | React | 76.1 | Both are dialogs. Both have a dialog that can react to focus, take focus, be pressed and hold focus until dismissed. | — |
| [NzModalConfirmContainer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmodalconfirmcontainer.md) | ng-zorro-antd | Angular | 80.5 | Both are dialogs. Both have a dialog that can take focus and be pressed, and have a button that can be disabled and show content. | Only this one has a dialog that can react to focus, hold focus until dismissed and carry a label. Only NzModalConfirmContainer can appear elsewhere on the page, has text that can show content, and has text in a document. |
| [Dialog · @fixture/feature-react-composition](../rhodist-pilot-known-components/fixture-feature-react-composition-dialog.md) | @fixture/feature-react-composition | React | 75.1 | Both are dialogs. Both have a dialog that can hold focus until dismissed, have a button that can show content and be pressed, and have a button in a dialog. | Only this one has a dialog that can react to focus, take focus and be pressed. Only Dialog · @fixture/feature-react-composition has a heading that can show content, and has a heading in a dialog and room for content in a button. |
| [DrawerBodyWrapper](../rhodist-pilot-naive-ui/naive-ui-drawerbodywrapper.md) | naive-ui | Vue | 61.0 | Both are dialogs. Both can react to focus, take focus and be pressed, and have a dialog that can hold focus until dismissed. | Only this one has a dialog that can carry a label, and has a button that can carry a label and be disabled. Only DrawerBodyWrapper can scroll, react to hover and be hidden. |
| [Drawer](../rhodist-pilot-naive-ui/naive-ui-drawer.md) | naive-ui | Vue | 65.7 | Both are dialogs. Both can react to focus, take focus and be pressed, and have a dialog that can hold focus until dismissed. | Only this one has a dialog that can carry a label, and has a button that can carry a label and be disabled. Only Drawer can scroll, react to hover and appear elsewhere on the page. |
| [NzModalContainer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmodalcontainer.md) | ng-zorro-antd | Angular | 76.1 | Both are dialogs. Both have a dialog that can take focus and be pressed, and have a button that can be pressed. | Only this one has a dialog that can react to focus, hold focus until dismissed and carry a label. Only NzModalContainer can appear elsewhere on the page, and has a button in a document and a document in a dialog. |
| [Dialog · @acme/react](../rhodist-pilot-acme-design-system/acme-react-dialog.md) | @acme/react | React | 81.1 | Both are dialogs. Both have a dialog that can carry a label, have a button that can be disabled and be pressed, and have a button in a dialog. | Only this one has a dialog that can react to focus, take focus and be pressed. Only Dialog · @acme/react has a dialog that can respond to keys, has a button that can show that it is busy, and has a heading that can show content. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
