---
name: FormField.CharactersCount
repository: rhodist-pilot/spark-web
source: packages/components/src/form-field/FormFieldCharactersCount.tsx
framework: React
written or installed: written
owner: none
score: 80.7
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - translatable text
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# FormField.CharactersCount

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FormField.CharactersCount
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["FormField.CharactersCount"]{1.0000, 1.0000, 0.8667, 0.7292, 0.7000, 0.1667, 1.0000, 0.8819, 0.6667, 0.2000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 3.4 KB of code from outside its repository, most of it from class-variance-authority, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref, className. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["FormFieldMessage"] --> c["FormField.CharactersCount"]
```

## Similarity

```mermaid
quadrantChart
    title FormField.CharactersCount
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FormField.CharactersCount: [0.93, 0.50] radius: 8, color: #1a7f37
    WaNumberTicker: [0.50, 0.42]
    WaCounter: [0.49, 0.46]
    DatePickerHeadline: [0.45, 0.66]
    CartBadge: [0.42, 0.24]
    FocusGuard: [0.41, 0.40]
    PriceTag: [0.39, 0.03]
    SingleNumber: [0.39, 0.42]
    SlotMachineNumber: [0.39, 0.28]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaNumberTicker](../rhodist-pilot-webawesome/awesome-me-webawesome-wanumberticker.md) | @awesome.me/webawesome | Lit | 75.8 | Both are text. Both can appear only sometimes, and have text that can be hidden and show content. | Only this one has text that can announce changes. |
| [WaCounter](../rhodist-pilot-webawesome/awesome-me-webawesome-wacounter.md) | @awesome.me/webawesome | Lit | 78.2 | Both are text. Both can appear only sometimes, and have text that can be hidden and show content. | Only this one has text that can announce changes. Only WaCounter has room for content. |
| [DatePickerHeadline](../compose-material3/material3-datepickerheadline.md) | material3 | Jetpack Compose | 90.4 | Both are text. Both have text that can announce changes and show content. | Only this one can appear only sometimes, and has text that can be hidden. Only DatePickerHeadline has text that can set how many lines it shows and carry a label. |
| [CartBadge](../rhodist-pilot-acme-storefront/acme-storefront-cartbadge.md) | @acme/storefront | Vue | 65.1 | Both are text. Both can appear only sometimes, and have text that can be hidden and show content. | Only this one has text that can announce changes. Only CartBadge has text that can carry a label, and has room for content in text. |
| [FocusGuard](../mui-base-ui/base-ui-react-focusguard.md) | @base-ui/react | React | 75.0 | Both are text. Both have text that can be hidden and show content. | Only this one can appear only sometimes, and has text that can announce changes. Only FocusGuard has text that can take focus. |
| [PriceTag](../rhodist-pilot-acme-storefront/acme-storefront-pricetag.md) | @acme/storefront | Vue | 50.8 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has text that can announce changes and be hidden. |
| [SingleNumber](../rhodist-pilot-ant-design/antd-singlenumber.md) | antd | React | 75.9 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has text that can announce changes and be hidden. |
| [SlotMachineNumber](../rhodist-pilot-naive-ui/naive-ui-slotmachinenumber.md) | naive-ui | Vue | 67.2 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has text that can announce changes and be hidden. |
