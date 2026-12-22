---
name: Dropdown.Trigger
repository: rhodist-pilot/spark-web
source: packages/components/src/dropdown/DropdownTrigger.tsx
framework: React
written or installed: written
owner: none
score: 80.53
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Dropdown.Trigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Dropdown.Trigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Dropdown.Trigger"]{1.0000, 1.0000, 0.8333, 0.5625, 0.7692, 0.1667, 0.9167, 0.8819, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 55349 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: aria-label, children, className, ref. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ArrowHorizontalDown"] --> c["Dropdown.Trigger"]
  p1["Fragment"] --> c
  p2["Icon"] --> c
  p3["VisuallyHidden"] --> c
  c --> u0["A11yDropdown"]
  c --> u1["DropdownField"]
  c --> u2["DropdownMultipleField"]
  c --> u3["DropdownWithAdjacentButtons"]
  c --> u4["DropdownWithinDialog"]
```

**Components built on Dropdown.Trigger**

- [A11yDropdown](spark-a11ydropdown.md)
- [DropdownField](spark-dropdownfield.md)
- [DropdownMultipleField](spark-dropdownmultiplefield.md)
- [DropdownWithAdjacentButtons](spark-dropdownwithadjacentbuttons.md)
- [DropdownWithinDialog](spark-dropdownwithindialog.md)

## Similarity

```mermaid
quadrantChart
    title Dropdown.Trigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Dropdown.Trigger: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonView: [0.64, 0.25]
    IconButtonView: [0.62, 0.30]
    AppButton: [0.58, 0.25]
    ButtonContainerView: [0.58, 0.49]
    ChipOutlined: [0.58, 0.57]
    ChipTinted: [0.58, 0.57]
    SparkStepper: [0.56, 0.32]
    NzSwitch: [0.53, 0.43]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttonview.md) | SparkComponentButton | SwiftUI | 65.7 | Both are buttons. Both can appear only sometimes, and have a button that can be disabled and be pressed. | Only this one has text that can show content, and has an icon in a button and text in a button. Only ButtonView has room for content. |
| [IconButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-iconbuttonview.md) | SparkComponentButton | SwiftUI | 68.5 | Both are buttons. Both can appear only sometimes, and have a button that can be disabled and be pressed. | Only this one has text that can show content, and has an icon in a button and text in a button. Only IconButtonView has room for content. |
| [AppButton](../rhodist-pilot-acme-storefront/acme-storefront-appbutton.md) | @acme/storefront | Vue | 65.4 | Both are buttons. Both can appear only sometimes, have a button that can be disabled and be pressed, and have text in a button. | Only this one has text that can show content, and has an icon in a button and room for content in text. Only AppButton has a button that can show content, and has room for content in a button. |
| [ButtonContainerView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttoncontainerview.md) | SparkComponentButton | SwiftUI | 80.2 | Both are buttons. Both have a button that can be disabled and be pressed. | Only this one can appear only sometimes, has text that can show content, and has an icon in a button. |
| [ChipOutlined](../rhodist-pilot-spark-android/spark-chipoutlined.md) | spark | Jetpack Compose | 85.0 | Both are buttons. Both have a button that can be disabled and be pressed. | Only this one can appear only sometimes, has text that can show content, and has an icon in a button. |
| [ChipTinted](../rhodist-pilot-spark-android/spark-chiptinted.md) | spark | Jetpack Compose | 85.0 | Both are buttons. Both have a button that can be disabled and be pressed. | Only this one can appear only sometimes, has text that can show content, and has an icon in a button. |
| [SparkStepper](../rhodist-pilot-spark-ios/sparkcomponentstepper-sparkstepper.md) | SparkComponentStepper | SwiftUI | 69.5 | Both are buttons. Both can appear only sometimes, and have a button that can be disabled and be pressed. | Only this one has text that can show content, and has an icon in a button and text in a button. Only SparkStepper can be hidden, and has room for content. |
| [NzSwitch](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzswitch.md) | ng-zorro-antd | Angular | 76.2 | Both are buttons. Both can be pressed and appear only sometimes, have a button that can be disabled, and have text that can show content. | Only this one has an icon that can show content, and has an icon in a button and room for content in text. Only NzSwitch has a button that can respond to keys. |
