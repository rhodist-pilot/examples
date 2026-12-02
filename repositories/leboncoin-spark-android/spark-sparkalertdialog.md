---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/dialog/AlertDialog.kt:SparkAlertDialog
name: SparkAlertDialog
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 62.96
dimensions:
  accessibility: 0.3333
  api-design: 0.7945
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.375
  i18n: 0
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 0.25
  versioning: null
findings: 12
failing:
  - border-tokens
  - color-tokens
  - component-description
  - few-inputs
  - few-runtime-dependencies
  - focus-management
  - input-documentation
  - input-naming
  - locale-aware-formatting
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/dialog/AlertDialog.kt:AlertDialog
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/menu/DropdownMenu.kt:DropdownMenu
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/navigation/NavigationRail.kt:SparkNavigationRail
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/card/Card.kt:HighlightOutlined
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/list/ListItem.kt:ListItem
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 72e5b5ec8756
---

# SparkAlertDialog

[← all components](../../README.md) · 63.0 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title SparkAlertDialog
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SparkAlertDialog"]{0.333, 0.250, 0.794, 0.375, 0.892, 0.333, 1.000, 1.000, 0.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 0 of 1 · 1 could not be checked | 33%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 3 | 25%, below threshold |
| API Design | 0.10 | 70% | 3 of 5 | 79% |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onDismissRequest, confirmButton, modifier, dismissButton, icon, title, text, shape, containerColor, iconContentColor, titleContentColor, textContentColor, tonalElevation, properties. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input naming | API Design | 17% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: confirmButton (slot), dismissButton (slot), icon (slot), title (slot), text (slot). |
| Focus management | Accessibility | 33% | A component that shows and hides content moves focus into it when it opens, keeps focus inside while it is open, and returns focus when it closes. | Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Input count | API Design | 60% | The component takes few enough inputs to be understood at a glance. | The component takes 14 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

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
AlertDialog  2 styles
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [AlertDialog](spark-alertdialog.md) | 71.4 |

## How it compares

```mermaid
quadrantChart
    title SparkAlertDialog
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkAlertDialog: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog: [0.82, 0.67]
    DropdownMenu: [0.24, 0.81]
    SparkNavigationRail: [0.18, 0.67]
    HighlightOutlined: [0.15, 0.56]
    ListItem +1 tied: [0.12, 0.90]
    SegmentedGauge +1 tied: [0.09, 0.72]
    OutlinedCard: [0.08, 0.73]
    HighlightElevated +1 tied: [0.08, 0.64]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [AlertDialog](spark-alertdialog.md) |
| 0.29 | 1 | [DropdownMenu](spark-dropdownmenu.md) |
| 0.30 | 1 | [SparkNavigationRail](spark-sparknavigationrail.md) |
| 0.31 | 1 | [HighlightOutlined](spark-highlightoutlined.md) |
| 0.31 | 2 | [ListItem](spark-listitem.md), [SparkListItem](spark-sparklistitem.md) |
| 0.32 | 2 | [SegmentedGauge](spark-segmentedgauge.md), [SegmentedGaugeShort](spark-segmentedgaugeshort.md) |
| 0.32 | 1 | [OutlinedCard](spark-outlinedcard.md) |
| 0.32 | 2 | [HighlightElevated](spark-highlightelevated.md), [HighlightFlat](spark-highlightflat.md) |
| 0.32 | 1 | [Outlined](spark-outlined.md) |
| 0.32 | 3 | [TagFilled](spark-tagfilled.md), [TagOutlined](spark-tagoutlined.md), [TagTinted](spark-tagtinted.md) |
| 0.32 | 5 | [DismissibleDrawerSheet](spark-dismissibledrawersheet.md), [ModalDrawerSheet](spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](spark-sparkpermanentdrawersheet.md) |
| 0.32 | 1 | [Card](spark-main-kotlin-com-adevinta-spark-components-card-card-9adf4dc7-card.md) |
| 0.32 | 1 | [Scaffold](spark-scaffold.md) |
| 0.33 | 1 | [ElevatedCard](spark-elevatedcard.md) |
| 0.33 | 1 | [SparkTag](spark-sparktag.md) |
| 0.33 | 1 | [SparkAvatarCompany](spark-sparkavatarcompany.md) |
| 0.33 | 1 | [SparkAvatarUser](spark-sparkavataruser.md) |
| 0.33 | 1 | [SparkUserAvatar](spark-sparkuseravatar.md) |
| 0.34 | 2 | [CenterAlignedTopAppBar](spark-centeralignedtopappbar.md), [TopAppBar](spark-topappbar.md) |
| 0.34 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.34 | 1 | [Ai](spark-ai.md) |
| 0.34 | 1 | [BottomAppBar](spark-bottomappbar.md) |
| 0.34 | 2 | [Elevated](spark-elevated.md), [Flat](spark-flat.md) |
| 0.34 | 1 | [Vertical](spark-vertical.md) |
| 0.35 | 1 | [PermanentDrawerSheet](spark-permanentdrawersheet.md) |
| 0.35 | 1 | [ModalNavigationDrawer](spark-modalnavigationdrawer.md) |
| 0.35 | 1 | [SparkCard](spark-sparkcard.md) |
| 0.35 | 1 | [Illustration](spark-illustration.md) |
| 0.36 | 1 | [NavigationBar](spark-navigationbar.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/dialog/AlertDialog.kt`
- Read on 2026-12-02
- Fingerprint `72e5b5ec8756`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
