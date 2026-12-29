---
name: RefDrawerPopup
repository: react-component/drawer
source: es/DrawerPopup.js
framework: React
written or installed: installed
author: 155259966@qq.com
score: 57.88
findings:
  - component description
  - controlled uncontrolled support
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - keyboard operability
  - null tolerance
  - semantic elements
  - simple functions
  - translatable text
  - tree shakability
very similar components: none
component version: 1.4.4
contract version: 0.1.0
rhodist version: source-104857db1256
---

# RefDrawerPopup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RefDrawerPopup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["RefDrawerPopup"]{0.3333, 1.0000, 0.6023, 0.0429, 0.5952, 0.7500, 1.0000, 0.0000, 0.1538, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, open, inline, push, forceRender, keyboard, autoFocus, focusTrap, rootClassName, rootStyle, zIndex, placement, id, className, style, children, width, height, mask, maskClosable, maskClassName, maskStyle, motion, maskMotion, afterOpenChange, onClose, classNames, styles, drawerRender, resizable, onMouseEnter, onMouseOver, onMouseLeave, onClick, onKeyDown, onKeyUp, onFocus. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 33 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 67.4 KB of code from outside its repository, mostly from @rc-component/util, @rc-component/motion, react-is. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input count.** The component takes 40 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: afterOpenChange (event), drawerRender (slot). Rename them to match. _Effort: large._

#### Code Quality

- **Complexity.** One function has 32 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `DrawerPopup.js:1`: '\_extends' is a function.
  - `DrawerPopup.js:94`: React Hook useEffect has a missing dependency: 'parentContext'
  - `DrawerPopup.js:102`: React Hook useEffect has a missing dependency: 'parentContext'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CSSMotion"] --> c["RefDrawerPopup"]
  p1["DrawerContext.Provider"] --> c
```

## Similarity

```mermaid
quadrantChart
    title RefDrawerPopup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RefDrawerPopup: [0.93, 0.50] radius: 8, color: #1a7f37
    NzAlert: [0.26, 0.91]
    ComboboxClear: [0.25, 0.97]
    NzModalContainer: [0.25, 0.80]
    Combobox.ClearButton: [0.24, 0.89]
    InputGroup.ClearButton: [0.24, 0.91]
    TextareaGroup.ClearButton: [0.24, 0.78]
    NzPageHeader: [0.23, 0.69]
    AccountBookFilled: [0.23, 0.71]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzAlert](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzalert.md) | ng-zorro-antd | Angular | 82.3 | Both can take focus, be pressed, appear only sometimes and show content. | Only NzAlert has text that can show content. Not found in either: what it is for. |
| [ComboboxClear](../mui-base-ui/base-ui-react-comboboxclear.md) | @base-ui/react | React | 89.5 | Both can take focus, be pressed, appear only sometimes and show content. | Only ComboboxClear has a button that can show content. Not found in this one: what it is for. |
| [NzModalContainer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmodalcontainer.md) | ng-zorro-antd | Angular | 76.1 | Both can take focus, be pressed, appear only sometimes and show content. | Only NzModalContainer can appear elsewhere on the page. Not found in this one: what it is for. |
| [Combobox.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-combobox-clearbutton.md) | @spark-ui/components | React | 81.4 | Both can take focus, be pressed, appear only sometimes and show content. | Only Combobox.ClearButton has text that can show content, and has an icon that can show content and draw a picture. Not found in this one: what it is for. |
| [InputGroup.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-inputgroup-clearbutton.md) | @spark-ui/components | React | 82.4 | Both can take focus, be pressed, appear only sometimes and show content. | Only InputGroup.ClearButton has text that can show content, and has an icon that can show content and draw a picture. Not found in this one: what it is for. |
| [TextareaGroup.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-textareagroup-clearbutton.md) | @spark-ui/components | React | 74.7 | Both can take focus, be pressed, appear only sometimes and show content. | Only TextareaGroup.ClearButton has text that can show content, and has an icon that can show content and draw a picture. Not found in this one: what it is for. |
| [NzPageHeader](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzpageheader.md) | ng-zorro-antd | Angular | 69.5 | Both can take focus, be pressed, appear only sometimes and show content. | Only NzPageHeader has text that can show content. Not found in either: what it is for. |
| [AccountBookFilled](../ant-design-ant-design-icons/ant-design-icons-accountbookfilled.md) | @ant-design/icons | React | 70.7 | Both can take focus, be pressed, appear only sometimes and show content. | Only AccountBookFilled has an image that can carry a label. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
