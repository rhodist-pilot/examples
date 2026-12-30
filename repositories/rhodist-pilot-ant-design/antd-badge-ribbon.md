---
name: Badge.Ribbon
repository: rhodist-pilot/ant-design
source: components/badge/Ribbon.tsx
framework: React
written or installed: written
owner: none
score: 74.5
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Badge.Ribbon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Badge.Ribbon
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Badge.Ribbon"]{1.0000, 0.7708, 0.2143, 0.5800, 0.5000, 1.0000, 1.0000, 1.0000, 0.1000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Could not be checked: Accessibility.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 9 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: className, prefixCls, style, text, color, children, placement, rootClassName, classNames, styles. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 50.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 173.6 KB of code from outside its repository, mostly from @ant-design/cssinjs, @rc-component/util, @ant-design/cssinjs-utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 8.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: text (slot). Rename them to match. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title Badge.Ribbon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Badge.Ribbon: [0.93, 0.50] radius: 8, color: #1a7f37
    AccessibleIcon: [0.52, 0.54]
    ButtonGroup: [0.52, 0.28]
    ButtonGroupLayout: [0.52, 0.16]
    Field: [0.52, 0.46]
    NzRibbon: [0.52, 0.52]
    StatusButtonGroup: [0.52, 0.27]
    SupportingText: [0.52, 0.31]
    AlertDialog.Description: [0.48, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccessibleIcon](../rhodist-pilot-primitives/radix-ui-react-accessible-icon-accessibleicon.md) | @radix-ui/react-accessible-icon | React | 76.7 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [ButtonGroup](../rhodist-pilot-spark-android/spark-catalog-buttongroup.md) | spark-catalog | Jetpack Compose | 61.3 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [ButtonGroupLayout](../rhodist-pilot-spark-android/spark-catalog-buttongrouplayout.md) | spark-catalog | Jetpack Compose | 54.3 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [Field](../rhodist-pilot-known-components/fixture-feature-react-composition-field.md) | @fixture/feature-react-composition | React | 72.0 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [NzRibbon](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzribbon.md) | ng-zorro-antd | Angular | 75.6 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [StatusButtonGroup](../rhodist-pilot-spark-android/spark-catalog-statusbuttongroup.md) | spark-catalog | Jetpack Compose | 60.9 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [SupportingText](../rhodist-pilot-spark-android/spark-supportingtext.md) | spark | Jetpack Compose | 63.1 | Both have text that can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog.Description](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-description.md) | @spark-ui/components | React | 73.3 | Both have text that can show content. | Only this one has room for content. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
