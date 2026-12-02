---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/fileupload/FileUploadButton.kt:FileUploadSingleButton
name: FileUploadSingleButton
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 82.42
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.2912
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 1
  versioning: null
findings: 8
failing:
  - component-description
  - few-runtime-dependencies
  - input-defaults
  - input-naming
  - state-coverage
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/fileupload/FileUploadButton.kt:FileUploadButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/fileupload/FileUpload.kt:ButtonSingleSelect
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/fileupload/FileUpload.kt:Button
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/segmentedcontrol/SegmentedControl.kt:Vertical
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/image/Illustration.kt:Illustration
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: a664a87a0e06
---

# FileUploadSingleButton

[← all components](../../README.md) · 82.4 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title FileUploadSingleButton
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["FileUploadSingleButton"]{1.000, 0.800, 0.291, 0.892, 0.333, 1.000, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 13 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 80% |
| Documentation | 0.10 | 70% | 2 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input naming | API Design | 50% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: buttonContent (slot). |
| Input defaults | API Design | 60% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read what the component renders.** Rhodist could not work out from the source code what the component renders, usually because it is built in a way Rhodist cannot follow yet. The checks that look at what it renders are left out rather than passed. Left out: Semantic elements (Accessibility), Valid roles (Accessibility), Required annotations (Accessibility), Defined annotations (Accessibility), Annotation values (Accessibility), Exposed controls (Accessibility), Labels from the page (Accessibility), Keyboard operability (Accessibility), Focus management (Accessibility), Button names (Accessibility), Link names (Accessibility), Form field names (Accessibility), Image names (Accessibility).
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
    title FileUploadSingleButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FileUploadSingleButton: [0.93, 0.50] radius: 8, color: #1a7f37
    FileUploadButton: [0.82, 0.10]
    ButtonSingleSelect: [0.46, 0.69]
    Button: [0.38, 0.27]
    Vertical: [0.13, 0.28]
    Illustration: [0.13, 0.63]
    Horizontal: [0.13, 0.28]
    DismissibleDrawerSheet +4 tied: [0.10, 0.26]
    TooltipBox: [0.08, 0.54]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.08 | 1 | [FileUploadButton](spark-fileuploadbutton.md) |
| 0.17 | 1 | [ButtonSingleSelect](spark-buttonsingleselect.md) |
| 0.19 | 1 | [Button](spark-com-adevinta-spark-components-fileupload-fileupload-49784061-button.md) |
| 0.25 | 1 | [Vertical](spark-vertical.md) |
| 0.25 | 1 | [Illustration](spark-illustration.md) |
| 0.25 | 1 | [Horizontal](spark-horizontal.md) |
| 0.26 | 5 | [DismissibleDrawerSheet](spark-dismissibledrawersheet.md), [ModalDrawerSheet](spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](spark-sparkpermanentdrawersheet.md) |
| 0.26 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.26 | 1 | [PermanentDrawerSheet](spark-permanentdrawersheet.md) |
| 0.26 | 1 | [SparkUserAvatar](spark-sparkuseravatar.md) |
| 0.27 | 1 | [ChipDashed](spark-chipdashed.md) |
| 0.27 | 2 | [ChipOutlined](spark-chipoutlined.md), [ChipTinted](spark-chiptinted.md) |
| 0.28 | 2 | [SegmentedGauge](spark-segmentedgauge.md), [SegmentedGaugeShort](spark-segmentedgaugeshort.md) |
| 0.28 | 3 | [TagFilled](spark-tagfilled.md), [TagOutlined](spark-tagoutlined.md), [TagTinted](spark-tagtinted.md) |
| 0.28 | 1 | [SparkTabGroup](spark-sparktabgroup.md) |
| 0.28 | 1 | [BottomAppBar](spark-bottomappbar.md) |
| 0.29 | 1 | [ModalNavigationDrawer](spark-modalnavigationdrawer.md) |
| 0.29 | 1 | [SparkNavigationRail](spark-sparknavigationrail.md) |
| 0.29 | 1 | [SparkAvatarCompany](spark-sparkavatarcompany.md) |
| 0.30 | 1 | [Highlight](../tusen-ai-naive-ui/naive-ui-highlight.md) |
| 0.30 | 1 | [TabGroup](spark-tabgroup.md) |
| 0.30 | 1 | [NavHostSpark](spark-catalog-navhostspark.md) |
| 0.30 | 1 | [SparkTag](spark-sparktag.md) |
| 0.30 | 2 | [MainButton](spark-catalog-configurator-samples-modal-modalconfigurator-1eca462f-mainbutton.md), [SupportButton](spark-catalog-configurator-samples-modal-modalconfigurator-1eca462f-supportbutton.md) |
| 0.30 | 1 | [DismissibleNavigationDrawer](spark-dismissiblenavigationdrawer.md) |
| 0.30 | 1 | [ConfiguredCard](spark-catalog-configuredcard.md) |
| 0.30 | 1 | [SegmentedControlImpl](spark-segmentedcontrolimpl.md) |
| 0.30 | 2 | [PermanentNavigationDrawer](spark-permanentnavigationdrawer.md), [SparkPermanentNavigationDrawer](spark-sparkpermanentnavigationdrawer.md) |
| 0.30 | 1 | [Chip](spark-chip.md) |
| 0.30 | 1 | [Ai](spark-ai.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/fileupload/FileUploadButton.kt`
- Read on 2026-12-02
- Fingerprint `a664a87a0e06`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
