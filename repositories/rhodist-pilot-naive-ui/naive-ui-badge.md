---
name: Badge
repository: rhodist-pilot/naive-ui
source: src/badge/src/Badge.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 68.19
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
rhodist version: source-42e1f44fabbe
---

# Badge

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Badge
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Badge"]{1.0000, 0.8519, 0.2143, 0.0000, 0.5000, 0.9125, 1.0000, 0.7778, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, max, dot, type, show, showZero, processing, color, offset. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 42027 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 100.5 KB of code from outside its repository, most of it from lodash-es, seemly, css-render. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 7160 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: value, type, offset. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 17. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NBaseSlotMachine"] --> c["Badge"]
  p1["NBaseWave"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Badge
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Badge · naive-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    SlotMachine: [0.38, 0.54]
    Badge · antd: [0.32, 0.68]
    CartBadge: [0.31, 0.45]
    Alert: [0.31, 0.51]
    Form.Item: [0.30, 0.38]
    ItemHolder: [0.30, 0.37]
    PriceTag: [0.29, 0.57]
    ScrollNumber: [0.29, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SlotMachine](naive-ui-slotmachine.md) | naive-ui | Vue | 70.4 | Both can appear only sometimes, and have text that can work in a form and show content. | Only this one can be hidden, has text that can carry a label, and has room for content. Not found in this one: what it is for. |
| [Badge · antd](../rhodist-pilot-ant-design/antd-badge.md) | antd | React | 79.1 | Both can appear only sometimes, and have text that can carry a label and show content. | Only this one can be hidden, has text that can work in a form, and has room for content. Not found in this one: what it is for. |
| [CartBadge](../rhodist-pilot-acme-storefront/acme-storefront-cartbadge.md) | @acme/storefront | Vue | 65.1 | Both can be hidden and appear only sometimes, and have text that can carry a label and show content. | Only this one has text that can work in a form, and has room for content. Only CartBadge has text that can be hidden. Not found in this one: what it is for. |
| [Alert](naive-ui-alert.md) | naive-ui | Vue | 68.5 | Both can work in a form and be hidden, and have text that can carry a label and show content. | Only this one has room for content in text. Only Alert has text that can be disabled, be pressed and be hidden. Not found in either: what it is for. |
| [Form.Item](../rhodist-pilot-ant-design/antd-form-item.md) | antd | React | 60.9 | Both can appear only sometimes, and have text that can carry a label and show content. | Only this one can be hidden, and has text that can work in a form. Only Form.Item has text that can take focus. Not found in either: what it is for. |
| [ItemHolder](../rhodist-pilot-ant-design/antd-itemholder.md) | antd | React | 60.5 | Both can appear only sometimes, and have text that can carry a label and show content. | Only this one can be hidden, and has text that can work in a form. Only ItemHolder has text that can take focus. Not found in either: what it is for. |
| [PriceTag](../rhodist-pilot-known-components/fixture-installed-storefront-pricetag.md) | @fixture/installed-storefront | React | 72.3 | Both can appear only sometimes, and have text that can carry a label and show content. | Only this one can be hidden, has text that can work in a form, and has room for content in text. Not found in this one: what it is for. |
| [ScrollNumber](../rhodist-pilot-ant-design/antd-scrollnumber.md) | antd | React | 75.1 | Both can appear only sometimes, and have text that can carry a label and show content. | Only this one can be hidden, has text that can work in a form, and has room for content in text. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
