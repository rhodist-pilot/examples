---
name: NzFormControl
repository: rhodist-pilot/ng-zorro-antd
source: components/form/form-control.component.ts
framework: Angular
written or installed: written
owner: "@danranVm"
score: 73.39
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - simple functions
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# NzFormControl

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzFormControl
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzFormControl"]{1.0000, 1.0000, 0.8519, 0.0000, 0.4400, 0.5952, 0.8917, 1.0000, 1.0000, 0.0556, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzSuccessTip, nzWarningTip, nzErrorTip, nzValidatingTip, nzExtra, nzAutoTips, nzDisableAutoTips, nzHasFeedback, nzValidateStatus. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 8 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 123791 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 19839 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 8 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title NzFormControl
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzFormControl: [0.93, 0.50] radius: 8, color: #1a7f37
    Alert: [0.53, 0.40]
    ColorInput: [0.24, 0.37]
    Card · spark: [0.20, 0.81]
    Card · spark: [0.20, 0.79]
    DropdownMenuItem: [0.20, 0.78]
    RefAutoComplete: [0.20, 0.57]
    ShortNavigationBarItem: [0.20, 0.76]
    WideNavigationRailItem: [0.20, 0.66]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Alert](../rhodist-pilot-bits-ui/docs-alert.md) | docs | Svelte | 67.4 | Both have an alert that can show content. | Only this one can appear only sometimes, and has room for content. Only Alert has room for content in an alert. Not found in this one: what it is for. |
| [ColorInput](../rhodist-pilot-ant-design/antd-colorinput.md) | antd | React | 65.9 | Both can appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [Card · spark](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-card.md) | spark | Jetpack Compose | 91.8 | Both can appear only sometimes and show content, and have room for content. | Only this one has an alert. Not found in either: what it is for. |
| [Card · spark](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-card.md) | spark | Jetpack Compose | 90.9 | Both can appear only sometimes and show content, and have room for content. | Only this one has an alert. Not found in either: what it is for. |
| [DropdownMenuItem](../rhodist-pilot-spark-android/spark-dropdownmenuitem.md) | spark | Jetpack Compose | 90.0 | Both can appear only sometimes and show content, and have room for content. | Only this one has an alert. Not found in either: what it is for. |
| [RefAutoComplete](../rhodist-pilot-ant-design/antd-refautocomplete.md) | antd | React | 77.5 | Both can appear only sometimes and show content, and have room for content. | Only this one has an alert. Not found in either: what it is for. |
| [ShortNavigationBarItem](../compose-material3/material3-shortnavigationbaritem.md) | material3 | Jetpack Compose | 89.0 | Both can appear only sometimes and show content, and have room for content. | Only this one has an alert. Not found in either: what it is for. |
| [WideNavigationRailItem](../compose-material3/material3-widenavigationrailitem.md) | material3 | Jetpack Compose | 82.7 | Both can appear only sometimes and show content, and have room for content. | Only this one has an alert. Not found in either: what it is for. |
