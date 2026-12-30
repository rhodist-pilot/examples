---
name: TabsButton
repository: rhodist-pilot/naive-ui
source: src/tabs/src/TabsButton.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 66.37
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# TabsButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabsButton
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["TabsButton"]{1.0000, 0.8095, 0.2143, 0.0000, 0.5000, 0.9625, 1.0000, 0.7143, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: type, mergedClsPrefix, vertical, disabled, rtl, theme, themeOverrides, onClick. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 70.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 101.5 KB of code from outside its repository, mostly from lodash-es, seemly, css-render. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 11.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: type, theme, themeOverrides, onClick. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 13 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ArrowLeftIcon"] --> c["TabsButton"]
  p1["ArrowRightIcon"] --> c
  p2["NBaseIcon"] --> c
  p3["NButton"] --> c
  c --> u0["Tabs"]
```

**Components built on TabsButton**

- [Tabs](naive-ui-tabs.md)

## Similarity

```mermaid
quadrantChart
    title TabsButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabsButton: [0.93, 0.50] radius: 8, color: #1a7f37
    NButton: [0.66, 0.57]
    XButton: [0.66, 0.57]
    PopconfirmPanel: [0.63, 0.42]
    Popconfirm: [0.60, 0.44]
    NDialog: [0.60, 0.56]
    Calendar: [0.58, 0.48]
    Tabs: [0.54, 0.35]
    TransferHeader: [0.50, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NButton](naive-ui-nbutton.md) | naive-ui | Vue | 70.3 | Both are buttons. Both can work in a form, and have a button that can react to focus, respond to keys and take focus. | Only this one has text that can be disabled, carry a label and be pressed. |
| [XButton](naive-ui-xbutton.md) | naive-ui | Vue | 70.3 | Both are buttons. Both can work in a form, and have a button that can react to focus, respond to keys and take focus. | Only this one has text that can be disabled, carry a label and be pressed. |
| [PopconfirmPanel](naive-ui-popconfirmpanel.md) | naive-ui | Vue | 61.4 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one has an icon in text. Only PopconfirmPanel has text and room for content. Not found in PopconfirmPanel: what it is for. |
| [Popconfirm](naive-ui-popconfirm.md) | naive-ui | Vue | 62.8 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one has an icon in text. Only Popconfirm can appear elsewhere on the page, and has text and room for content. Not found in Popconfirm: what it is for. |
| [NDialog](naive-ui-ndialog.md) | naive-ui | Vue | 70.2 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | This one is a button and NDialog is a dialog. Only this one has an icon in text. Only NDialog has text in a dialog, a button in a dialog and room for content in a dialog. |
| [Calendar](naive-ui-calendar.md) | naive-ui | Vue | 65.1 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only Calendar has a button in a group, a group and room for content. Not found in Calendar: what it is for. |
| [Tabs](naive-ui-tabs.md) | naive-ui | Vue | 57.1 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only Tabs can scroll and react to hover. Not found in Tabs: what it is for. |
| [TransferHeader](naive-ui-src-transfer-src-transferheader-transferheader.md) | naive-ui | Vue | 64.9 | Both can work in a form, and have a button that can react to focus, respond to keys and take focus. | Only this one has text that can be disabled, carry a label and be pressed. Not found in TransferHeader: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
