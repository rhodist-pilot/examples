---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/progressbar/Progressbar.kt:SparkProgressbar
name: SparkProgressbar
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 67.54
dimensions:
  accessibility: null
  api-design: 0.8333
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.375
  i18n: null
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0.86
  token-compliance: 0.3333
  versioning: null
findings: 9
failing:
  - boolean-input-hygiene
  - color-tokens
  - component-description
  - composed-content
  - few-runtime-dependencies
  - input-documentation
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/progress/LinearProgressIndicator.kt:SparkLinearProgressIndicator
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/progress/CircularProgressIndicator.kt:SparkCircularProgressIndicator
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/progressbar/Progressbar.kt:Progressbar
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/progress/LinearProgressIndicator.kt:LinearProgressIndicator
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/progress/CircularProgressIndicator.kt:CircularProgressIndicator
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 0efb414be428
---

# SparkProgressbar

[← all components](../../README.md) · 67.5 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title SparkProgressbar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["SparkProgressbar"]{0.333, 0.833, 0.375, 0.860, 0.333, 1.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 2 | 33%, below threshold |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Boolean inputs | API Design | 0% | Booleans that describe one choice between states are a single input listing the states. | Replace mutually exclusive boolean inputs with a single enum: isIndeterminate / isRounded. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: progress, isIndeterminate, isRounded, intent, modifier. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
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

2 elements, nested 1 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
MaterialProgressbar  when isIndeterminate is true  ·  1 styles
MaterialProgressbar  when isIndeterminate is false  ·  1 styles
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| MaterialProgressbar | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Progressbar](spark-progressbar.md) | 87.3 |
| [ProgressbarIndeterminate](spark-progressbarindeterminate.md) | 87.3 |

## How it compares

```mermaid
quadrantChart
    title SparkProgressbar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkProgressbar: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkLinearProgressIndicator: [0.82, 0.84]
    SparkCircularProgressIndicator: [0.44, 0.82]
    Progressbar: [0.27, 0.88]
    LinearProgressIndicator: [0.18, 0.90]
    CircularProgressIndicator: [0.18, 0.88]
    ProgressbarIndeterminate: [0.17, 0.88]
    Spinner: [0.09, 0.90]
    LinearProgressIndicatorIndeterminate: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.07 | 1 | [SparkLinearProgressIndicator](spark-sparklinearprogressindicator.md) |
| 0.14 | 1 | [SparkCircularProgressIndicator](spark-sparkcircularprogressindicator.md) |
| 0.17 | 1 | [Progressbar](spark-progressbar.md) |
| 0.19 | 1 | [LinearProgressIndicator](spark-linearprogressindicator.md) |
| 0.19 | 1 | [CircularProgressIndicator](spark-circularprogressindicator.md) |
| 0.19 | 1 | [ProgressbarIndeterminate](spark-progressbarindeterminate.md) |
| 0.21 | 1 | [Spinner](spark-spinner.md) |
| 0.21 | 1 | [LinearProgressIndicatorIndeterminate](spark-linearprogressindicatorindeterminate.md) |
| 0.23 | 1 | [Icon](spark-core-icon.md) |
| 0.24 | 1 | [Spacer](spark-core-spacer.md) |
| 0.24 | 3 | [TagFilled](spark-tagfilled.md), [TagOutlined](spark-tagoutlined.md), [TagTinted](spark-tagtinted.md) |
| 0.24 | 1 | [Ai](spark-ai.md) |
| 0.25 | 2 | [SegmentedGauge](spark-segmentedgauge.md), [SegmentedGaugeShort](spark-segmentedgaugeshort.md) |
| 0.25 | 1 | [TextFieldIcon](spark-textfieldicon.md) |
| 0.25 | 1 | [SparkTag](spark-sparktag.md) |
| 0.26 | 1 | [UserAvatar](spark-useravatar.md) |
| 0.26 | 1 | [PopperContent](../huntabyte-bits-ui/bits-ui-poppercontent.md) |
| 0.26 | 1 | [ScrollAreaScrollbarVisible](../huntabyte-bits-ui/bits-ui-scrollareascrollbarvisible.md) |
| 0.26 | 1 | [Badge](spark-badge.md) |
| 0.26 | 1 | [SparkSpinner](spark-sparkspinner.md) |
| 0.27 | 1 | [ButtonImageView](../leboncoin-spark-ios/sparkcomponentbutton-buttonimageview.md) |
| 0.27 | 3 | [FileUploadPreviewPDFViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](spark-catalog-navigationtrackingsideeffect.md) |
| 0.27 | 1 | [IconDemoScreen](spark-catalog-icondemoscreen.md) |
| 0.27 | 1 | [PopoverContent](../huntabyte-bits-ui/docs-popovercontent.md) |
| 0.28 | 2 | [PropsBindableBadge](../huntabyte-bits-ui/docs-propsbindablebadge.md), [PropsRequiredBadge](../huntabyte-bits-ui/docs-propsrequiredbadge.md) |
| 0.28 | 1 | [SparkUIIcon](../leboncoin-spark-ios/spark-sparkuiicon.md) |
| 0.28 | 1 | [FileUploadPreviewWebViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewwebviewer.md) |
| 0.28 | 1 | [HOC](../storybookjs-storybook/storybook-addon-docs-hoc.md) |
| 0.28 | 1 | [MenubarMenu](../huntabyte-bits-ui/bits-ui-menubarmenu.md) |
| 0.28 | 1 | [PermanentDrawerSheet](spark-permanentdrawersheet.md) |
| 0.28 | 3 | [ScrollAreaScrollbarAuto](../huntabyte-bits-ui/bits-ui-scrollareascrollbarauto.md), [ScrollAreaScrollbarHover](../huntabyte-bits-ui/bits-ui-scrollareascrollbarhover.md), [ScrollAreaScrollbarScroll](../huntabyte-bits-ui/bits-ui-scrollareascrollbarscroll.md) |
| 0.28 | 1 | [CheckboxInput](../huntabyte-bits-ui/bits-ui-checkboxinput.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/progressbar/Progressbar.kt`
- Read on 2026-12-02
- Fingerprint `0efb414be428`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
