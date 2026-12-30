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
rhodist version: source-253f0ffe9790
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

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 55.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: aria-label, children, className, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
    SparkStepper: [0.56, 0.33]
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
| [SparkStepper](../rhodist-pilot-spark-ios/sparkcomponentstepper-sparkstepper.md) | SparkComponentStepper | SwiftUI | 70.5 | Both are buttons. Both can appear only sometimes, and have a button that can be disabled and be pressed. | Only this one has text that can show content, and has an icon in a button and text in a button. Only SparkStepper can be hidden, and has room for content. |
| [NzSwitch](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzswitch.md) | ng-zorro-antd | Angular | 76.2 | Both are buttons. Both can be pressed and appear only sometimes, have a button that can be disabled, and have text that can show content. | Only this one has an icon that can show content, and has an icon in a button and room for content in text. Only NzSwitch has a button that can respond to keys. |
