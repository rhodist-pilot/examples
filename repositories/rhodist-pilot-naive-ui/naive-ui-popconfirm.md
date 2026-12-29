---
name: Popconfirm
repository: rhodist-pilot/naive-ui
source: src/popconfirm/src/Popconfirm.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 62.8
findings:
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Popconfirm

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Popconfirm
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Popconfirm"]{1.0000, 0.5972, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.2500, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: positiveText, negativeText, showIcon, trigger, positiveButtonProps, negativeButtonProps, onPositiveClick, onNegativeClick. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 154.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 268.0 KB of code from outside its repository, mostly from lodash-es, vueuc, @juggle/resize-observer. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 22.8 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: positiveText, negativeText, trigger, positiveButtonProps, negativeButtonProps, onPositiveClick, onNegativeClick. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NPopover"] --> c["Popconfirm"]
  p1["PopconfirmPanel"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Popconfirm
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Popconfirm: [0.93, 0.50] radius: 8, color: #1a7f37
    PopconfirmPanel: [0.65, 0.48]
    TabsButton: [0.60, 0.56]
    NDialog: [0.59, 0.62]
    Calendar: [0.56, 0.54]
    Tabs: [0.52, 0.40]
    NButton: [0.51, 0.63]
    XButton: [0.51, 0.63]
    Modal: [0.51, 0.53]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PopconfirmPanel](naive-ui-popconfirmpanel.md) | naive-ui | Vue | 61.4 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one can appear elsewhere on the page. Not found in either: what it is for. |
| [TabsButton](naive-ui-tabsbutton.md) | naive-ui | Vue | 66.4 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one can appear elsewhere on the page, and has text and room for content. Only TabsButton has an icon in text. Not found in this one: what it is for. |
| [NDialog](naive-ui-ndialog.md) | naive-ui | Vue | 70.2 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one can appear elsewhere on the page, and has a button and text. Only NDialog has text in a dialog, a button in a dialog and room for content in a dialog. Not found in this one: what it is for. |
| [Calendar](naive-ui-calendar.md) | naive-ui | Vue | 65.1 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one can appear elsewhere on the page. Only Calendar has a button in a group, a group and an icon in text. Not found in either: what it is for. |
| [Tabs](naive-ui-tabs.md) | naive-ui | Vue | 57.1 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one can appear elsewhere on the page. Only Tabs can scroll and react to hover, and has an icon in text. Not found in either: what it is for. |
| [NButton](naive-ui-nbutton.md) | naive-ui | Vue | 70.3 | Both can work in a form, and have a button that can react to focus, respond to keys and take focus. | Only this one has text that can be disabled, carry a label and be pressed. Not found in this one: what it is for. |
| [XButton](naive-ui-xbutton.md) | naive-ui | Vue | 70.3 | Both can work in a form, and have a button that can react to focus, respond to keys and take focus. | Only this one has text that can be disabled, carry a label and be pressed. Not found in this one: what it is for. |
| [Modal](naive-ui-modal.md) | naive-ui | Vue | 64.4 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only Modal can scroll and react to hover. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
