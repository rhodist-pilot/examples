---
name: Calendar
repository: rhodist-pilot/naive-ui
source: src/calendar/src/Calendar.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 65.14
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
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
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Calendar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Calendar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Calendar"]{1.0000, 0.6429, 0.2143, 0.0000, 0.5000, 0.9720, 1.0000, 0.8333, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: isDateDisabled, value, defaultValue, onPanelChange, onUpdate:value, onUpdateValue. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 98.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 219.1 KB of code from outside its repository, mostly from date-fns, lodash-es, seemly. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 15.3 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: isDateDisabled, defaultValue, onPanelChange, onUpdate:value, onUpdateValue. Add a type to each one. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **File size.** The component is 356 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 11 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `Calendar.tsx:21`: Identifier 'Fragment' is imported but never used.

### Impact

```mermaid
flowchart LR
  p0["ChevronLeftIcon"] --> c["Calendar"]
  p1["ChevronRightIcon"] --> c
  p2["NBaseIcon"] --> c
  p3["NButton"] --> c
  p4["NButtonGroup"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Calendar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Calendar: [0.93, 0.50] radius: 8, color: #1a7f37
    TabsButton: [0.58, 0.52]
    PopconfirmPanel: [0.58, 0.44]
    NDialog: [0.58, 0.58]
    Popconfirm: [0.56, 0.46]
    Tabs: [0.51, 0.37]
    BodyWrapper: [0.50, 0.54]
    Modal: [0.48, 0.49]
    NModalEnvironment: [0.48, 0.45]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabsButton](naive-ui-tabsbutton.md) | naive-ui | Vue | 66.4 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one has a button in a group, a group and room for content. Not found in this one: what it is for. |
| [PopconfirmPanel](naive-ui-popconfirmpanel.md) | naive-ui | Vue | 61.4 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one has a button in a group, a group and an icon in text. Not found in either: what it is for. |
| [NDialog](naive-ui-ndialog.md) | naive-ui | Vue | 70.2 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one has a button in a group, a group and an icon in text. Not found in this one: what it is for. |
| [Popconfirm](naive-ui-popconfirm.md) | naive-ui | Vue | 62.8 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one has a button in a group, a group and an icon in text. Only Popconfirm can appear elsewhere on the page. Not found in either: what it is for. |
| [Tabs](naive-ui-tabs.md) | naive-ui | Vue | 57.1 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only this one has a button in a group. Only Tabs can scroll and react to hover. Not found in either: what it is for. |
| [BodyWrapper](naive-ui-bodywrapper.md) | naive-ui | Vue | 67.5 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only BodyWrapper can scroll and react to hover. Not found in either: what it is for. |
| [Modal](naive-ui-modal.md) | naive-ui | Vue | 64.4 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only Modal can scroll, react to hover and appear elsewhere on the page. Not found in either: what it is for. |
| [NModalEnvironment](naive-ui-nmodalenvironment.md) | naive-ui | Vue | 62.2 | Both can work in a form, have a button that can react to focus and respond to keys, and have text that can be disabled. | Only NModalEnvironment can scroll, react to hover and appear elsewhere on the page. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
