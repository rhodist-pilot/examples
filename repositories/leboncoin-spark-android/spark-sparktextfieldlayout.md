---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/SparkTextFieldImpl.kt:SparkTextFieldLayout
name: SparkTextFieldLayout
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 67.85
dimensions:
  accessibility: null
  api-design: 0.775
  code-quality: 0.7622
  composition: 1
  dependencies: 1
  documentation: 0.2857
  i18n: 0.6
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 0.2629
  versioning: null
findings: 13
failing:
  - controlled-uncontrolled-support
  - few-runtime-dependencies
  - input-documentation
  - input-naming
  - locale-aware-formatting
  - simple-functions
  - small-files
  - spacing-tokens
  - state-coverage
  - theme-compatibility
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/gauge/SegmentedGauge.kt:SparkSegmentedGauge
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/menu/DropdownMenu.kt:SparkDropdownMenuItem
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/snackbars/Snackbar.kt:SnackBarContent
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/SparkToggleLabelledContainer.kt:SparkToggleLabelledContainer
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/badge/BadgedBox.kt:SparkBadgedBox
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: be491c30392d
---

# SparkTextFieldLayout

[← all components](../../README.md) · 67.8 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title SparkTextFieldLayout
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SparkTextFieldLayout"]{0.263, 0.775, 0.286, 0.892, 0.333, 0.762, 1.000, 0.600, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 3 | 26%, below threshold |
| API Design | 0.10 | 70% | 4 of 6 | 78% |
| Documentation | 0.10 | 70% | 2 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 · 2 could not be checked | 76% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 60% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: textField, placeholder, label, leading, trailing, singleLine, animationProgress, onLabelMeasured, container, supporting, paddingValues, modifier. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input naming | API Design | 13% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: textField (slot), placeholder (slot), label (slot), leading (slot), trailing (slot), container (slot), supporting (slot). |
| File size | Code Quality | 40% | The component is small enough to read in one sitting. | The component is 661 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Complexity | Code Quality | 45% | No function in the component is too complex to follow. | The most complex function scores 21 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 2 deep: 0 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Layout
├─ Box  when leading is provided  ·  2 styles, 2 hardcoded
├─ Box  when trailing is provided  ·  2 styles, 2 hardcoded
├─ Box
├─ Box  when label is provided  ·  1 styles
└─ Box  when supporting is provided
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Box** — 2 hardcoded style values that could come from design tokens.
- (~) **Box** — 2 hardcoded style values that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SparkTextFieldLayout
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkTextFieldLayout: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkSegmentedGauge: [0.82, 0.59]
    SparkDropdownMenuItem: [0.49, 0.59]
    SnackBarContent: [0.49, 0.73]
    SparkToggleLabelledContainer: [0.37, 0.81]
    SparkBadgedBox: [0.22, 0.90]
    CatalogTabBar: [0.18, 0.11]
    TabLayout: [0.14, 0.70]
    SelectionCardContainer: [0.08, 0.56]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.30 | 1 | [SparkSegmentedGauge](spark-sparksegmentedgauge.md) |
| 0.32 | 1 | [SparkDropdownMenuItem](spark-sparkdropdownmenuitem.md) |
| 0.32 | 1 | [SnackBarContent](spark-snackbarcontent.md) |
| 0.33 | 1 | [SparkToggleLabelledContainer](spark-sparktogglelabelledcontainer.md) |
| 0.34 | 1 | [SparkBadgedBox](spark-sparkbadgedbox.md) |
| 0.34 | 1 | [CatalogTabBar](spark-catalog-catalogtabbar.md) |
| 0.35 | 1 | [TabLayout](spark-tablayout.md) |
| 0.35 | 1 | [SelectionCardContainer](spark-selectioncardcontainer.md) |
| 0.36 | 1 | [PreviewWrapper](spark-core-previewwrapper.md) |
| 0.37 | 1 | [TopAppBarLayout](spark-topappbarlayout.md) |
| 0.38 | 1 | [SparkBadge](spark-sparkbadge.md) |
| 0.38 | 1 | [SparkNavigationBar](spark-sparknavigationbar.md) |
| 0.38 | 1 | [LabelledDivider](spark-labelleddivider.md) |
| 0.38 | 1 | [ScenarioShowcase](catalog-scenarioshowcase.md) |
| 0.38 | 1 | [FadeInFadeOutWithScale](spark-fadeinfadeoutwithscale.md) |
| 0.38 | 1 | [BackdropStack](spark-catalog-backdropstack.md) |
| 0.38 | 4 | [SparkHStack](../leboncoin-spark-ios/sparkcommon-sparkhstack.md), [SparkLazyHStack](../leboncoin-spark-ios/sparkcommon-sparklazyhstack.md), [SparkLazyVStack](../leboncoin-spark-ios/sparkcommon-sparklazyvstack.md), [SparkVStack](../leboncoin-spark-ios/sparkcommon-sparkvstack.md) |
| 0.39 | 1 | [BaseSparkTag](spark-basesparktag.md) |
| 0.39 | 1 | [StepperFormScaffold](spark-stepperformscaffold.md) |
| 0.39 | 1 | [BottomSheetScaffold](spark-bottomsheetscaffold.md) |
| 0.39 | 1 | [TwoRowsTopAppBar](spark-tworowstopappbar.md) |
| 0.39 | 1 | [PreviewTheme](spark-core-previewtheme.md) |
| 0.39 | 1 | [ReversibleHStack](../leboncoin-spark-ios/sparkcommon-reversiblehstack.md) |
| 0.39 | 1 | [NavigationBarItemLayout](spark-catalog-navigationbaritemlayout.md) |
| 0.40 | 1 | [CardHeading](spark-cardheading.md) |
| 0.40 | 2 | [ListItem](spark-listitem.md), [SparkListItem](spark-sparklistitem.md) |
| 0.40 | 1 | [SparkDecorationBox](spark-sparkdecorationbox.md) |
| 0.40 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.40 | 1 | [Autofill](spark-core-autofill.md) |
| 0.40 | 1 | [SupportingText](spark-supportingtext.md) |
| 0.40 | 1 | [SingleRowTopAppBar](spark-singlerowtopappbar.md) |
| 0.40 | 1 | [ModalScaffold](spark-modalscaffold.md) |
| 0.40 | 1 | [HighlightOutlined](spark-highlightoutlined.md) |
| 0.40 | 1 | [SlotArea](spark-core-slotarea.md) |
| 0.40 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.40 | 1 | [Stack](../acme-ui-components/fixture-scoring-layout-primitive-stack.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/textfields/SparkTextFieldImpl.kt`
- Read on 2026-12-02
- Fingerprint `be491c30392d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
