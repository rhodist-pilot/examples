---
component: leboncoin/spark-ios#Modules/Common/Sources/Core/View/Stack/SwiftUI/ReversibleHStack.swift:ReversibleHStack
name: ReversibleHStack
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 80.81
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.3571
  i18n: null
  performance: 1
  resilience: 1
  security: 1
  testing: 0.58
  token-compliance: 1
  versioning: 1
findings: 8
failing:
  - accessibility-tests
  - component-description
  - edge-case-coverage
  - element-access
  - input-documentation
  - input-naming
  - style-overrides
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Common/Sources/Core/Scaled/Stack/SwiftUI/SparkHStack.swift:SparkHStack
  - leboncoin/spark-ios#Modules/Common/Sources/Core/Scaled/Stack/SwiftUI/SparkLazyHStack.swift:SparkLazyHStack
  - leboncoin/spark-ios#Modules/Common/Sources/Core/Scaled/Stack/SwiftUI/SparkLazyVStack.swift:SparkLazyVStack
  - leboncoin/spark-ios#Modules/Common/Sources/Core/Scaled/Stack/SwiftUI/SparkVStack.swift:SparkVStack
  - leboncoin/spark-ios#Modules/Common/Sources/Core/View/Stack/SwiftUI/OptionalHStack.swift:SparkOptionalHStack
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 664916c4d419
---

# ReversibleHStack

[← all components](../../README.md) · 80.8 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ReversibleHStack
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["ReversibleHStack"]{1.000, 0.667, 0.357, 0.580, 1.000, 1.000, 1.000, 1.000, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 2 of 2 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 3 of 6 | 36%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 58%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: content1 (slot), content2 (slot). |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Input documentation | Documentation | 25% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: content1, content2, spacing. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |

## What it renders

5 elements, nested 2 deep: 0 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SparkHStack  2 styles
├─ self      when isReversed is true
├─ self      when isReversed is true
├─ self      when isReversed is false
└─ self      when isReversed is false
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SparkHStack](sparkcommon-sparkhstack.md) | — | 81.1 |

## How it compares

```mermaid
quadrantChart
    title ReversibleHStack
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ReversibleHStack: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkHStack +3 tied: [0.82, 0.52]
    SparkOptionalHStack +1 tied: [0.61, 0.54]
    TextFieldAddon: [0.46, 0.53]
    Menu.SubMenu: [0.26, 0.40]
    Alert.ErrorBoundary: [0.21, 0.15]
    TabLayout: [0.21, 0.42]
    Menu.Item: [0.13, 0.37]
    PreviewTheme · spark-catalog: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.24 | 4 | [SparkHStack](sparkcommon-sparkhstack.md), [SparkLazyHStack](sparkcommon-sparklazyhstack.md), [SparkLazyVStack](sparkcommon-sparklazyvstack.md), [SparkVStack](sparkcommon-sparkvstack.md) |
| 0.25 | 2 | [SparkOptionalHStack](sparkcommon-sparkoptionalhstack.md), [SparkOptionalVStack](sparkcommon-sparkoptionalvstack.md) |
| 0.25 | 1 | [TextFieldAddon](sparkcomponenttextinput-textfieldaddon.md) |
| 0.26 | 1 | [Menu.SubMenu](../ant-design-ant-design/antd-menu-submenu.md) |
| 0.26 | 1 | [Alert.ErrorBoundary](../ant-design-ant-design/antd-alert-errorboundary.md) |
| 0.26 | 1 | [TabLayout](../leboncoin-spark-android/spark-tablayout.md) |
| 0.27 | 1 | [Menu.Item](../ant-design-ant-design/antd-menu-item.md) |
| 0.27 | 1 | [PreviewTheme · spark-catalog](../leboncoin-spark-android/spark-catalog-previewtheme.md) |
| 0.27 | 1 | [FormItemInput](../ant-design-ant-design/antd-formiteminput.md) |
| 0.28 | 1 | [ChipContent](../leboncoin-spark-android/spark-chipcontent.md) |
| 0.28 | 1 | [ScenarioShowcase](../leboncoin-spark-android/catalog-scenarioshowcase.md) |
| 0.28 | 1 | [PreviewTheme · spark-core](../leboncoin-spark-android/spark-core-previewtheme.md) |
| 0.28 | 3 | [CheckboxProvider](../radix-ui-primitives/radix-ui-react-checkbox-checkboxprovider.md), [RadioProvider](../radix-ui-primitives/radix-ui-react-radio-group-radioprovider.md), [SwitchProvider](../radix-ui-primitives/radix-ui-react-switch-switchprovider.md) |
| 0.28 | 8 | [EmphasizeDim1](../leboncoin-spark-android/spark-core-emphasizedim1.md), [EmphasizeDim2](../leboncoin-spark-android/spark-core-emphasizedim2.md), [EmphasizeDim3](../leboncoin-spark-android/spark-core-emphasizedim3.md), [EmphasizeDim4](../leboncoin-spark-android/spark-core-emphasizedim4.md), [EmphasizeDim5](../leboncoin-spark-android/spark-core-emphasizedim5.md), [EmphasizeDisable](../leboncoin-spark-android/spark-core-emphasizedisable.md) and 2 more |
| 0.28 | 1 | [ForcePortalRoot](../tailwindlabs-headlessui/headlessui-react-forceportalroot.md) |
| 0.28 | 1 | [SparkTenantTheme](../leboncoin-spark-android/spark-catalog-sparktenanttheme.md) |
| 0.29 | 2 | [PermanentNavigationDrawer](../leboncoin-spark-android/spark-permanentnavigationdrawer.md), [SparkPermanentNavigationDrawer](../leboncoin-spark-android/spark-sparkpermanentnavigationdrawer.md) |
| 0.29 | 1 | [BadgedBox](../leboncoin-spark-android/spark-badgedbox.md) |
| 0.29 | 1 | [PortalConsumer](../huntabyte-bits-ui/bits-ui-portalconsumer.md) |
| 0.29 | 1 | [NavigationRail](../leboncoin-spark-android/spark-navigationrail.md) |
| 0.29 | 1 | [FloatingLayer](../huntabyte-bits-ui/bits-ui-floatinglayer.md) |
| 0.30 | 1 | [IconButtonNestedSlottable](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-iconbuttonnestedslottable.md) |
| 0.30 | 1 | [CatalogTabBar](../leboncoin-spark-android/spark-catalog-catalogtabbar.md) |
| 0.30 | 1 | [SparkBadgedBox](../leboncoin-spark-android/spark-sparkbadgedbox.md) |
| 0.30 | 1 | [NavigationBarItemLayout](../leboncoin-spark-android/spark-catalog-navigationbaritemlayout.md) |
| 0.30 | 1 | [DirectionProvider](../radix-ui-primitives/radix-ui-react-direction-directionprovider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Common/Sources/Core/View/Stack/SwiftUI/ReversibleHStack.swift`
- Read on 2026-12-04
- Fingerprint `664916c4d419`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
