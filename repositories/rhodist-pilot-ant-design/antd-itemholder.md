---
name: ItemHolder
repository: rhodist-pilot/ant-design
source: components/form/FormItem/ItemHolder.tsx
framework: React
written or installed: written
owner: none
score: 60.46
findings:
  - component description
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - simple functions
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ItemHolder

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ItemHolder
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ItemHolder"]{1.0000, 0.4857, 0.2143, 0.0000, 0.5000, 0.9500, 1.0000, 0.8000, 0.0185, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 26 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, className, rootClassName, style, errors, warnings, meta, children, fieldId, isRequired, onSubItemMetaChange, noStyle, id, hasFeedback, validateStatus, required, hidden, initialValue, messageVariables, layout, colon, htmlFor, label, labelAlign, labelCol, tooltip, vertical, wrapperCol, extra, status, help, name. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input count.** The component takes 32 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: label (slot), extra (slot), help (slot). Rename them to match. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 164.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 470.1 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 24.9 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 14 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["FormItemInput"] --> c["ItemHolder"]
  p1["FormItemLabel"] --> c
  p2["NoStyleItemContext.Provider"] --> c
  p3["Row"] --> c
  p4["StatusProvider"] --> c
  c --> u0["Form.Item"]
```

**Components built on ItemHolder**

- [Form.Item](antd-form-item.md)

## Similarity

```mermaid
quadrantChart
    title ItemHolder
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ItemHolder: [0.93, 0.50] radius: 8, color: #1a7f37
    Form.Item: [0.71, 0.51]
    FormItemLabel: [0.68, 0.71]
    Badge: [0.45, 0.81]
    ComboboxInternalDismissButton: [0.45, 0.86]
    PriceTag: [0.42, 0.70]
    ScrollNumber: [0.42, 0.74]
    ComboboxPopup: [0.39, 0.66]
    SliderThumb: [0.35, 0.60]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Form.Item](antd-form-item.md) | antd | React | 60.9 | Both can appear only sometimes, and have text that can take focus, carry a label and show content. | Not found in either: what it is for. |
| [FormItemLabel](antd-formitemlabel.md) | antd | React | 73.0 | Both can appear only sometimes, and have text that can take focus, carry a label and show content. | Only this one has room for content. Not found in either: what it is for. |
| [Badge](antd-badge.md) | antd | React | 79.1 | Both can appear only sometimes, and have text that can carry a label and show content. | Only this one has text that can take focus, and has room for content. Not found in this one: what it is for. |
| [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) | @base-ui/react | React | 81.8 | Both have text that can take focus, carry a label and show content. | Only this one can appear only sometimes, and has room for content in text. Only ComboboxInternalDismissButton has text that can be pressed. Not found in this one: what it is for. |
| [PriceTag](../rhodist-pilot-known-components/fixture-installed-storefront-pricetag.md) | @fixture/installed-storefront | React | 72.3 | Both can appear only sometimes, and have text that can carry a label and show content. | Only this one has text that can take focus, and has room for content in text and room for content. Not found in this one: what it is for. |
| [ScrollNumber](antd-scrollnumber.md) | antd | React | 75.1 | Both can appear only sometimes, and have text that can carry a label and show content. | Only this one has text that can take focus, and has room for content in text and room for content. Not found in this one: what it is for. |
| [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) | @base-ui/react | React | 70.2 | Both can appear only sometimes, and have text that can take focus, carry a label and show content. | Only this one has room for content in text. Only ComboboxPopup can react to focus, and has text that can be pressed. Not found in either: what it is for. |
| [SliderThumb](../rhodist-pilot-bits-ui/bits-ui-sliderthumb.md) | bits-ui | Svelte | 66.6 | Both can appear only sometimes, have text that can take focus and show content, and have room for content in text. | Only this one has text that can carry a label. Only SliderThumb has text that can respond to keys. Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
