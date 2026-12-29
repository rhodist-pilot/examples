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
rhodist version: source-104857db1256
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

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: colon, htmlFor, label, labelAlign, labelCol, requiredMark, tooltip, vertical. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 122.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 19.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 460.5 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: label (slot). Rename them to match. _Effort: large._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 23 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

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
    ComboboxPopup: [0.39, 0.51]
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
| [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) | @base-ui/react | React | 70.2 | Both can appear only sometimes, and have text that can take focus, carry a label and show content. | Only this one has room for content in text. Only ComboboxPopup can react to focus, and has text that can be pressed. Not found in either: what it is for. |
| [CartBadge](../rhodist-pilot-acme-storefront/acme-storefront-cartbadge.md) | @acme/storefront | Vue | 65.1 | Both can appear only sometimes, have text that can carry a label and show content, and have room for content in text. | Only this one has text that can take focus. Only CartBadge has text that can be hidden. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
