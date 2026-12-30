---
name: CopyBtn
repository: rhodist-pilot/ant-design
source: components/typography/Base/CopyBtn.tsx
framework: React
written or installed: written
owner: none
score: 68.13
findings:
  - component description
  - edge case coverage
  - element access
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# CopyBtn

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CopyBtn
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["CopyBtn"]{1.0000, 1.0000, 0.5762, 0.2143, 0.0000, 0.5000, 0.9167, 1.0000, 0.3333, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: prefixCls, copied, locale, onCopy, iconOnly, loading, className, style, text, icon, tooltips, format, tabIndex. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 7 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 111.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 463.8 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 17.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: icon (slot), tooltips (slot). Rename them to match. _Effort: large._
- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["CheckOutlined"] --> c["CopyBtn"]
  p1["CopyOutlined"] --> c
  p2["LoadingOutlined"] --> c
  p3["Tooltip"] --> c
```

## Similarity

```mermaid
quadrantChart
    title CopyBtn
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CopyBtn: [0.93, 0.50] radius: 8, color: #1a7f37
    Combobox.ClearButton: [0.59, 0.72]
    InputGroup.ClearButton: [0.59, 0.74]
    TextareaGroup.ClearButton: [0.59, 0.61]
    CalendarDay: [0.57, 0.44]
    CalendarNextButton: [0.57, 0.48]
    CalendarPrevButton: [0.57, 0.48]
    CopyCodeButton: [0.53, 0.48]
    BaseInput: [0.53, 0.63]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Combobox.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-combobox-clearbutton.md) | @spark-ui/components | React | 81.4 | Both are buttons. Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has a button that can carry a label, and has room for content in text and text. Only Combobox.ClearButton has an icon that can show content, and has an icon in a button and text in a button. |
| [InputGroup.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-inputgroup-clearbutton.md) | @spark-ui/components | React | 82.4 | Both are buttons. Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has a button that can carry a label, and has room for content in text and text. Only InputGroup.ClearButton has an icon that can show content, and has an icon in a button and text in a button. |
| [TextareaGroup.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-textareagroup-clearbutton.md) | @spark-ui/components | React | 74.7 | Both are buttons. Both can appear only sometimes, have a button that can take focus and be pressed, and have text that can show content. | Only this one has a button that can carry a label, and has room for content in text and text. Only TextareaGroup.ClearButton has an icon that can show content, and has an icon in a button and text in a button. |
| [CalendarDay](../rhodist-pilot-bits-ui/bits-ui-calendarday.md) | bits-ui | Svelte | 64.8 | Both are buttons. Both can appear only sometimes, and have a button that can take focus, carry a label and be pressed. | Only this one has text that can show content, and has room for content in text. Only CalendarDay has a button that can be disabled and show content, and has room for content in a button. |
| [CalendarNextButton](../rhodist-pilot-bits-ui/bits-ui-calendarnextbutton.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both can appear only sometimes, and have a button that can take focus, carry a label and be pressed. | Only this one has text that can show content, and has room for content in text. Only CalendarNextButton has a button that can be disabled and show content, and has room for content in a button. |
| [CalendarPrevButton](../rhodist-pilot-bits-ui/bits-ui-calendarprevbutton.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both can appear only sometimes, and have a button that can take focus, carry a label and be pressed. | Only this one has text that can show content, and has room for content in text. Only CalendarPrevButton has a button that can be disabled and show content, and has room for content in a button. |
| [CopyCodeButton](../rhodist-pilot-bits-ui/docs-copycodebutton.md) | docs | Svelte | 67.1 | Both are buttons. Both can appear only sometimes, and have a button that can carry a label and be pressed. | Only this one has a button that can take focus, has text that can show content, and has room for content in text. |
| [BaseInput](../react-component-input/rc-component-input-baseinput.md) | @rc-component/input | React | 76.1 | Both have a button that can take focus, carry a label and be pressed, and have text that can show content. | Only BaseInput has a button that can show content, and has a button in text. Not found in BaseInput: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
