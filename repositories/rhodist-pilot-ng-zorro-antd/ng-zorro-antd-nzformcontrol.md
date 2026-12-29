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
rhodist version: source-104857db1256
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzSuccessTip, nzWarningTip, nzErrorTip, nzValidatingTip, nzExtra, nzAutoTips, nzDisableAutoTips, nzHasFeedback, nzValidateStatus. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 8 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 123.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 19.8 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.9 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 8 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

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
