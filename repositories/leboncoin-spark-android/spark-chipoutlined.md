---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/chips/ChipOutlined.kt:ChipOutlined
name: ChipOutlined
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: 5.1.0
score: 84.95
dimensions:
  accessibility: 0.7895
  api-design: 0.8333
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.625
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 1
  versioning: 1
findings: 8
failing:
  - button-name
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - few-runtime-dependencies
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/chips/ChipTinted.kt:ChipTinted
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/chips/ChipDashed.kt:ChipDashed
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/chips/ChipsConfigurator.kt:ConfiguredChip
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/navigation/NavigationRailItem.kt:NavigationRailItem
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/navigation/UpNavigationIcon.kt:UpNavigationIcon
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 9739337b0b6d
---

# ChipOutlined

[← all components](../../README.md) · 85.0 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title ChipOutlined
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ChipOutlined"]{0.789, 1.000, 0.833, 0.625, 0.892, 0.333, 1.000, 1.000, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 | 79%, below threshold |
| Design Token Compliance | 0.12 | 60% | 4 of 4 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 83% |
| Documentation | 0.10 | 70% | 4 of 7 | 63%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Button names | Accessibility | 0% | Every button has a name assistive technology can announce. | Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Chip  clickable  ·  disabled="(dynamic)"  ·  1 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **Chip** — Interactive, with no accessible name.

## What it is built on

This component renders no other component.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [ChipTinted](spark-chiptinted.md) | identical |

## How it compares

```mermaid
quadrantChart
    title ChipOutlined
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ChipOutlined +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    ChipDashed: [0.82, 0.54]
    ConfiguredChip: [0.61, 0.10]
    NavigationRailItem: [0.52, 0.61]
    UpNavigationIcon: [0.52, 0.34]
    Checkbox +1 tied: [0.26, 0.73]
    TextFieldIconButton: [0.17, 0.58]
    IconButtonFilled +2 tied: [0.09, 0.71]
    IconButtonContrast +1 tied: [0.08, 0.74]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [ChipTinted](spark-chiptinted.md) |
| 0.27 | 1 | [ChipDashed](spark-chipdashed.md) |
| 0.29 | 1 | [ConfiguredChip](spark-catalog-configuredchip.md) |
| 0.29 | 1 | [NavigationRailItem](spark-navigationrailitem.md) |
| 0.29 | 1 | [UpNavigationIcon](spark-upnavigationicon.md) |
| 0.31 | 2 | [Checkbox](spark-checkbox.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.31 | 1 | [TextFieldIconButton](spark-textfieldiconbutton.md) |
| 0.32 | 3 | [IconButtonFilled](spark-iconbuttonfilled.md), [IconButtonOutlined](spark-iconbuttonoutlined.md), [IconButtonTinted](spark-iconbuttontinted.md) |
| 0.32 | 2 | [IconButtonContrast](spark-iconbuttoncontrast.md), [IconButtonGhost](spark-iconbuttonghost.md) |
| 0.32 | 2 | [RadioButton](spark-radiobutton.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) |
| 0.32 | 1 | [Tab](spark-tab.md) |
| 0.32 | 1 | [ColorClear](../ant-design-ant-design/antd-colorclear.md) |
| 0.33 | 1 | [SparkNavigationRailItem](spark-sparknavigationrailitem.md) |
| 0.33 | 1 | [IconButton](spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |
| 0.33 | 1 | [TextLinkButton](spark-textlinkbutton.md) |
| 0.34 | 1 | [SparkSelectTrailingIcon](spark-sparkselecttrailingicon.md) |
| 0.34 | 1 | [SparkCheckbox](spark-sparkcheckbox.md) |
| 0.34 | 1 | [OutlinedIconButton](spark-outlinediconbutton.md) |
| 0.35 | 2 | [FilledIconButton](spark-fillediconbutton.md), [FilledTonalIconButton](spark-filledtonaliconbutton.md) |
| 0.35 | 1 | [SparkRadioButton](spark-sparkradiobutton.md) |
| 0.35 | 1 | [SparkButtonContrast](spark-sparkbuttoncontrast.md) |
| 0.35 | 1 | [Card · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-card.md) |
| 0.35 | 1 | [NavigationDrawerItem](spark-navigationdraweritem.md) |
| 0.35 | 1 | [SparkNavigationDrawerItem](spark-sparknavigationdraweritem.md) |
| 0.35 | 1 | [Card · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-card.md) |
| 0.36 | 1 | [RouteToRebrandedIconButton](spark-routetorebrandediconbutton.md) |
| 0.36 | 1 | [Toggle](../radix-ui-primitives/radix-ui-react-toggle-toggle.md) |
| 0.36 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.36 | 1 | [RepeatableIconButton](spark-repeatableiconbutton.md) |
| 0.37 | 2 | [SparkButtonPrimary](spark-sparkbuttonprimary.md), [SparkButtonSecondary](spark-sparkbuttonsecondary.md) |
| 0.37 | 1 | [SparkUICard](../leboncoin-spark-ios/spark-sparkuicard.md) |
| 0.37 | 1 | [SparkButtonAi](spark-sparkbuttonai.md) |
| 0.37 | 1 | [ConfigedCheckbox](spark-catalog-configedcheckbox.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/chips/ChipOutlined.kt`
- Read on 2026-12-04
- Fingerprint `9739337b0b6d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
