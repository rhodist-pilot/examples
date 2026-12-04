---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/text/TextLink.kt:TextLinkButton
name: TextLinkButton
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: 5.1.0
score: 86.3
dimensions:
  accessibility: 1
  api-design: 0.8594
  code-quality: 0.9889
  composition: 0.75
  dependencies: 1
  documentation: 0.625
  i18n: 0.6667
  performance: 0.3334
  resilience: 0.75
  security: 1
  testing: 0.8923
  token-compliance: 1
  versioning: 1
findings: 9
failing:
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - error-containment
  - few-runtime-dependencies
  - text-overflow-handling
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/IconButtonFilled.kt:IconButtonFilled
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/IconButtonOutlined.kt:IconButtonOutlined
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/IconButtonTinted.kt:IconButtonTinted
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/IconButtonContrast.kt:IconButtonContrast
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/IconButtonGhost.kt:IconButtonGhost
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: b420b832f016
---

# TextLinkButton

[← all components](../../README.md) · 86.3 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title TextLinkButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["TextLinkButton"]{1.000, 1.000, 0.859, 0.625, 0.892, 0.333, 0.989, 1.000, 0.667, 0.750, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 3 | 100% |
| Design Token Compliance | 0.12 | 60% | 3 of 3 | 100% |
| API Design | 0.10 | 70% | 6 of 7 | 86% |
| Documentation | 0.10 | 70% | 4 of 7 | 63%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 99% |
| Dependencies | 0.07 | 70% | 1 of 1 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 67% |
| Resilience & Error Handling | 0.05 | 50% | 2 of 3 | 75% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
BaseSparkButton  clickable  ·  disabled="(dynamic)"  ·  1 styles
└─ Text          text from prop  ·  1 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **BaseSparkButton** — Interactive, with no accessible name.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [BaseSparkButton](spark-basesparkbutton.md) | — | 81.3 |

## How it compares

```mermaid
quadrantChart
    title TextLinkButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TextLinkButton: [0.93, 0.50] radius: 8, color: #1a7f37
    IconButtonFilled +2 tied: [0.82, 0.66]
    IconButtonContrast +1 tied: [0.81, 0.67]
    SparkButton: [0.70, 0.37]
    ConfiguredChip: [0.38, 0.10]
    NavigationRailItem: [0.25, 0.56]
    SparkButtonBoost: [0.13, 0.50]
    SparkButtonGhost: [0.12, 0.62]
    SparkButtonContrast: [0.08, 0.62]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 3 | [IconButtonFilled](spark-iconbuttonfilled.md), [IconButtonOutlined](spark-iconbuttonoutlined.md), [IconButtonTinted](spark-iconbuttontinted.md) |
| 0.29 | 2 | [IconButtonContrast](spark-iconbuttoncontrast.md), [IconButtonGhost](spark-iconbuttonghost.md) |
| 0.30 | 1 | [SparkButton](spark-sparkbutton.md) |
| 0.31 | 1 | [ConfiguredChip](spark-catalog-configuredchip.md) |
| 0.32 | 1 | [NavigationRailItem](spark-navigationrailitem.md) |
| 0.32 | 1 | [SparkButtonBoost](spark-sparkbuttonboost.md) |
| 0.32 | 1 | [SparkButtonGhost](spark-sparkbuttonghost.md) |
| 0.32 | 1 | [SparkButtonContrast](spark-sparkbuttoncontrast.md) |
| 0.33 | 2 | [ChipOutlined](spark-chipoutlined.md), [ChipTinted](spark-chiptinted.md) |
| 0.33 | 1 | [ButtonTinted](spark-buttontinted.md) |
| 0.33 | 1 | [SparkNavigationDrawerItem](spark-sparknavigationdraweritem.md) |
| 0.34 | 1 | [RouteToRebrandedIconButton](spark-routetorebrandediconbutton.md) |
| 0.34 | 2 | [Checkbox](spark-checkbox.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.34 | 2 | [SparkButtonText](spark-sparkbuttontext.md), [SparkButtonUnderlined](spark-sparkbuttonunderlined.md) |
| 0.34 | 1 | [SparkNavigationRailItem](spark-sparknavigationrailitem.md) |
| 0.34 | 2 | [SparkButtonPrimary](spark-sparkbuttonprimary.md), [SparkButtonSecondary](spark-sparkbuttonsecondary.md) |
| 0.35 | 1 | [SparkButtonAi](spark-sparkbuttonai.md) |
| 0.35 | 1 | [Tab](spark-tab.md) |
| 0.35 | 2 | [RadioButton](spark-radiobutton.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) |
| 0.35 | 1 | [ButtonFilled](spark-buttonfilled.md) |
| 0.35 | 1 | [ConfigedCheckbox](spark-catalog-configedcheckbox.md) |
| 0.35 | 2 | [ButtonContrast](spark-buttoncontrast.md), [ButtonGhost](spark-buttonghost.md) |
| 0.36 | 1 | [TextLink](spark-textlink.md) |
| 0.36 | 1 | [IconButton](spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |
| 0.36 | 1 | [SparkButtonTertiary](spark-sparkbuttontertiary.md) |
| 0.36 | 1 | [SparkButtonSuccess](spark-sparkbuttonsuccess.md) |
| 0.37 | 1 | [ConfiguredRadioButton](spark-catalog-configuredradiobutton.md) |
| 0.37 | 1 | [ButtonOutlined](spark-buttonoutlined.md) |
| 0.37 | 1 | [SegmentWrapper](spark-segmentwrapper.md) |
| 0.37 | 1 | [SparkCheckbox](spark-sparkcheckbox.md) |
| 0.37 | 1 | [SparkRadioButton](spark-sparkradiobutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/text/TextLink.kt`
- Read on 2026-12-04
- Fingerprint `b420b832f016`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
