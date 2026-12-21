---
name: RadioGroup.Radio
repository: rhodist-pilot/spark-web
source: packages/components/src/radio-group/Radio.tsx
framework: React
written or installed: written
owner: none
score: 83.26
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# RadioGroup.Radio

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RadioGroup.Radio
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["RadioGroup.Radio"]{1.0000, 1.0000, 0.8571, 0.6875, 0.7400, 0.1667, 1.0000, 0.8819, 1.0000, 0.2857, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 22459 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref, className, children, id. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["RadioInput"] --> c["RadioGroup.Radio"]
  p1["RadioLabel"] --> c
  c --> u0["A11yRadioGroup"]
```

**Components built on RadioGroup.Radio**

- [A11yRadioGroup](spark-a11yradiogroup.md)

## Similarity

```mermaid
quadrantChart
    title RadioGroup.Radio
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RadioGroup.Radio: [0.93, 0.50] radius: 8, color: #1a7f37
    BadgeView: [0.47, 0.54]
    DatePickerTitle: [0.47, 0.40]
    DateRangePickerTitle: [0.47, 0.41]
    SwitcherIconCom: [0.47, 0.11]
    Divider.Content: [0.43, 0.45]
    RatingDisplay.Count: [0.43, 0.40]
    RatingDisplay.Value: [0.43, 0.44]
    SelectValue: [0.41, 0.29]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BadgeView](../rhodist-pilot-spark-ios/sparkcomponentbadge-badgeview.md) | SparkComponentBadge | SwiftUI | 85.4 | Both are text. Both can appear only sometimes, and have text. | Only this one can show content, and has room for content in text. |
| [DatePickerTitle](../compose-material3/material3-datepickertitle.md) | material3 | Jetpack Compose | 77.3 | Both are text. Both can appear only sometimes, and have text. | Only this one can show content, and has room for content in text. |
| [DateRangePickerTitle](../compose-material3/material3-daterangepickertitle.md) | material3 | Jetpack Compose | 77.6 | Both are text. Both can appear only sometimes, and have text. | Only this one can show content, and has room for content in text. |
| [SwitcherIconCom](../rhodist-pilot-ant-design/antd-switchericoncom.md) | antd | React | 60.0 | Both are text. Both can appear only sometimes, and have text. | Only this one can show content, and has room for content in text. |
| [Divider.Content](spark-ui-components-divider-content.md) | @spark-ui/components | React | 80.1 | Both are text. Both can appear only sometimes and show content, and have room for content in text and text. | Only Divider.Content has text that can show content. |
| [RatingDisplay.Count](spark-ui-components-ratingdisplay-count.md) | @spark-ui/components | React | 77.5 | Both are text. Both can appear only sometimes and show content, and have room for content in text and text. | Only RatingDisplay.Count has text that can show content. |
| [RatingDisplay.Value](spark-ui-components-ratingdisplay-value.md) | @spark-ui/components | React | 79.8 | Both are text. Both can appear only sometimes and show content, and have room for content in text and text. | Only RatingDisplay.Value has text that can show content. |
| [SelectValue](../rhodist-pilot-primitives/radix-ui-react-select-selectvalue.md) | @radix-ui/react-select | React | 70.8 | Both are text. Both can appear only sometimes and show content, and have room for content in text and text. | Only SelectValue can appear elsewhere on the page. |
