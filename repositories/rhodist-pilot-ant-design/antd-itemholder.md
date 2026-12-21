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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 26 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, rootClassName, style, errors, warnings, meta, children, fieldId, isRequired, onSubItemMetaChange, noStyle, id, hasFeedback, validateStatus, required, hidden, initialValue, messageVariables, layout, colon, htmlFor, label, labelAlign, labelCol, tooltip, vertical, wrapperCol, extra, status, help, name. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input count.** The component takes 32 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: label (slot), extra (slot), help (slot). _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 164274 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 470.1 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 24860 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 14. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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
    FormItemLabel: [0.68, 0.65]
    Badge: [0.45, 0.81]
    ComboboxInternalDismissButton: [0.45, 0.86]
    PriceTag: [0.42, 0.70]
    ScrollNumber: [0.42, 0.74]
    ComboboxPopup: [0.39, 0.65]
    SliderThumb: [0.35, 0.60]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Form.Item](antd-form-item.md) | antd | React | 60.9 | Both can appear only sometimes, and have text that can take focus, carry a label and show content. | Not found in either: what it is for. |
| [FormItemLabel](antd-formitemlabel.md) | antd | React | 69.6 | Both can appear only sometimes, and have text that can take focus, carry a label and show content. | Only this one has room for content. Not found in either: what it is for. |
| [Badge](antd-badge.md) | antd | React | 79.1 | Both can appear only sometimes, and have text that can carry a label and show content. | Only this one has text that can take focus, and has room for content. Not found in this one: what it is for. |
| [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) | @base-ui/react | React | 81.8 | Both have text that can take focus, carry a label and show content. | Only this one can appear only sometimes, and has room for content in text. Only ComboboxInternalDismissButton has text that can be pressed. Not found in this one: what it is for. |
| [PriceTag](../rhodist-pilot-known-components/fixture-installed-storefront-pricetag.md) | @fixture/installed-storefront | React | 72.3 | Both can appear only sometimes, and have text that can carry a label and show content. | Only this one has text that can take focus, and has room for content in text and room for content. Not found in this one: what it is for. |
| [ScrollNumber](antd-scrollnumber.md) | antd | React | 75.1 | Both can appear only sometimes, and have text that can carry a label and show content. | Only this one has text that can take focus, and has room for content in text and room for content. Not found in this one: what it is for. |
| [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) | @base-ui/react | React | 69.2 | Both can appear only sometimes, and have text that can take focus, carry a label and show content. | Only this one has room for content in text. Only ComboboxPopup can react to focus, and has text that can be pressed. Not found in either: what it is for. |
| [SliderThumb](../rhodist-pilot-bits-ui/bits-ui-sliderthumb.md) | bits-ui | Svelte | 66.6 | Both can appear only sometimes, have text that can take focus and show content, and have room for content in text. | Only this one has text that can carry a label. Only SliderThumb has text that can respond to keys. Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
