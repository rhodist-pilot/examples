---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/chips/Chip.kt:ChipContent
name: ChipContent
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: 5.1.0
score: 74.61
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 0.8083
  composition: 0.625
  dependencies: 1
  documentation: 0.5
  i18n: 1
  performance: 0
  resilience: 1
  security: 1
  testing: 0.86
  token-compliance: 0.7713
  versioning: null
findings: 10
failing:
  - component-description
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - input-naming
  - small-files
  - style-overrides
  - theme-compatibility
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/tab/Tab.kt:TabLayout
  - leboncoin/spark-ios#Modules/Common/Sources/Core/View/Stack/SwiftUI/ReversibleHStack.swift:ReversibleHStack
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/card/Card.kt:CardHeading
  - leboncoin/spark-android#catalog/src/main/kotlin/com/adevinta/spark/catalog/BenchmarkActivity.kt:ScenarioShowcase
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/tabbar/CatalogTabBar.kt:CatalogTabBar
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 4dc18093c7f6
---

# ChipContent

[← all components](../../README.md) · 74.6 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title ChipContent
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ChipContent"]{0.771, 0.667, 0.500, 0.860, 0.000, 0.808, 1.000, 1.000, 1.000, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 3 of 4 | 77% |
| API Design | 0.10 | 70% | 3 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 4 of 7 | 50%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 0 of 1 | 0%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 81% |
| Dependencies | 0.07 | 70% | 1 of 1 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 2 of 2 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: label, contentColor, leadingIcon, trailingIcon, sizeAnimationSpec, style. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: label (slot), leadingIcon (slot), trailingIcon (slot). |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1796 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Theme compatibility | Design Token Compliance | 50% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).

## What it renders

7 elements, nested 4 deep: 0 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
CompositionLocalProvider
└─ Layout                          1 styles
   ├─ Box                          when leadingIcon is provided  ·  1 styles, 1 hardcoded
   │  └─ CompositionLocalProvider
   ├─ Row                          when label is provided  ·  4 styles, 2 hardcoded
   └─ Box                          when trailingIcon is provided  ·  1 styles, 1 hardcoded
      └─ CompositionLocalProvider
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Box** — 1 hardcoded style value that could come from design tokens.
- (~) **Row** — 2 hardcoded style values that could come from design tokens.
- (~) **Box** — 1 hardcoded style value that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| CompositionLocalProvider | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ChipSelectable](spark-chipselectable.md) | 89.9 |
| [Chip](spark-chip.md) | 90.9 |

## How it compares

```mermaid
quadrantChart
    title ChipContent
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ChipContent: [0.93, 0.50] radius: 8, color: #1a7f37
    TabLayout: [0.82, 0.52]
    ReversibleHStack: [0.34, 0.60]
    CardHeading: [0.22, 0.50]
    ScenarioShowcase: [0.19, 0.12]
    CatalogTabBar: [0.18, 0.10]
    SparkBadgedBox: [0.15, 0.61]
    NavigationBarItemLayout: [0.11, 0.33]
    PreviewTheme: [0.08, 0.19]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [TabLayout](spark-tablayout.md) |
| 0.28 | 1 | [ReversibleHStack](../leboncoin-spark-ios/sparkcommon-reversiblehstack.md) |
| 0.29 | 1 | [CardHeading](spark-cardheading.md) |
| 0.30 | 1 | [ScenarioShowcase](catalog-scenarioshowcase.md) |
| 0.30 | 1 | [CatalogTabBar](spark-catalog-catalogtabbar.md) |
| 0.30 | 1 | [SparkBadgedBox](spark-sparkbadgedbox.md) |
| 0.30 | 1 | [NavigationBarItemLayout](spark-catalog-navigationbaritemlayout.md) |
| 0.31 | 1 | [PreviewTheme](spark-catalog-previewtheme.md) |
| 0.31 | 1 | [SparkSegmentedGauge](spark-sparksegmentedgauge.md) |
| 0.31 | 2 | [HorizontalDivider](spark-horizontaldivider.md), [VerticalDivider](spark-verticaldivider.md) |
| 0.32 | 1 | [BadgedBox](spark-badgedbox.md) |
| 0.32 | 8 | [EmphasizeDim1](spark-core-emphasizedim1.md), [EmphasizeDim2](spark-core-emphasizedim2.md), [EmphasizeDim3](spark-core-emphasizedim3.md), [EmphasizeDim4](spark-core-emphasizedim4.md), [EmphasizeDim5](spark-core-emphasizedim5.md), [EmphasizeDisable](spark-core-emphasizedisable.md) and 2 more |
| 0.32 | 1 | [NavigationRail](spark-navigationrail.md) |
| 0.32 | 1 | [SparkBadge](spark-sparkbadge.md) |
| 0.32 | 1 | [BottomBarPortrait](spark-bottombarportrait.md) |
| 0.32 | 4 | [SparkHStack](../leboncoin-spark-ios/sparkcommon-sparkhstack.md), [SparkLazyHStack](../leboncoin-spark-ios/sparkcommon-sparklazyhstack.md), [SparkLazyVStack](../leboncoin-spark-ios/sparkcommon-sparklazyvstack.md), [SparkVStack](../leboncoin-spark-ios/sparkcommon-sparkvstack.md) |
| 0.32 | 2 | [PermanentNavigationDrawer](spark-permanentnavigationdrawer.md), [SparkPermanentNavigationDrawer](spark-sparkpermanentnavigationdrawer.md) |
| 0.32 | 1 | [FileUploadComponentView](../leboncoin-spark-ios/sparkdemo-fileuploadcomponentview.md) |
| 0.32 | 1 | [BottomSheetScaffold](spark-bottomsheetscaffold.md) |
| 0.33 | 1 | [FormItemInput](../ant-design-ant-design/antd-formiteminput.md) |
| 0.33 | 1 | [Overlay](../ant-design-ant-design/antd-components-popover-purepanel-overlay.md) |
| 0.33 | 1 | [SparkDropdownMenuItem](spark-sparkdropdownmenuitem.md) |
| 0.33 | 1 | [SparkTenantTheme](spark-catalog-sparktenanttheme.md) |
| 0.33 | 1 | [Menu.SubMenu](../ant-design-ant-design/antd-menu-submenu.md) |
| 0.33 | 1 | [ToastProvider](../leboncoin-spark-web/spark-ui-components-toastprovider.md) |
| 0.33 | 2 | [DirectionProvider](../radix-ui-primitives/radix-ui-react-direction-directionprovider.md), [FocusScopeBranchProvider](../radix-ui-primitives/radix-ui-react-focus-scope-focusscopebranchprovider.md) |
| 0.33 | 1 | [CommandWrapper](../huntabyte-bits-ui/docs-commandwrapper.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/chips/Chip.kt`
- Read on 2026-12-04
- Fingerprint `4dc18093c7f6`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
