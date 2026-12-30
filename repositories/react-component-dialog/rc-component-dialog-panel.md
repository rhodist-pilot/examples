---
name: Panel
repository: react-component/dialog
source: es/Dialog/Content/Panel.js
framework: React
written or installed: installed
author: yiminghe@gmail.com
score: 72.66
findings:
  - component description
  - few inputs
  - few runtime dependencies
  - focus management
  - input defaults
  - input documentation
  - input naming
  - labels from page
  - null tolerance
  - semantic elements
  - simple functions
  - tree shakability
very similar components:
  - Content
  - PurePanel
component version: 1.10.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Panel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Panel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Panel"]{0.8000, 1.0000, 0.6494, 0.0243, 0.5952, 0.9250, 1.0000, 1.0000, 0.1304, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, ariaId, onMouseDown, onMouseUp, holderRef, className, keyboard, style, rootStyle, mask, children, afterClose, afterOpenChange, onClose, closable, maskClosable, visible, destroyOnHidden, mousePosition, title, footer, transitionName, maskTransitionName, animation, maskAnimation, wrapStyle, bodyStyle, maskStyle, wrapClassName, width, height, zIndex, bodyProps, maskProps, rootClassName, classNames, styles, wrapProps, getContainer, closeIcon, modalRender, forceRender, focusTriggerAfterClose, focusTrap, panelRef. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 40 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 28.2 KB of code from outside its repository, mostly from @rc-component/util, is-mobile, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 47 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: afterOpenChange (event), title (slot), footer (slot), closeIcon (slot), modalRender (slot). Rename them to match. _Effort: large._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._
- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 16 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `Panel.js:1`: '\_extends' is a function.

### Impact

```mermaid
flowchart LR
  p0["MemoChildren"] --> c["Panel"]
  c --> u0["Content"]
  c --> u1["PurePanel"]
```

**Components built on Panel**

- [Content](rc-component-dialog-content.md)
- [PurePanel](../rhodist-pilot-ant-design/antd-components-modal-purepanel-purepanel.md)

## Similarity

```mermaid
quadrantChart
    title Panel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Panel: [0.93, 0.50] radius: 8, color: #1a7f37
    Content: [0.91, 0.44]
    PurePanel: [0.91, 0.56]
    NzModalConfirmContainer: [0.45, 0.63]
    Dialog · fixture/feature-react-composition: [0.43, 0.54]
    DrawerBodyWrapper: [0.43, 0.31]
    Drawer: [0.42, 0.38]
    NzModalContainer: [0.38, 0.56]
    Dialog · acme/react: [0.37, 0.64]
```

The most similar is Content. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Content](rc-component-dialog-content.md) | @rc-component/dialog | React | 69.3 | Both are dialogs. Both have a dialog that can react to focus, take focus, be pressed and hold focus until dismissed. | — |
| [PurePanel](../rhodist-pilot-ant-design/antd-components-modal-purepanel-purepanel.md) | antd | React | 76.1 | Both are dialogs. Both have a dialog that can react to focus, take focus, be pressed and hold focus until dismissed. | — |
| [NzModalConfirmContainer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmodalconfirmcontainer.md) | ng-zorro-antd | Angular | 80.5 | Both are dialogs. Both have a dialog that can take focus and be pressed, and have a button that can be disabled and show content. | Only this one has a dialog that can react to focus, hold focus until dismissed and carry a label. Only NzModalConfirmContainer can appear elsewhere on the page, has text that can show content, and has text in a document. |
| [Dialog · @fixture/feature-react-composition](../rhodist-pilot-known-components/fixture-feature-react-composition-dialog.md) | @fixture/feature-react-composition | React | 75.1 | Both are dialogs. Both have a dialog that can hold focus until dismissed, have a button that can show content and be pressed, and have a button in a dialog. | Only this one has a dialog that can react to focus, take focus and be pressed. Only Dialog · @fixture/feature-react-composition has a heading that can show content, and has a heading in a dialog and room for content in a button. |
| [DrawerBodyWrapper](../rhodist-pilot-naive-ui/naive-ui-drawerbodywrapper.md) | naive-ui | Vue | 61.0 | Both are dialogs. Both can react to focus, take focus and be pressed, and have a dialog that can hold focus until dismissed. | Only this one has a dialog that can carry a label, and has a button that can carry a label and be disabled. Only DrawerBodyWrapper can scroll, react to hover and be hidden. |
| [Drawer](../rhodist-pilot-naive-ui/naive-ui-drawer.md) | naive-ui | Vue | 65.7 | Both are dialogs. Both can react to focus, take focus and be pressed, and have a dialog that can hold focus until dismissed. | Only this one has a dialog that can carry a label, and has a button that can carry a label and be disabled. Only Drawer can scroll, react to hover and appear elsewhere on the page. |
| [NzModalContainer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmodalcontainer.md) | ng-zorro-antd | Angular | 76.1 | Both are dialogs. Both have a dialog that can take focus and be pressed, and have a button that can be pressed. | Only this one has a dialog that can react to focus, hold focus until dismissed and carry a label. Only NzModalContainer can appear elsewhere on the page, and has a button in a document and a document in a dialog. |
| [Dialog · @acme/react](../rhodist-pilot-acme-design-system/acme-react-dialog.md) | @acme/react | React | 81.1 | Both are dialogs. Both have a dialog that can carry a label, have a button that can be disabled and be pressed, and have a button in a dialog. | Only this one has a dialog that can react to focus, take focus and be pressed. Only Dialog · @acme/react has a dialog that can respond to keys, has a button that can show that it is busy, and has a heading that can show content. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
