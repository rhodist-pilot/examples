---
name: NButton
repository: rhodist-pilot/naive-ui
source: src/button/src/Button.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 70.31
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components:
  - XButton
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NButton"]{1.0000, 1.0000, 0.7464, 0.2143, 0.0000, 0.5000, 0.6453, 1.0000, 0.8462, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: color, textColor, text, block, loading, disabled, circle, size, ghost, round, secondary, tertiary, quaternary, strong, focusable, keyboard, tag, type, dashed, renderIcon, iconPlacement, attrType, bordered, onClick, nativeFocusBehavior, spinProps. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 66.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 101.5 KB of code from outside its repository, mostly from lodash-es, seemly, css-render. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 10.4 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 108 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 677 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### API Design

- **Input count.** The component takes 26 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: size, tag, type, renderIcon, iconPlacement, attrType, onClick, spinProps. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NBaseLoading"] --> c["NButton"]
  p1["NBaseWave"] --> c
  p2["NFadeInExpandTransition"] --> c
  p3["NIconSwitchTransition"] --> c
  c --> u0["Calendar"]
  c --> u1["Date"]
  c --> u2["Daterange"]
  c --> u3["Datetime"]
  c --> u4["Datetimerange"]
  c --> u5["DynamicInput"]
  c --> u6["DynamicTags"]
  c --> u7["FilterMenu"]
  c --> u8["Month"]
  c --> u9["NDialog"]
  c --> u10["7 more"]
```

**Components built on NButton**

- [Calendar](naive-ui-calendar.md)
- [Date](naive-ui-date.md)
- [Daterange](naive-ui-daterange.md)
- [Datetime](naive-ui-datetime.md)
- [Datetimerange](naive-ui-datetimerange.md)
- [DynamicInput](naive-ui-dynamicinput.md)
- [DynamicTags](naive-ui-dynamictags.md)
- [FilterMenu](naive-ui-filtermenu.md)
- [Month](naive-ui-month.md)
- [NDialog](naive-ui-ndialog.md)

<details>
<summary>7 more</summary>

- [Panel](naive-ui-panel.md)
- [PopconfirmPanel](naive-ui-popconfirmpanel.md)
- [TabsButton](naive-ui-tabsbutton.md)
- [ThemeEditor](naive-ui-themeeditor.md)
- [Transfer](naive-ui-src-legacy-transfer-src-transfer-transfer.md)
- [TransferHeader](naive-ui-src-transfer-src-transferheader-transferheader.md)
- [UploadFile](naive-ui-uploadfile.md)

</details>

## Similarity

```mermaid
quadrantChart
    title NButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NButton: [0.93, 0.50] radius: 8, color: #1a7f37
    XButton: [0.82, 0.50]
    TabsButton: [0.66, 0.43]
    TransferHeader: [0.66, 0.41]
    PopconfirmPanel: [0.53, 0.35]
    Popconfirm: [0.51, 0.37]
    DialogClose: [0.49, 0.44]
    ToolbarButton: [0.49, 0.52]
    NDialog: [0.49, 0.50]
```

The most similar is XButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [XButton](naive-ui-xbutton.md) | naive-ui | Vue | 70.3 | Both are buttons. Both can work in a form, and have a button that can react to focus, respond to keys and take focus. | — |
| [TabsButton](naive-ui-tabsbutton.md) | naive-ui | Vue | 66.4 | Both are buttons. Both can work in a form, and have a button that can react to focus, respond to keys and take focus. | Only TabsButton has text that can be disabled, carry a label and be pressed. |
| [TransferHeader](naive-ui-src-transfer-src-transferheader-transferheader.md) | naive-ui | Vue | 64.9 | Both can work in a form, and have a button that can react to focus, respond to keys and take focus. | Not found in TransferHeader: what it is for. |
| [PopconfirmPanel](naive-ui-popconfirmpanel.md) | naive-ui | Vue | 61.4 | Both can work in a form, and have a button that can react to focus, respond to keys and take focus. | Only PopconfirmPanel has text that can be disabled, carry a label and be pressed. Not found in PopconfirmPanel: what it is for. |
| [Popconfirm](naive-ui-popconfirm.md) | naive-ui | Vue | 62.8 | Both can work in a form, and have a button that can react to focus, respond to keys and take focus. | Only Popconfirm has text that can be disabled, carry a label and be pressed. Not found in Popconfirm: what it is for. |
| [DialogClose](../rhodist-pilot-bits-ui/bits-ui-dialogclose.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can respond to keys, take focus, be disabled and be pressed. | Only this one can work in a form, has a button that can react to focus, and has text that can show content. Only DialogClose has room for content. |
| [ToolbarButton](../rhodist-pilot-bits-ui/bits-ui-toolbarbutton.md) | bits-ui | Svelte | 71.3 | Both are buttons. Both have a button that can respond to keys, take focus, be disabled and be pressed. | Only this one can work in a form, has a button that can react to focus, and has text that can show content. Only ToolbarButton has room for content. |
| [NDialog](naive-ui-ndialog.md) | naive-ui | Vue | 70.2 | Both can work in a form, and have a button that can react to focus, respond to keys and take focus. | This one is a button and NDialog is a dialog. Only NDialog has text that can be disabled, carry a label and be pressed. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
