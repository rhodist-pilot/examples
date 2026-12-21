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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: color, textColor, text, block, loading, disabled, circle, size, ghost, round, secondary, tertiary, quaternary, strong, focusable, keyboard, tag, type, dashed, renderIcon, iconPlacement, attrType, bordered, onClick, nativeFocusBehavior, spinProps. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 66128 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 101.5 KB of code from outside its repository, most of it from lodash-es, seemly, css-render. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 10382 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 108. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 677 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### API Design

- **Input count.** The component takes 26 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: size, tag, type, renderIcon, iconPlacement, attrType, onClick, spinProps. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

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
