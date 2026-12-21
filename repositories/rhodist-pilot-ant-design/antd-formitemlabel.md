---
name: FormItemLabel
repository: rhodist-pilot/ant-design
source: components/form/FormItemLabel.tsx
framework: React
written or installed: written
owner: none
score: 69.6
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
  - style overrides
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# FormItemLabel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FormItemLabel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["FormItemLabel"]{1.0000, 0.5714, 0.2143, 0.9200, 0.5000, 0.7542, 1.0000, 0.0000, 0.2500, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: colon, htmlFor, label, labelAlign, labelCol, requiredMark, tooltip, vertical. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 122053 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 19049 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 460.5 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: label (slot). _Effort: large._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 23. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: overflow, boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Col"] --> c["FormItemLabel"]
  p1["QuestionCircleOutlined"] --> c
  p2["Tooltip"] --> c
  c --> u0["ItemHolder"]
```

**Components built on FormItemLabel**

- [ItemHolder](antd-itemholder.md)

## Similarity

```mermaid
quadrantChart
    title FormItemLabel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FormItemLabel: [0.93, 0.50] radius: 8, color: #1a7f37
    Form.Item: [0.68, 0.35]
    ItemHolder: [0.68, 0.35]
    Badge: [0.47, 0.66]
    ComboboxInternalDismissButton: [0.46, 0.70]
    PriceTag: [0.43, 0.54]
    ScrollNumber: [0.43, 0.59]
    ComboboxPopup: [0.39, 0.49]
    CartBadge: [0.35, 0.43]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Form.Item](antd-form-item.md) | antd | React | 60.9 | Both can appear only sometimes, and have text that can take focus, carry a label and show content. | Only Form.Item has room for content. Not found in either: what it is for. |
| [ItemHolder](antd-itemholder.md) | antd | React | 60.5 | Both can appear only sometimes, and have text that can take focus, carry a label and show content. | Only ItemHolder has room for content. Not found in either: what it is for. |
| [Badge](antd-badge.md) | antd | React | 79.1 | Both can appear only sometimes, and have text that can carry a label and show content. | Only this one has text that can take focus. Not found in this one: what it is for. |
| [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) | @base-ui/react | React | 81.8 | Both have text that can take focus, carry a label and show content. | Only this one can appear only sometimes, and has room for content in text. Only ComboboxInternalDismissButton has text that can be pressed. Not found in this one: what it is for. |
| [PriceTag](../rhodist-pilot-known-components/fixture-installed-storefront-pricetag.md) | @fixture/installed-storefront | React | 72.3 | Both can appear only sometimes, and have text that can carry a label and show content. | Only this one has text that can take focus, and has room for content in text. Not found in this one: what it is for. |
| [ScrollNumber](antd-scrollnumber.md) | antd | React | 75.1 | Both can appear only sometimes, and have text that can carry a label and show content. | Only this one has text that can take focus, and has room for content in text. Not found in this one: what it is for. |
| [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) | @base-ui/react | React | 69.2 | Both can appear only sometimes, and have text that can take focus, carry a label and show content. | Only this one has room for content in text. Only ComboboxPopup can react to focus, and has text that can be pressed. Not found in either: what it is for. |
| [CartBadge](../rhodist-pilot-acme-storefront/acme-storefront-cartbadge.md) | @acme/storefront | Vue | 65.1 | Both can appear only sometimes, have text that can carry a label and show content, and have room for content in text. | Only this one has text that can take focus. Only CartBadge has text that can be hidden. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
