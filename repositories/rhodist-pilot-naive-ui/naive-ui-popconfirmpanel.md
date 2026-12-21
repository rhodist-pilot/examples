---
name: PopconfirmPanel
repository: rhodist-pilot/naive-ui
source: src/popconfirm/src/PopconfirmPanel.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 61.39
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - required input defaults
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# PopconfirmPanel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PopconfirmPanel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["PopconfirmPanel"]{1.0000, 0.6222, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.2222, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: positiveText, negativeText, showIcon, onPositiveClick, onNegativeClick. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'onPositiveClick', 'onNegativeClick', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 77236 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 125.1 KB of code from outside its repository, most of it from lodash-es, seemly, date-fns. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 12787 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: positiveText, negativeText, onPositiveClick, onNegativeClick. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["NBaseIcon"] --> c["PopconfirmPanel"]
  p1["NButton"] --> c
  p2["WarningIcon"] --> c
  c --> u0["Popconfirm"]
```

**Components built on PopconfirmPanel**

- [Popconfirm](naive-ui-popconfirm.md)

## Similarity

```mermaid
quadrantChart
    title PopconfirmPanel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PopconfirmPanel: [0.93, 0.50] radius: 8, color: #1a7f37
    Popconfirm: [0.65, 0.52]
    TabsButton: [0.63, 0.58]
    NDialog: [0.61, 0.65]
    Calendar: [0.58, 0.56]
    Tabs: [0.54, 0.43]
    NButton: [0.53, 0.65]
    XButton: [0.53, 0.65]
    TransferHeader: [0.52, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Popconfirm](naive-ui-popconfirm.md) | naive-ui | Vue | 62.8 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only Popconfirm can appear elsewhere on the page. Not found in either: what it is for. |
| [TabsButton](naive-ui-tabsbutton.md) | naive-ui | Vue | 66.4 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one has text and room for content. Only TabsButton has an icon in text. Not found in this one: what it is for. |
| [NDialog](naive-ui-ndialog.md) | naive-ui | Vue | 70.2 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one has a button, text and room for content. Only NDialog has text in a dialog, a button in a dialog and room for content in a dialog. Not found in this one: what it is for. |
| [Calendar](naive-ui-calendar.md) | naive-ui | Vue | 65.1 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only Calendar has a button in a group, a group and an icon in text. Not found in either: what it is for. |
| [Tabs](naive-ui-tabs.md) | naive-ui | Vue | 57.1 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only Tabs can scroll and react to hover, and has an icon in text. Not found in either: what it is for. |
| [NButton](naive-ui-nbutton.md) | naive-ui | Vue | 70.3 | Both can work in a form, and have a button that can react to focus, respond to keys and take focus. | Only this one has text that can be disabled, carry a label and be pressed. Not found in this one: what it is for. |
| [XButton](naive-ui-xbutton.md) | naive-ui | Vue | 70.3 | Both can work in a form, and have a button that can react to focus, respond to keys and take focus. | Only this one has text that can be disabled, carry a label and be pressed. Not found in this one: what it is for. |
| [TransferHeader](naive-ui-src-transfer-src-transferheader-transferheader.md) | naive-ui | Vue | 64.9 | Both can work in a form, and have a button that can react to focus, respond to keys and take focus. | Only this one has text that can be disabled, carry a label and be pressed. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
