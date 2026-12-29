---
name: ComboboxPopup
repository: mui/base-ui
source: combobox/popup/ComboboxPopup.mjs
framework: React
written or installed: installed
author: MUI Team
score: 70.17
findings:
  - component description
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
  - semantic elements
  - simple functions
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ComboboxPopup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxPopup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ComboboxPopup"]{0.0000, 1.0000, 0.8000, 0.5714, 0.8572, 0.8417, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 16 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `ComboboxPopup.mjs:31`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxPopup.mjs:32`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxPopup.mjs:33`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 84.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 10.3 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ComboboxInternalDismissButton"] --> c["ComboboxPopup"]
  p1["FloatingFocusManager"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ComboboxPopup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComboboxPopup: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxInternalDismissButton: [0.53, 0.69]
    Form.Item: [0.39, 0.34]
    FormItemLabel: [0.39, 0.49]
    ItemHolder: [0.39, 0.34]
    RovingFocusGroupItem: [0.38, 0.43]
    ToolbarButton: [0.35, 0.60]
    NzSelectItem: [0.30, 0.46]
    Circle: [0.30, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxInternalDismissButton](base-ui-react-comboboxinternaldismissbutton.md) | @base-ui/react | React | 81.8 | Both have text that can take focus, carry a label, be pressed and show content. | Only this one can react to focus and appear only sometimes. Not found in this one: what it is for. |
| [Form.Item](../rhodist-pilot-ant-design/antd-form-item.md) | antd | React | 60.9 | Both can appear only sometimes, and have text that can take focus, carry a label and show content. | Only this one can react to focus, and has text that can be pressed. Only Form.Item has room for content in text. Not found in either: what it is for. |
| [FormItemLabel](../rhodist-pilot-ant-design/antd-formitemlabel.md) | antd | React | 69.6 | Both can appear only sometimes, and have text that can take focus, carry a label and show content. | Only this one can react to focus, and has text that can be pressed. Only FormItemLabel has room for content in text. Not found in either: what it is for. |
| [ItemHolder](../rhodist-pilot-ant-design/antd-itemholder.md) | antd | React | 60.5 | Both can appear only sometimes, and have text that can take focus, carry a label and show content. | Only this one can react to focus, and has text that can be pressed. Only ItemHolder has room for content in text. Not found in either: what it is for. |
| [RovingFocusGroupItem](../rhodist-pilot-primitives/radix-ui-react-roving-focus-rovingfocusgroupitem.md) | @radix-ui/react-roving-focus | React | 65.7 | Both can react to focus, and have text that can take focus, be pressed and show content. | Only this one has text that can carry a label. Only RovingFocusGroupItem has text that can respond to keys, and has room for content in text. Not found in either: what it is for. |
| [ToolbarButton](../rhodist-pilot-primitives/radix-ui-react-toolbar-toolbarbutton.md) | @radix-ui/react-toolbar | React | 76.3 | Both can react to focus, and have text that can take focus, be pressed and show content. | Only this one has text that can carry a label. Only ToolbarButton has text that can respond to keys, has a button that can be pressed, and has a button in text. Not found in this one: what it is for. |
| [NzSelectItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzselectitem.md) | ng-zorro-antd | Angular | 67.6 | Both can carry a label and appear only sometimes, and have text that can be pressed and show content. | Only this one can react to focus, and has text that can take focus. Not found in either: what it is for. |
| [Circle](../rhodist-pilot-naive-ui/naive-ui-circle.md) | naive-ui | Vue | 70.2 | Both can appear only sometimes, and have text that can carry a label, be pressed and show content. | Only this one can react to focus, and has text that can take focus. Only Circle has text that can be disabled and be hidden, and has an icon that can draw a picture. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
