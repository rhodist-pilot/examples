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
rhodist version: source-42e1f44fabbe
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

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, open, inline, push, forceRender, keyboard, autoFocus, focusTrap, rootClassName, rootStyle, zIndex, placement, id, className, style, children, width, height, mask, maskClosable, maskClassName, maskStyle, motion, maskMotion, afterOpenChange, onClose, classNames, styles, drawerRender, resizable, onMouseEnter, onMouseOver, onMouseLeave, onClick, onKeyDown, onKeyUp, onFocus. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 33 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 67.4 KB of code from outside its repository, most of it from @rc-component/util, @rc-component/motion, react-is. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input count.** The component takes 40 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: afterOpenChange (event), drawerRender (slot). _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 32. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `DrawerPopup.js:1`: '\_extends' is a function.
  - `DrawerPopup.js:94`: React Hook useEffect has a missing dependency: 'parentContext'
  - `DrawerPopup.js:102`: React Hook useEffect has a missing dependency: 'parentContext'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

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
| [ComboboxClear](../mui-base-ui/base-ui-react-comboboxclear.md) | @base-ui/react | React | 87.9 | Both can take focus, be pressed, appear only sometimes and show content. | Only ComboboxClear has a button that can show content. Not found in this one: what it is for. |
| [NzModalContainer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmodalcontainer.md) | ng-zorro-antd | Angular | 76.1 | Both can take focus, be pressed, appear only sometimes and show content. | Only NzModalContainer can appear elsewhere on the page. Not found in this one: what it is for. |
| [Combobox.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-combobox-clearbutton.md) | @spark-ui/components | React | 81.4 | Both can take focus, be pressed, appear only sometimes and show content. | Only Combobox.ClearButton has text that can show content, and has an icon that can show content and draw a picture. Not found in this one: what it is for. |
| [InputGroup.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-inputgroup-clearbutton.md) | @spark-ui/components | React | 82.4 | Both can take focus, be pressed, appear only sometimes and show content. | Only InputGroup.ClearButton has text that can show content, and has an icon that can show content and draw a picture. Not found in this one: what it is for. |
| [TextareaGroup.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-textareagroup-clearbutton.md) | @spark-ui/components | React | 74.7 | Both can take focus, be pressed, appear only sometimes and show content. | Only TextareaGroup.ClearButton has text that can show content, and has an icon that can show content and draw a picture. Not found in this one: what it is for. |
| [NzPageHeader](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzpageheader.md) | ng-zorro-antd | Angular | 69.5 | Both can take focus, be pressed, appear only sometimes and show content. | Only NzPageHeader has text that can show content. Not found in either: what it is for. |
| [AccountBookFilled](../ant-design-ant-design-icons/ant-design-icons-accountbookfilled.md) | @ant-design/icons | React | 70.7 | Both can take focus, be pressed, appear only sometimes and show content. | Only AccountBookFilled has an image that can carry a label. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
