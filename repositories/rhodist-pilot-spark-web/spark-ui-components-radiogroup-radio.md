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
rhodist version: source-253f0ffe9790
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

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 22.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ref, className, children, id. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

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
    BadgeView: [0.47, 0.59]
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
| [BadgeView](../rhodist-pilot-spark-ios/sparkcomponentbadge-badgeview.md) | SparkComponentBadge | SwiftUI | 88.5 | Both are text. Both can appear only sometimes, and have text. | Only this one can show content, and has room for content in text. |
| [DatePickerTitle](../compose-material3/material3-datepickertitle.md) | material3 | Jetpack Compose | 77.3 | Both are text. Both can appear only sometimes, and have text. | Only this one can show content, and has room for content in text. |
| [DateRangePickerTitle](../compose-material3/material3-daterangepickertitle.md) | material3 | Jetpack Compose | 77.6 | Both are text. Both can appear only sometimes, and have text. | Only this one can show content, and has room for content in text. |
| [SwitcherIconCom](../rhodist-pilot-ant-design/antd-switchericoncom.md) | antd | React | 60.0 | Both are text. Both can appear only sometimes, and have text. | Only this one can show content, and has room for content in text. |
| [Divider.Content](spark-ui-components-divider-content.md) | @spark-ui/components | React | 80.1 | Both are text. Both can appear only sometimes and show content, and have room for content in text and text. | Only Divider.Content has text that can show content. |
| [RatingDisplay.Count](spark-ui-components-ratingdisplay-count.md) | @spark-ui/components | React | 77.5 | Both are text. Both can appear only sometimes and show content, and have room for content in text and text. | Only RatingDisplay.Count has text that can show content. |
| [RatingDisplay.Value](spark-ui-components-ratingdisplay-value.md) | @spark-ui/components | React | 79.8 | Both are text. Both can appear only sometimes and show content, and have room for content in text and text. | Only RatingDisplay.Value has text that can show content. |
| [SelectValue](../rhodist-pilot-primitives/radix-ui-react-select-selectvalue.md) | @radix-ui/react-select | React | 70.8 | Both are text. Both can appear only sometimes and show content, and have room for content in text and text. | Only SelectValue can appear elsewhere on the page. |
