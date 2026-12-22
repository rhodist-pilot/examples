---
name: Chip
repository: rhodist-pilot/known-components
source: feature-npm-peers/src/Chip/Chip.tsx
framework: React
written or installed: written
owner: none
score: 80.46
findings:
  - changelog
  - edge case coverage
  - element access
  - input defaults
  - null tolerance
  - test existence
  - translatable text
very similar components: none
component version: 1.2.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Chip

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Chip
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Chip"]{1.0000, 1.0000, 0.7500, 0.9375, 0.0000, 1.0000, 1.0000, 1.0000, 0.6667, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Internationalization

- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._

#### Dependencies

- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react-dom. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Chip
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Chip · fixture/feature-npm-peers: [0.93, 0.50] radius: 8, color: #1a7f37
    Chip · fixture/feature-vue-indirection: [0.65, 0.63]
    Tag: [0.65, 0.43]
    PaginationPage: [0.46, 0.29]
    ColorPicker: [0.44, 0.52]
    ColorTrigger: [0.43, 0.21]
    SelectDemoCustomValue: [0.43, 0.15]
    DemoCodeContainer: [0.43, 0.19]
    DemoCodeTabs: [0.43, 0.27]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Chip · @fixture/feature-vue-indirection](fixture-feature-vue-indirection-chip.md) | @fixture/feature-vue-indirection | Vue | 88.2 | Both are text. Both have a button that can carry a label and be pressed, have text that can show content, and have a button in text. | Only this one has a button that can respond to keys. |
| [Tag](fixture-feature-unshipped-demo-tag.md) | @fixture/feature-unshipped-demo | React | 76.5 | Both are text. Both have a button that can carry a label and be pressed, have text that can show content, and have a button in text. | Only this one has a button that can respond to keys. |
| [PaginationPage](../rhodist-pilot-bits-ui/bits-ui-paginationpage.md) | bits-ui | Svelte | 68.0 | Both can appear only sometimes, and have a button that can respond to keys, carry a label and be pressed. | This one is text and PaginationPage is a button. Only this one has a button in text and room for content in text. Only PaginationPage has room for content in a button and room for content. |
| [ColorPicker](../rhodist-pilot-ant-design/antd-colorpicker.md) | antd | React | 81.6 | Both have a button that can respond to keys, carry a label and be pressed, and have text that can show content. | Only this one has a button in text. Only ColorPicker has a button that can take focus and be disabled. Not found in ColorPicker: what it is for. |
| [ColorTrigger](../rhodist-pilot-ant-design/antd-colortrigger.md) | antd | React | 63.1 | Both have a button that can respond to keys, carry a label and be pressed, and have text that can show content. | Only this one has a button in text and room for content in text. Only ColorTrigger has a button that can take focus and be disabled. Not found in ColorTrigger: what it is for. |
| [SelectDemoCustomValue](../rhodist-pilot-bits-ui/docs-selectdemocustomvalue.md) | docs | Svelte | 59.5 | Both have a button that can respond to keys, carry a label and be pressed, and have text that can show content. | Only this one has a button in text and room for content in text. Only SelectDemoCustomValue has a button that can take focus and be disabled. Not found in SelectDemoCustomValue: what it is for. |
| [DemoCodeContainer](../rhodist-pilot-bits-ui/docs-democodecontainer.md) | docs | Svelte | 62.0 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | Only this one has a button that can respond to keys, and has a button in text. Only DemoCodeContainer has a button and room for content. Not found in DemoCodeContainer: what it is for. |
| [DemoCodeTabs](../rhodist-pilot-bits-ui/docs-democodetabs.md) | docs | Svelte | 66.5 | Both can appear only sometimes, have a button that can carry a label and be pressed, and have text that can show content. | Only this one has a button that can respond to keys, and has a button in text. Only DemoCodeTabs has a button and room for content. Not found in DemoCodeTabs: what it is for. |
