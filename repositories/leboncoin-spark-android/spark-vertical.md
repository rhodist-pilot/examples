---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/segmentedcontrol/SegmentedControl.kt:Vertical
name: Vertical
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 80.05
dimensions:
  accessibility: null
  api-design: 0.8333
  code-quality: 0.8333
  composition: 1
  dependencies: 1
  documentation: 0.625
  i18n: 0
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0.86
  token-compliance: 1
  versioning: null
findings: 8
failing:
  - component-description
  - few-runtime-dependencies
  - input-naming
  - locale-aware-formatting
  - small-files
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/segmentedcontrol/SegmentedControl.kt:Horizontal
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/drawer/DismissibleDrawerSheet.kt:DismissibleDrawerSheet
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/drawer/ModalDrawerSheet.kt:ModalDrawerSheet
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/drawer/DismissibleDrawerSheet.kt:SparkDismissibleDrawerSheet
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/drawer/ModalDrawerSheet.kt:SparkModalDrawerSheet
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 9121a67960b8
---

# Vertical

[← all components](../../README.md) · 80.0 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title Vertical
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["Vertical"]{1.000, 0.833, 0.625, 0.860, 0.333, 0.833, 1.000, 0.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 11 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 4 of 7 | 63%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 · 2 could not be checked | 83% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: indicatorContent (slot). |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1265 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read what the component renders.** Rhodist could not work out from the source code what the component renders, usually because it is built in a way Rhodist cannot follow yet. The checks that look at what it renders are left out rather than passed. Left out: Semantic elements (Accessibility), Valid roles (Accessibility), Required annotations (Accessibility), Defined annotations (Accessibility), Annotation values (Accessibility), Exposed controls (Accessibility), Labels from the page (Accessibility), Button names (Accessibility), Link names (Accessibility), Form field names (Accessibility), Image names (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

> [!WARNING]
>
> Rhodist could not work out what this component renders. Accessibility is left out of its score rather than scored, because every accessibility check looks at what the component renders.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Vertical
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Vertical: [0.93, 0.50] radius: 8, color: #1a7f37
    Horizontal: [0.82, 0.50]
    DismissibleDrawerSheet +4 tied: [0.37, 0.49]
    SparkTabGroup: [0.29, 0.36]
    PermanentDrawerSheet: [0.23, 0.79]
    BottomAppBar: [0.20, 0.49]
    NavigationBar: [0.11, 0.10]
    TooltipBox: [0.08, 0.63]
    Illustration: [0.08, 0.68]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.08 | 1 | [Horizontal](spark-horizontal.md) |
| 0.14 | 5 | [DismissibleDrawerSheet](spark-dismissibledrawersheet.md), [ModalDrawerSheet](spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](spark-sparkpermanentdrawersheet.md) |
| 0.14 | 1 | [SparkTabGroup](spark-sparktabgroup.md) |
| 0.15 | 1 | [PermanentDrawerSheet](spark-permanentdrawersheet.md) |
| 0.16 | 1 | [BottomAppBar](spark-bottomappbar.md) |
| 0.17 | 1 | [NavigationBar](spark-navigationbar.md) |
| 0.17 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.17 | 1 | [Illustration](spark-illustration.md) |
| 0.17 | 2 | [ListItem](spark-listitem.md), [SparkListItem](spark-sparklistitem.md) |
| 0.18 | 1 | [TabGroup](spark-tabgroup.md) |
| 0.18 | 1 | [ChipDashed](spark-chipdashed.md) |
| 0.18 | 1 | [SegmentedControlImpl](spark-segmentedcontrolimpl.md) |
| 0.19 | 1 | [OutlinedCard](spark-outlinedcard.md) |
| 0.19 | 1 | [Card](spark-main-kotlin-com-adevinta-spark-components-card-card-9adf4dc7-card.md) |
| 0.19 | 1 | [ElevatedCard](spark-elevatedcard.md) |
| 0.19 | 2 | [SegmentedGauge](spark-segmentedgauge.md), [SegmentedGaugeShort](spark-segmentedgaugeshort.md) |
| 0.19 | 3 | [TagFilled](spark-tagfilled.md), [TagOutlined](spark-tagoutlined.md), [TagTinted](spark-tagtinted.md) |
| 0.19 | 1 | [SparkTag](spark-sparktag.md) |
| 0.19 | 2 | [PermanentNavigationDrawer](spark-permanentnavigationdrawer.md), [SparkPermanentNavigationDrawer](spark-sparkpermanentnavigationdrawer.md) |
| 0.19 | 1 | [BadgedBox](spark-badgedbox.md) |
| 0.20 | 1 | [NavigationRail](spark-navigationrail.md) |
| 0.20 | 1 | [SliderValue](../mui-base-ui/base-ui-react-slidervalue.md) |
| 0.20 | 9 | [ComboboxEmpty](../mui-base-ui/base-ui-react-comboboxempty.md), [ComboboxStatus](../mui-base-ui/base-ui-react-comboboxstatus.md), [DialogViewport](../mui-base-ui/base-ui-react-dialogviewport.md), [MenuViewport](../mui-base-ui/base-ui-react-menuviewport.md), [MeterValue](../mui-base-ui/base-ui-react-metervalue.md), [PopoverViewport](../mui-base-ui/base-ui-react-popoverviewport.md) and 3 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 9. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/segmentedcontrol/SegmentedControl.kt`
- Read on 2026-12-02
- Fingerprint `9121a67960b8`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
