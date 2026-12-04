---
component: leboncoin/spark-ios#Modules/Components/TextInput/Sources/Core/TextField/View/SwiftUI/SparkTextField.swift:SparkTextField
name: SparkTextField
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 83.2
dimensions:
  accessibility: null
  api-design: 0.6167
  code-quality: 0.9667
  composition: 1
  dependencies: 1
  documentation: 0.7857
  i18n: 1
  performance: 1
  resilience: 0.4286
  security: 1
  testing: 0.54
  token-compliance: 1
  versioning: 1
findings: 7
failing:
  - accessibility-tests
  - edge-case-coverage
  - few-inputs
  - input-defaults
  - input-naming
  - null-tolerance
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/RadioButton/Sources/Core/View/SwiftUI/RadioButtonView.swift:RadioButtonView
  - leboncoin/spark-ios#Modules/Components/TextInput/Sources/Core/TextField/View/SwiftUI/Deprecated/TextFieldView.swift:TextFieldView
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/animations/AnimatedNullableVisibility.kt:AnimatedNullableVisibility
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/navigation/NavigationRail.kt:SparkNavigationRail
  - ant-design/ant-design#components/form/FormItemInput.tsx:FormItemInput
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 18e8db8f2185
---

# SparkTextField

[← all components](../../README.md) · 83.2 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkTextField
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkTextField"]{1.000, 0.617, 0.786, 0.540, 1.000, 0.967, 1.000, 1.000, 0.429, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 2 of 2 | 100% |
| API Design | 0.10 | 70% | 2 of 5 | 62%, below threshold |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 2 of 4 | 54%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 97% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 43%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: leftAddon (slot), leftView (slot), rightAddon (slot), rightView (slot), text (ref), value (ref). |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Input defaults | API Design | 20% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 43% | Every optional input can be left out without breaking the component. | Add defensive access for the 8 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
self  accessibilityElement="contain"  ·  2 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SparkTextField
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkTextField: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioButtonView: [0.82, 0.59]
    TextFieldView: [0.81, 0.10]
    AnimatedNullableVisibility: [0.50, 0.14]
    SparkNavigationRail: [0.44, 0.48]
    FormItemInput: [0.41, 0.18]
    SparkTab: [0.41, 0.74]
    CheckboxInput: [0.34, 0.28]
    CollapsePanel: [0.08, 0.25]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.39 | 1 | [RadioButtonView](sparkcomponentradiobutton-radiobuttonview.md) |
| 0.39 | 1 | [TextFieldView](sparkcomponenttextinput-textfieldview.md) |
| 0.40 | 1 | [AnimatedNullableVisibility](../leboncoin-spark-android/spark-catalog-animatednullablevisibility.md) |
| 0.40 | 1 | [SparkNavigationRail](../leboncoin-spark-android/spark-sparknavigationrail.md) |
| 0.40 | 1 | [FormItemInput](../ant-design-ant-design/antd-formiteminput.md) |
| 0.40 | 1 | [SparkTab](sparkcomponenttab-sparktab.md) |
| 0.40 | 1 | [CheckboxInput](../leboncoin-spark-web/spark-ui-components-checkboxinput.md) |
| 0.41 | 1 | [CollapsePanel](../ant-design-ant-design/antd-collapsepanel.md) |
| 0.41 | 1 | [AccessibleAnimationModifier](sparkcommon-accessibleanimationmodifier.md) |
| 0.41 | 2 | [SegmentedGauge](../leboncoin-spark-android/spark-segmentedgauge.md), [SegmentedGaugeShort](../leboncoin-spark-android/spark-segmentedgaugeshort.md) |
| 0.41 | 3 | [TagFilled](../leboncoin-spark-android/spark-tagfilled.md), [TagOutlined](../leboncoin-spark-android/spark-tagoutlined.md), [TagTinted](../leboncoin-spark-android/spark-tagtinted.md) |
| 0.41 | 1 | [InputNumber](../ant-design-ant-design/antd-inputnumber.md) |
| 0.42 | 2 | [Combobox.Item](../leboncoin-spark-web/spark-ui-components-combobox-item.md), [Dropdown.Item](../leboncoin-spark-web/spark-ui-components-dropdown-item.md) |
| 0.42 | 1 | [FileUpload.Trigger](../leboncoin-spark-web/spark-ui-components-fileupload-trigger.md) |
| 0.42 | 1 | [TooltipBox](../leboncoin-spark-android/spark-tooltipbox.md) |
| 0.42 | 1 | [Scaffold](../leboncoin-spark-android/spark-scaffold.md) |
| 0.42 | 1 | [Alert.ErrorBoundary](../ant-design-ant-design/antd-alert-errorboundary.md) |
| 0.43 | 1 | [Tabs](../ant-design-ant-design/antd-tabs.md) |
| 0.43 | 1 | [ReversibleHStack](sparkcommon-reversiblehstack.md) |
| 0.43 | 1 | [Illustration](../leboncoin-spark-android/spark-illustration.md) |
| 0.43 | 1 | [SparkCheckbox](sparkcomponentselectioncontrols-sparkcheckbox.md) |
| 0.43 | 1 | [SparkAvatarUser](../leboncoin-spark-android/spark-sparkavataruser.md) |
| 0.43 | 1 | [Ai](../leboncoin-spark-android/spark-ai.md) |
| 0.43 | 1 | [SparkRadioButton](sparkcomponentselectioncontrols-sparkradiobutton.md) |
| 0.43 | 1 | [TextField](../leboncoin-spark-android/spark-textfield.md) |
| 0.43 | 1 | [TextFieldAddon](sparkcomponenttextinput-textfieldaddon.md) |
| 0.43 | 3 | [Combobox.Group](../leboncoin-spark-web/spark-ui-components-combobox-group.md), [Dropdown.Group](../leboncoin-spark-web/spark-ui-components-dropdown-group.md), [Select.Group](../leboncoin-spark-web/spark-ui-components-select-group.md) |
| 0.43 | 1 | [Tabs.Content](../leboncoin-spark-web/spark-ui-components-tabs-content.md) |
| 0.43 | 5 | [DismissibleDrawerSheet](../leboncoin-spark-android/spark-dismissibledrawersheet.md), [ModalDrawerSheet](../leboncoin-spark-android/spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](../leboncoin-spark-android/spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](../leboncoin-spark-android/spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](../leboncoin-spark-android/spark-sparkpermanentdrawersheet.md) |
| 0.43 | 1 | [FormItemLabel](../ant-design-ant-design/antd-formitemlabel.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/TextInput/Sources/Core/TextField/View/SwiftUI/SparkTextField.swift`
- Read on 2026-12-04
- Fingerprint `18e8db8f2185`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
