---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/icons/IconToggleButton.kt:FilledTonalIconToggleButton
name: FilledTonalIconToggleButton
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 86.02
dimensions:
  accessibility: 1
  api-design: 0.875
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
findings: 8
failing:
  - component-description
  - controlled-uncontrolled-support
  - few-runtime-dependencies
  - input-naming
  - state-coverage
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/icons/IconToggleButton.kt:FilledIconToggleButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/icons/IconToggleButton.kt:OutlinedIconToggleButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/icons/IconToggleButton.kt:IconToggleButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/Switch.kt:Card
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/Switch.kt:Standalone
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: ec5df3466598
---

# FilledTonalIconToggleButton

[← all components](../../README.md) · 86.0 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title FilledTonalIconToggleButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["FilledTonalIconToggleButton"]{1.000, 1.000, 0.875, 0.357, 0.892, 0.333, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 1 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 4 of 4 | 100% |
| API Design | 0.10 | 70% | 5 of 7 | 88% |
| Documentation | 0.10 | 70% | 2 of 6 | 36%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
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
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Input naming | API Design | 50% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: content (slot). |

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
MaterialFilledTonalIconToggleButton  toggleableState="(dynamic)"  ·  disabled="(dynamic)"  ·  1 styles
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| MaterialFilledTonalIconToggleButton | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [FilledIconToggleButton](spark-filledicontogglebutton.md) | identical |

## How it compares

```mermaid
quadrantChart
    title FilledTonalIconToggleButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FilledTonalIconToggleButton +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    OutlinedIconToggleButton: [0.82, 0.53]
    IconToggleButton: [0.59, 0.50]
    Card · spark: [0.42, 0.68]
    Standalone +1 tied: [0.40, 0.66]
    IconToggleButtonContrast +4 tied: [0.37, 0.66]
    SwitchLabelled: [0.25, 0.62]
    SparkSwitch: [0.11, 0.38]
    OutlinedCard: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [FilledIconToggleButton](spark-filledicontogglebutton.md) |
| 0.02 | 1 | [OutlinedIconToggleButton](spark-outlinedicontogglebutton.md) |
| 0.12 | 1 | [IconToggleButton](spark-icontogglebutton.md) |
| 0.20 | 1 | [Card · spark](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-card.md) |
| 0.20 | 2 | [Standalone](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md), [Switch](spark-switch.md) |
| 0.22 | 5 | [IconToggleButtonContrast](spark-icontogglebuttoncontrast.md), [IconToggleButtonFilled](spark-icontogglebuttonfilled.md), [IconToggleButtonGhost](spark-icontogglebuttonghost.md), [IconToggleButtonOutlined](spark-icontogglebuttonoutlined.md), [IconToggleButtonTinted](spark-icontogglebuttontinted.md) |
| 0.27 | 1 | [SwitchLabelled](spark-switchlabelled.md) |
| 0.33 | 1 | [SparkSwitch](spark-sparkswitch.md) |
| 0.34 | 1 | [OutlinedCard](spark-outlinedcard.md) |
| 0.34 | 1 | [Card · spark](spark-main-kotlin-com-adevinta-spark-components-card-card-9adf4dc7-card.md) |
| 0.34 | 1 | [ElevatedCard](spark-elevatedcard.md) |
| 0.35 | 1 | [SparkAvatarCompany](spark-sparkavatarcompany.md) |
| 0.36 | 1 | [SparkRangeSlider](spark-sparkrangeslider.md) |
| 0.36 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.36 | 2 | [Elevated](spark-elevated.md), [Flat](spark-flat.md) |
| 0.36 | 1 | [PermanentDrawerSheet](spark-permanentdrawersheet.md) |
| 0.36 | 1 | [SparkUserAvatar](spark-sparkuseravatar.md) |
| 0.36 | 1 | [RangeSlider](spark-rangeslider.md) |
| 0.36 | 1 | [DropdownMenu](spark-dropdownmenu.md) |
| 0.37 | 1 | [TextField](spark-textfield.md) |
| 0.37 | 2 | [HighlightElevated](spark-highlightelevated.md), [HighlightFlat](spark-highlightflat.md) |
| 0.37 | 2 | [FilledIconButton](spark-fillediconbutton.md), [FilledTonalIconButton](spark-filledtonaliconbutton.md) |
| 0.37 | 1 | [OutlinedIconButton](spark-outlinediconbutton.md) |
| 0.37 | 1 | [Outlined](spark-outlined.md) |
| 0.37 | 5 | [DismissibleDrawerSheet](spark-dismissibledrawersheet.md), [ModalDrawerSheet](spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](spark-sparkpermanentdrawersheet.md) |
| 0.37 | 1 | [Vertical](spark-vertical.md) |
| 0.38 | 1 | [Nudger](spark-nudger.md) |
| 0.38 | 1 | [TagFilled](spark-tagfilled.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/icons/IconToggleButton.kt`
- Read on 2026-12-02
- Fingerprint `ec5df3466598`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
