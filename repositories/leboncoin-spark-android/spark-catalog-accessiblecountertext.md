---
component: leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/animation/AnimationExamples.kt:AccessibleCounterText
name: AccessibleCounterText
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 60.43
dimensions:
  accessibility: 1
  api-design: 1
  code-quality: 0.8992
  composition: 0.75
  dependencies: 1
  documentation: 0.2857
  i18n: null
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0
  token-compliance: 0.4
  versioning: null
findings: 10
failing:
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-documentation
  - small-files
  - state-coverage
  - test-existence
  - typography-tokens
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/meter/circular/CircularMeterScope.kt:Content
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/rating/RatingLong.kt:RatingFull
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/chips/ChipOutlined.kt:ChipOutlined
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/chips/ChipTinted.kt:ChipTinted
  - leboncoin/spark-android#spark-core/src/commonMain/kotlin/com/adevinta/spark/components/spacer/Spacers.kt:Spacer
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: f7bc7cb5f963
---

# AccessibleCounterText

[← all components](../../README.md) · 60.4 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title AccessibleCounterText
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["AccessibleCounterText"]{1.000, 0.400, 1.000, 0.286, 0.000, 0.333, 0.899, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 2 | 40%, below threshold |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 2 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 90% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 19 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: text, modifier, style. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typography tokens | Design Token Compliance | 0% | Every typography value that a design token could carry comes from one. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| File size | Code Quality | 40% | The component is small enough to read in one sitting. | The component is 663 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
AnimatedCounterText  liveRegion="(dynamic)"  ·  clearAndSetSemantics="true"  ·  1 styles
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [AnimatedCounterText](spark-animatedcountertext.md) | — | 83.7 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [CounterBasicExample](spark-catalog-counterbasicexample.md) | 51.6 |
| [CounterFormattedExample](spark-catalog-counterformattedexample.md) | 51.6 |

## How it compares

```mermaid
quadrantChart
    title AccessibleCounterText
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    AccessibleCounterText: [0.93, 0.50] radius: 8, color: #1a7f37
    Content: [0.82, 0.77]
    RatingFull: [0.51, 0.90]
    ChipOutlined +1 tied: [0.48, 0.87]
    Spacer: [0.44, 0.62]
    RatingSimpleLarge: [0.32, 0.86]
    SparkUIIcon: [0.25, 0.84]
    Circular: [0.24, 0.80]
    RatingSimple: [0.08, 0.86]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.21 | 1 | [Content](spark-content.md) |
| 0.23 | 1 | [RatingFull](spark-ratingfull.md) |
| 0.23 | 2 | [ChipOutlined](spark-chipoutlined.md), [ChipTinted](spark-chiptinted.md) |
| 0.24 | 1 | [Spacer](spark-core-spacer.md) |
| 0.24 | 1 | [RatingSimpleLarge](spark-ratingsimplelarge.md) |
| 0.25 | 1 | [SparkUIIcon](../leboncoin-spark-ios/spark-sparkuiicon.md) |
| 0.25 | 1 | [Circular](spark-circular.md) |
| 0.26 | 1 | [RatingSimple](spark-ratingsimple.md) |
| 0.26 | 1 | [Equation](../tusen-ai-naive-ui/naive-ui-equation.md) |
| 0.26 | 1 | [ProgressbarIndeterminate](spark-progressbarindeterminate.md) |
| 0.27 | 1 | [Spinner](spark-spinner.md) |
| 0.27 | 1 | [TabsPanel](../mui-base-ui/base-ui-react-tabspanel.md) |
| 0.27 | 1 | [LinearProgressIndicatorIndeterminate](spark-linearprogressindicatorindeterminate.md) |
| 0.27 | 1 | [ChipDashed](spark-chipdashed.md) |
| 0.27 | 3 | [FileUploadPreviewPDFViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](spark-catalog-navigationtrackingsideeffect.md) |
| 0.27 | 1 | [PopoverContent](../huntabyte-bits-ui/docs-popovercontent.md) |
| 0.27 | 2 | [PropsBindableBadge](../huntabyte-bits-ui/docs-propsbindablebadge.md), [PropsRequiredBadge](../huntabyte-bits-ui/docs-propsrequiredbadge.md) |
| 0.27 | 1 | [SparkUIProgressBarIndeterminate](../leboncoin-spark-ios/spark-sparkuiprogressbarindeterminate.md) |
| 0.27 | 1 | [CircularProgressIndicator](spark-circularprogressindicator.md) |
| 0.27 | 1 | [Progressbar](spark-progressbar.md) |
| 0.27 | 1 | [LinearProgressIndicator](spark-linearprogressindicator.md) |
| 0.28 | 3 | [ScrollAreaScrollbarAuto](../huntabyte-bits-ui/bits-ui-scrollareascrollbarauto.md), [ScrollAreaScrollbarHover](../huntabyte-bits-ui/bits-ui-scrollareascrollbarhover.md), [ScrollAreaScrollbarScroll](../huntabyte-bits-ui/bits-ui-scrollareascrollbarscroll.md) |
| 0.28 | 1 | [TabsTab](../mui-base-ui/base-ui-react-tabstab.md) |
| 0.28 | 1 | [MenubarMenu](../huntabyte-bits-ui/bits-ui-menubarmenu.md) |
| 0.28 | 1 | [HOC](../storybookjs-storybook/storybook-addon-docs-hoc.md) |
| 0.28 | 1 | [NavigationMenuItem](../mui-base-ui/base-ui-react-navigationmenuitem.md) |
| 0.28 | 2 | [ScrollAreaScrollbarX](../huntabyte-bits-ui/bits-ui-scrollareascrollbarx.md), [ScrollAreaScrollbarY](../huntabyte-bits-ui/bits-ui-scrollareascrollbary.md) |
| 0.28 | 1 | [MyCustomElement](../tailwindlabs-headlessui/playground-react-mycustomelement.md) |
| 0.28 | 5 | [CheckboxInput](../huntabyte-bits-ui/bits-ui-checkboxinput.md), [DateFieldHiddenInput](../huntabyte-bits-ui/bits-ui-datefieldhiddeninput.md), [RadioGroupInput](../huntabyte-bits-ui/bits-ui-radiogroupinput.md), [RatingGroupInput](../huntabyte-bits-ui/bits-ui-ratinggroupinput.md), [SwitchInput](../huntabyte-bits-ui/bits-ui-switchinput.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/animation/AnimationExamples.kt`
- Read on 2026-12-02
- Fingerprint `f7bc7cb5f963`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
