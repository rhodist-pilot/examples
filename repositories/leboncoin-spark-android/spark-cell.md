---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/gauge/SegmentedGauge.kt:Cell
name: Cell
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 71.11
dimensions:
  accessibility: null
  api-design: 0.9
  code-quality: 0.9847
  composition: 0.75
  dependencies: 1
  documentation: 0.4375
  i18n: 0
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.86
  token-compliance: 0.5151
  versioning: null
findings: 11
failing:
  - border-tokens
  - color-tokens
  - component-description
  - composed-content
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - locale-aware-formatting
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/segmentedcontrol/SegmentedControlDefaults.kt:Indicator
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/bottomsheet/handle/DragHandle.kt:DragHandle
  - leboncoin/spark-ios#Modules/Components/Rating/Sources/Core/Deprecated/View/UIKit/StarUIView.swift:StarUIView
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/tab/TabGroupDefaults.kt:Indicator
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/tab/TabRowDefaults.kt:Indicator
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 9722b9902056
---

# Cell

[← all components](../../README.md) · 71.1 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title Cell
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Cell"]{0.515, 0.900, 0.438, 0.860, 0.333, 0.985, 1.000, 0.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 3 of 5 | 52%, below threshold |
| API Design | 0.10 | 70% | 3 of 4 | 90% |
| Documentation | 0.10 | 70% | 3 of 7 | 44%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 98% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 2 of 2 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: size, type, customColor, segmentIndex, transition, modifier, testTag. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Border tokens | Design Token Compliance | 33% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Usage examples | Documentation | 67% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 2 of 3 found. |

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

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Spacer  5 styles
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Cell
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Cell: [0.93, 0.50] radius: 8, color: #1a7f37
    Indicator · spark: [0.82, 0.47]
    DragHandle: [0.62, 0.43]
    StarUIView: [0.61, 0.64]
    Indicator · spark +1 tied: [0.47, 0.90]
    CompanyAvatarPlaceholder: [0.22, 0.84]
    SparkUISpinner: [0.14, 0.49]
    ProgressBarContainerUIView: [0.08, 0.87]
    TabBackgroundLineDeprecated: [0.08, 0.53]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [Indicator · spark](spark-segmentedcontrol-segmentedcontroldefaults-ded196ab-indicator.md) |
| 0.23 | 1 | [DragHandle](spark-draghandle.md) |
| 0.23 | 1 | [StarUIView](../leboncoin-spark-ios/spark-staruiview.md) |
| 0.24 | 2 | [Indicator · spark](spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.25 | 1 | [CompanyAvatarPlaceholder](spark-companyavatarplaceholder.md) |
| 0.26 | 1 | [SparkUISpinner](../leboncoin-spark-ios/spark-sparkuispinner.md) |
| 0.26 | 1 | [ProgressBarContainerUIView](../leboncoin-spark-ios/spark-progressbarcontaineruiview.md) |
| 0.26 | 1 | [TabBackgroundLineDeprecated](../leboncoin-spark-ios/sparkcomponenttab-tabbackgroundlinedeprecated.md) |
| 0.26 | 1 | [SparkBadge](spark-sparkbadge.md) |
| 0.27 | 1 | [Steps](../ant-design-ant-design/antd-components-progress-steps-steps.md) |
| 0.27 | 1 | [Col](../ant-design-ant-design/antd-col.md) |
| 0.27 | 1 | [ConfiguredHighlightedCard](spark-catalog-configuredhighlightedcard.md) |
| 0.27 | 1 | [Circular](spark-circular.md) |
| 0.28 | 1 | [Space.Compact](../ant-design-ant-design/antd-space-compact.md) |
| 0.28 | 1 | [OutlinedBorderContainerBox](spark-outlinedbordercontainerbox.md) |
| 0.28 | 1 | [SparkCard](spark-sparkcard.md) |
| 0.28 | 1 | [SparkUIBadge](../leboncoin-spark-ios/spark-sparkuibadge.md) |
| 0.28 | 1 | [NzSliderTrack](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidertrack.md) |
| 0.28 | 1 | [Card.Grid](../ant-design-ant-design/antd-card-grid.md) |
| 0.28 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.29 | 1 | [TourPanel](../ant-design-ant-design/antd-tourpanel.md) |
| 0.29 | 1 | [CheckboxControlUIView](../leboncoin-spark-ios/spark-checkboxcontroluiview.md) |
| 0.29 | 1 | [SparkUIRatingInput](../leboncoin-spark-ios/spark-sparkuiratinginput.md) |
| 0.29 | 1 | [SparkNavigationBar](spark-sparknavigationbar.md) |
| 0.29 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.29 | 1 | [Progress](../ant-design-ant-design/antd-components-image-progress-progress.md) |
| 0.29 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.29 | 1 | [DropdownDivider](../tusen-ai-naive-ui/naive-ui-dropdowndivider.md) |
| 0.29 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |
| 0.29 | 1 | [Content](../react-component-notification/rc-component-notification-content.md) |
| 0.29 | 1 | [Line](../ant-design-ant-design/antd-line.md) |
| 0.29 | 1 | [Badge](spark-badge.md) |
| 0.29 | 1 | [ColorItemShape](../leboncoin-spark-ios/sparkdemo-coloritemshape.md) |
| 0.29 | 1 | [SparkAdaptiveUIStackView](../leboncoin-spark-ios/spark-sparkadaptiveuistackview.md) |
| 0.29 | 1 | [CircularSmall](spark-circularsmall.md) |
| 0.29 | 1 | [OnlineIndicator](spark-onlineindicator.md) |
| 0.30 | 1 | [Icon](spark-core-icon.md) |
| 0.30 | 1 | [DropdownRenderOption](../tusen-ai-naive-ui/naive-ui-dropdownrenderoption.md) |
| 0.30 | 1 | [NzCronExpressionLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionlabel.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/gauge/SegmentedGauge.kt`
- Read on 2026-12-02
- Fingerprint `9722b9902056`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
