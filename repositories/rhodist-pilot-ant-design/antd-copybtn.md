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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, copied, locale, onCopy, iconOnly, loading, className, style, text, icon, tooltips, format, tabIndex. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 7 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 110974 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 463.8 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 17540 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: icon (slot), tooltips (slot). _Effort: large._
- **Input count.** The component takes 13 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
    CalendarDay: [0.57, 0.40]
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
| [CalendarDay](../rhodist-pilot-bits-ui/bits-ui-calendarday.md) | bits-ui | Svelte | 62.2 | Both are buttons. Both can appear only sometimes, and have a button that can take focus, carry a label and be pressed. | Only this one has text that can show content, and has room for content in text. Only CalendarDay has a button that can be disabled and show content, and has room for content in a button. |
| [CalendarNextButton](../rhodist-pilot-bits-ui/bits-ui-calendarnextbutton.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both can appear only sometimes, and have a button that can take focus, carry a label and be pressed. | Only this one has text that can show content, and has room for content in text. Only CalendarNextButton has a button that can be disabled and show content, and has room for content in a button. |
| [CalendarPrevButton](../rhodist-pilot-bits-ui/bits-ui-calendarprevbutton.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both can appear only sometimes, and have a button that can take focus, carry a label and be pressed. | Only this one has text that can show content, and has room for content in text. Only CalendarPrevButton has a button that can be disabled and show content, and has room for content in a button. |
| [CopyCodeButton](../rhodist-pilot-bits-ui/docs-copycodebutton.md) | docs | Svelte | 67.1 | Both are buttons. Both can appear only sometimes, and have a button that can carry a label and be pressed. | Only this one has a button that can take focus, has text that can show content, and has room for content in text. |
| [BaseInput](../react-component-input/rc-component-input-baseinput.md) | @rc-component/input | React | 76.1 | Both have a button that can take focus, carry a label and be pressed, and have text that can show content. | Only BaseInput has a button that can show content, and has a button in text. Not found in BaseInput: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
