---
component: leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/buttons/RebrandedButtonsConfigurator.kt:ConfiguredRebrandedButton
name: ConfiguredRebrandedButton
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 68.77
dimensions:
  accessibility: null
  api-design: 0.8571
  code-quality: 0.9875
  composition: 0.75
  dependencies: 1
  documentation: 0.375
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 9
failing:
  - boolean-input-hygiene
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-documentation
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/card/CardConfigurator.kt:ConfiguredCard
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/component/ComponentItem.kt:ComponentItem
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/buttons/RebrandedIconButtonsConfigurator.kt:ConfiguredRebrandedIconButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/chips/Chip.kt:Chip
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/chips/Chip.kt:ChipSelectable
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: fdee99a54e7c
---

# ConfiguredRebrandedButton

[← all components](../../README.md) · 68.8 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title ConfiguredRebrandedButton
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ConfiguredRebrandedButton"]{1.000, 0.857, 0.375, 0.000, 0.333, 0.988, 1.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 86% |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 99% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Boolean inputs | API Design | 0% | Booleans that describe one choice between states are a single input listing the states. | Replace mutually exclusive boolean inputs with a single enum: isLoading / isEnabled. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 19 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, style, buttonText, onClick, isLoading, size, isEnabled, icon, iconSide. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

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

No elements. Rhodist read the component, and it renders nothing itself, like a provider or a component that only adds behavior.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title ConfiguredRebrandedButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ConfiguredRebrandedButton: [0.93, 0.50] radius: 8, color: #1a7f37
    ConfiguredCard: [0.82, 0.49]
    ComponentItem: [0.72, 0.45]
    ConfiguredRebrandedIconButton: [0.52, 0.22]
    Chip: [0.41, 0.90]
    ChipSelectable: [0.23, 0.87]
    Progressbar: [0.16, 0.83]
    WaFormatNumber: [0.14, 0.72]
    ChipDashed: [0.08, 0.85]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [ConfiguredCard](spark-catalog-configuredcard.md) |
| 0.25 | 1 | [ComponentItem](spark-catalog-componentitem.md) |
| 0.27 | 1 | [ConfiguredRebrandedIconButton](spark-catalog-configuredrebrandediconbutton.md) |
| 0.28 | 1 | [Chip](spark-chip.md) |
| 0.30 | 1 | [ChipSelectable](spark-chipselectable.md) |
| 0.31 | 1 | [Progressbar](spark-progressbar.md) |
| 0.31 | 1 | [WaFormatNumber](../shoelace-style-webawesome/awesome-me-webawesome-waformatnumber.md) |
| 0.32 | 1 | [ChipDashed](spark-chipdashed.md) |
| 0.32 | 1 | [ProgressTracker](spark-progresstracker.md) |
| 0.32 | 1 | [Spinner](spark-spinner.md) |
| 0.32 | 1 | [LinearProgressIndicator](spark-linearprogressindicator.md) |
| 0.32 | 1 | [ProgressbarIndeterminate](spark-progressbarindeterminate.md) |
| 0.32 | 1 | [WaFormatBytes](../shoelace-style-webawesome/awesome-me-webawesome-waformatbytes.md) |
| 0.33 | 1 | [CircularProgressIndicator](spark-circularprogressindicator.md) |
| 0.33 | 2 | [ChipOutlined](spark-chipoutlined.md), [ChipTinted](spark-chiptinted.md) |
| 0.33 | 2 | [MainButton · spark-catalog](spark-catalog-configurator-samples-modal-modalconfigurator-1eca462f-mainbutton.md), [SupportButton · spark-catalog](spark-catalog-configurator-samples-modal-modalconfigurator-1eca462f-supportbutton.md) |
| 0.33 | 1 | [NavHostSpark](spark-catalog-navhostspark.md) |
| 0.33 | 1 | [WaAvatar](../shoelace-style-webawesome/awesome-me-webawesome-waavatar.md) |
| 0.34 | 1 | [LinearProgressIndicatorIndeterminate](spark-linearprogressindicatorindeterminate.md) |
| 0.34 | 1 | [ConfiguredHighlightedCard](spark-catalog-configuredhighlightedcard.md) |
| 0.34 | 1 | [SpinnerPreview](spark-spinnerpreview.md) |
| 0.34 | 1 | [RatingSimpleLarge](spark-ratingsimplelarge.md) |
| 0.34 | 1 | [BadgeIntentPreview](spark-badgeintentpreview.md) |
| 0.34 | 2 | [MainButton · spark-catalog](spark-catalog-catalog-examples-samples-dialog-modal-modalsample-9ccf9745-mainbutton.md), [SupportButton · spark-catalog](spark-catalog-catalog-examples-samples-dialog-modal-modalsample-9ccf9745-supportbutton.md) |
| 0.34 | 1 | [Badge](spark-badge.md) |
| 0.34 | 1 | [WaFormatDate](../shoelace-style-webawesome/awesome-me-webawesome-waformatdate.md) |
| 0.35 | 1 | [IconExampleScreen](spark-catalog-iconexamplescreen.md) |
| 0.35 | 1 | [RatingSimple](spark-ratingsimple.md) |
| 0.35 | 1 | [ButtonSingleSelect](spark-buttonsingleselect.md) |
| 0.35 | 3 | [Layout.Content](../ant-design-ant-design/antd-layout-content.md), [Layout.Footer](../ant-design-ant-design/antd-layout-footer.md), [Layout.Header](../ant-design-ant-design/antd-layout-header.md) |
| 0.35 | 1 | [FileUploadSingleButton](spark-fileuploadsinglebutton.md) |
| 0.35 | 2 | [AccordionPanel](../mui-base-ui/base-ui-react-accordionpanel.md), [CollapsiblePanel](../mui-base-ui/base-ui-react-collapsiblepanel.md) |
| 0.35 | 1 | [FilterDropdownInput](../mui-base-ui/base-ui-react-filterdropdowninput.md) |
| 0.36 | 1 | [SparkProgressbar](spark-sparkprogressbar.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/buttons/RebrandedButtonsConfigurator.kt`
- Read on 2026-12-02
- Fingerprint `fdee99a54e7c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
