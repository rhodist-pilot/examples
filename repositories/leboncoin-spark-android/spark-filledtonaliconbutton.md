---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/icons/IconButton.kt:FilledTonalIconButton
name: FilledTonalIconButton
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 86.49
dimensions:
  accessibility: 1
  api-design: 0.9167
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.3571
  i18n: null
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0.8923
  token-compliance: 1
  versioning: null
findings: 7
failing:
  - component-description
  - few-runtime-dependencies
  - input-naming
  - state-coverage
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/icons/IconButton.kt:FilledIconButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/icons/IconButton.kt:OutlinedIconButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/icons/IconButton.kt:IconButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/buttons/ButtonPrimary.kt:SparkButtonPrimary
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/buttons/ButtonSecondary.kt:SparkButtonSecondary
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 863ec39eb302
---

# FilledTonalIconButton

[← all components](../../README.md) · 86.5 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title FilledTonalIconButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["FilledTonalIconButton"]{1.000, 1.000, 0.917, 0.357, 0.892, 0.333, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 3 | 100% |
| Design Token Compliance | 0.12 | 60% | 4 of 4 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 92% |
| Documentation | 0.10 | 70% | 2 of 6 | 36%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input naming | API Design | 50% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: content (slot). |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
MaterialFilledTonalIconButton  clickable  ·  disabled="(dynamic)"  ·  1 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **MaterialFilledTonalIconButton** — Interactive, with no accessible name.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| MaterialFilledTonalIconButton | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [FilledIconButton](spark-fillediconbutton.md) | identical |

## How it compares

```mermaid
quadrantChart
    title FilledTonalIconButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FilledTonalIconButton +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    OutlinedIconButton: [0.82, 0.55]
    IconButton · spark: [0.45, 0.50]
    SparkButtonPrimary +1 tied: [0.23, 0.84]
    SparkButtonAi: [0.22, 0.72]
    SparkButtonSuccess: [0.10, 0.40]
    SparkButtonTertiary: [0.09, 0.59]
    SparkButtonBoost: [0.08, 0.61]
    SparkButtonContrast: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [FilledIconButton](spark-fillediconbutton.md) |
| 0.02 | 1 | [OutlinedIconButton](spark-outlinediconbutton.md) |
| 0.12 | 1 | [IconButton · spark](spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |
| 0.17 | 2 | [SparkButtonPrimary](spark-sparkbuttonprimary.md), [SparkButtonSecondary](spark-sparkbuttonsecondary.md) |
| 0.18 | 1 | [SparkButtonAi](spark-sparkbuttonai.md) |
| 0.21 | 1 | [SparkButtonSuccess](spark-sparkbuttonsuccess.md) |
| 0.21 | 1 | [SparkButtonTertiary](spark-sparkbuttontertiary.md) |
| 0.21 | 1 | [SparkButtonBoost](spark-sparkbuttonboost.md) |
| 0.21 | 1 | [SparkButtonContrast](spark-sparkbuttoncontrast.md) |
| 0.22 | 1 | [SparkButtonGhost](spark-sparkbuttonghost.md) |
| 0.22 | 1 | [ExtendedFloatingActionButton](spark-extendedfloatingactionbutton.md) |
| 0.24 | 1 | [DropdownMenuItem](spark-dropdownmenuitem.md) |
| 0.24 | 1 | [NavigationDrawerItem](spark-navigationdraweritem.md) |
| 0.24 | 2 | [Checkbox](spark-checkbox.md), [Standalone](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.24 | 1 | [Card · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-card.md) |
| 0.24 | 1 | [SparkButtonDanger](spark-sparkbuttondanger.md) |
| 0.24 | 2 | [SparkButtonText](spark-sparkbuttontext.md), [SparkButtonUnderlined](spark-sparkbuttonunderlined.md) |
| 0.24 | 1 | [SparkChip](spark-sparkchip.md) |
| 0.25 | 1 | [ButtonFilled](spark-buttonfilled.md) |
| 0.26 | 1 | [CheckboxLabelled](spark-checkboxlabelled.md) |
| 0.26 | 1 | [SegmentWrapper](spark-segmentwrapper.md) |
| 0.26 | 2 | [ButtonContrast](spark-buttoncontrast.md), [ButtonGhost](spark-buttonghost.md) |
| 0.26 | 1 | [Tab](spark-tab.md) |
| 0.28 | 1 | [NavigationRailItem](spark-navigationrailitem.md) |
| 0.28 | 1 | [ButtonOutlined](spark-buttonoutlined.md) |
| 0.29 | 1 | [ButtonTinted](spark-buttontinted.md) |
| 0.29 | 1 | [SparkCheckbox](spark-sparkcheckbox.md) |
| 0.29 | 2 | [FloatingActionButton](spark-floatingactionbutton.md), [SmallFloatingActionButton](spark-smallfloatingactionbutton.md) |
| 0.29 | 1 | [IconButton · spark](spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) |
| 0.30 | 1 | [LargeFloatingActionButton](spark-largefloatingactionbutton.md) |
| 0.30 | 1 | [Card · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-card.md) |
| 0.30 | 1 | [SparkNavigationDrawerItem](spark-sparknavigationdraweritem.md) |
| 0.30 | 1 | [SparkChipSelectable](spark-sparkchipselectable.md) |
| 0.30 | 1 | [SparkTab](spark-sparktab.md) |
| 0.31 | 1 | [RadioButton](spark-radiobutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/icons/IconButton.kt`
- Read on 2026-12-02
- Fingerprint `863ec39eb302`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
