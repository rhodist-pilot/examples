---
name: Slider
repository: rhodist-pilot/ng-zorro-antd
source: components/color-picker/src/components/slider.component.ts
framework: Angular
written or installed: written
owner: none
score: 59.57
findings:
  - changelog
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - input documentation
  - pluralization
  - ssr compatibility
  - state coverage
  - test existence
  - tree shakability
  - usage examples
  - usage guidance
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Slider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Slider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Slider"]{1.0000, 0.9286, 0.0000, 0.0000, 0.5952, 1.0000, 1.0000, 0.0000, 0.5000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: gradientColors, direction, type, color, value, disabled, onNzOnChange, onNzOnChangeComplete. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 37.7 KB of code from outside its repository, most of it from @ctrl/tinycolor. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

### Impact

```mermaid
flowchart LR
  c["Slider"] --> u0["NgAntdColorPicker"]
```

**Components built on Slider**

- [NgAntdColorPicker](ng-zorro-antd-ngantdcolorpicker.md)

## Similarity

```mermaid
quadrantChart
    title Slider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Slider: [0.93, 0.50] radius: 8, color: #1a7f37
    AvatarTest: [0.24, 0.79]
    ButtonMainUIView: [0.24, 0.87]
    CheckboxUIView: [0.24, 0.79]
    ClearButton: [0.24, 0.80]
    NzTextCopy: [0.24, 0.67]
    ProgressTrackerAccessibilityUIControl: [0.24, 0.76]
    ResizeButton: [0.24, 0.62]
    SparkUICard: [0.24, 0.82]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AvatarTest](../rhodist-pilot-bits-ui/tests-avatartest.md) | tests | Svelte | 77.1 | Both can be pressed. | Only AvatarTest has a button in a main. Not found in this one: what it is for. |
| [ButtonMainUIView](../rhodist-pilot-spark-ios/spark-buttonmainuiview.md) | Spark | UIKit | 81.7 | Both can be pressed. | Not found in this one: what it is for. |
| [CheckboxUIView](../rhodist-pilot-spark-ios/spark-checkboxuiview.md) | Spark | UIKit | 77.0 | Both can be pressed. | Only CheckboxUIView has text in a button. Not found in this one: what it is for. |
| [ClearButton](../rhodist-pilot-spark-ios/sparkcomponentformfield-clearbutton.md) | SparkComponentFormField | SwiftUI | 77.7 | Both can be pressed. | Only ClearButton has text in a button. Not found in this one: what it is for. |
| [NzTextCopy](ng-zorro-antd-nztextcopy.md) | ng-zorro-antd | Angular | 69.7 | Both can be pressed. | Not found in this one: what it is for. |
| [ProgressTrackerAccessibilityUIControl](../rhodist-pilot-spark-ios/spark-progresstrackeraccessibilityuicontrol.md) | Spark | UIKit | 75.4 | Both can be pressed. | Not found in this one: what it is for. |
| [ResizeButton](../rhodist-pilot-naive-ui/naive-ui-resizebutton.md) | naive-ui | Vue | 66.9 | Both can be pressed. | Not found in this one: what it is for. |
| [SparkUICard](../rhodist-pilot-spark-ios/spark-sparkuicard.md) | Spark | UIKit | 78.7 | Both can be pressed. | Not found in this one: what it is for. |
