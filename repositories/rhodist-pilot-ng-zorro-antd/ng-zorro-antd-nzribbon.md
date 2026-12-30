---
name: NzRibbon
repository: rhodist-pilot/ng-zorro-antd
source: components/badge/ribbon.component.ts
framework: Angular
written or installed: written
owner: "@hsuanxyz"
score: 75.56
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NzRibbon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzRibbon
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzRibbon"]{1.0000, 0.9333, 0.0000, 0.4800, 0.5952, 0.9167, 1.0000, 1.0000, 0.6667, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzColor, nzPlacement, nzText. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, disabled, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title NzRibbon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzRibbon: [0.93, 0.50] radius: 8, color: #1a7f37
    AccessibleIcon: [0.52, 0.52]
    Badge.Ribbon: [0.52, 0.48]
    ButtonGroup: [0.52, 0.26]
    ButtonGroupLayout: [0.52, 0.15]
    Field: [0.52, 0.44]
    StatusButtonGroup: [0.52, 0.26]
    SupportingText: [0.52, 0.29]
    AlertDialog.Description: [0.48, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccessibleIcon](../rhodist-pilot-primitives/radix-ui-react-accessible-icon-accessibleicon.md) | @radix-ui/react-accessible-icon | React | 76.7 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [Badge.Ribbon](../rhodist-pilot-ant-design/antd-badge-ribbon.md) | antd | React | 74.5 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [ButtonGroup](../rhodist-pilot-spark-android/spark-catalog-buttongroup.md) | spark-catalog | Jetpack Compose | 61.3 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [ButtonGroupLayout](../rhodist-pilot-spark-android/spark-catalog-buttongrouplayout.md) | spark-catalog | Jetpack Compose | 54.3 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [Field](../rhodist-pilot-known-components/fixture-feature-react-composition-field.md) | @fixture/feature-react-composition | React | 72.0 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [StatusButtonGroup](../rhodist-pilot-spark-android/spark-catalog-statusbuttongroup.md) | spark-catalog | Jetpack Compose | 60.9 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [SupportingText](../rhodist-pilot-spark-android/spark-supportingtext.md) | spark | Jetpack Compose | 63.1 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog.Description](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-description.md) | @spark-ui/components | React | 73.3 | Both have text that can show content. | Only this one has room for content. Not found in this one: what it is for. |
