---
component: huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/config/components/bits-config.svelte:BitsConfig
name: BitsConfig
repository: huntabyte/bits-ui
origin: written
owner: Hunter Johnston
ownerSource: manifest
version: 2.22.0
score: 56.01
dimensions:
  accessibility: null
  api-design: 0.2
  code-quality: 0.9375
  composition: 0.625
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.8798
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - state-coverage
  - style-overrides
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/portal/portal.svelte:Portal
  - haruaki07/phosphor-svelte#lib/IconContext.svelte:IconContext
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/tabs/TabsExamples.kt:IconsTabsSample
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/textfields/DropdownExamples.kt:MultiSelectDropdown
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/tabs/TabsExamples.kt:ScrollableTabsSample
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: f0821e5fb1b6
---

# BitsConfig

[← all components](../../README.md) · 56.0 · svelte · huntabyte/bits-ui

**Author:** `Hunter Johnston` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title BitsConfig
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["BitsConfig"]{1.000, 0.200, 0.071, 0.000, 0.880, 0.938, 1.000, 0.000, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 4 | 20%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 88% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, defaultPortalTo, defaultLocale, dir. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 4 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: children, defaultPortalTo, defaultLocale, dir. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
slot  slot: default
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [PortalDemo](docs-portaldemo.md) | 61.5 |
| [BitsConfigTest](../sveltejs-kit/tests-bitsconfigtest.md) | 69.0 |
| [BitsConfigDirectionTest](../sveltejs-kit/tests-bitsconfigdirectiontest.md) | 70.3 |
| [MenuSubDirectionTest](../sveltejs-kit/tests-menusubdirectiontest.md) | 73.9 |

## How it compares

```mermaid
quadrantChart
    title BitsConfig
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    BitsConfig: [0.93, 0.50] radius: 8, color: #1a7f37
    Portal: [0.82, 0.49]
    IconContext: [0.79, 0.53]
    IconsTabsSample +4 tied: [0.78, 0.53]
    Example: [0.75, 0.61]
    ConfiguratorComponentScreen: [0.52, 0.61]
    TooltipProvider: [0.27, 0.59]
    CheckboxCardImageContentExample: [0.21, 0.59]
    SparkUIProgressBarIndeterminate: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.12 | 1 | [Portal](bits-ui-portal.md) |
| 0.13 | 1 | [IconContext](../haruaki07-phosphor-svelte/i/phosphor-svelte-iconcontext.md) |
| 0.13 | 5 | [IconsTabsSample](../leboncoin-spark-android/spark-catalog-iconstabssample.md), [MultiSelectDropdown · spark-catalog](../leboncoin-spark-android/spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-multiselectdropdown.md), [ScrollableTabsSample](../leboncoin-spark-android/spark-catalog-scrollabletabssample.md), [TabSimpleSample](../leboncoin-spark-android/spark-catalog-tabsimplesample.md), [TabWithBadgeSample](../leboncoin-spark-android/spark-catalog-tabwithbadgesample.md) |
| 0.13 | 1 | [Example](../leboncoin-spark-android/spark-catalog-example.md) |
| 0.14 | 1 | [ConfiguratorComponentScreen](../leboncoin-spark-android/spark-catalog-configuratorcomponentscreen.md) |
| 0.16 | 1 | [TooltipProvider](bits-ui-tooltipprovider.md) |
| 0.16 | 1 | [CheckboxCardImageContentExample](../leboncoin-spark-android/spark-catalog-checkboxcardimagecontentexample.md) |
| 0.17 | 1 | [SparkUIProgressBarIndeterminate](../leboncoin-spark-ios/spark-sparkuiprogressbarindeterminate.md) |
| 0.17 | 1 | [FloatingLayerAnchor](bits-ui-floatinglayeranchor.md) |
| 0.18 | 3 | [AccordionDemoMultiple](docs-accordiondemomultiple.md), [AccordionDemoSingle](docs-accordiondemosingle.md), [SegmentedGaugeMarkedSegmentView](../leboncoin-spark-ios/sparkcomponentsegmentedgauge-segmentedgaugemarkedsegmentview.md) |
| 0.18 | 1 | [EscapeLayer](bits-ui-escapelayer.md) |
| 0.18 | 2 | [StepperAnimateScenario](../leboncoin-spark-android/spark-catalog-stepperanimatescenario.md), [StepperInputAnimateScenario](../leboncoin-spark-android/spark-catalog-stepperinputanimatescenario.md) |
| 0.18 | 1 | [Blueprint](docs-blueprint.md) |
| 0.18 | 5 | [CustomItemsDropdown · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-examples-samples-text-dropdownexamples-5b36760d-customitemsdropdown.md), [CustomItemsDropdown · spark-catalog](../leboncoin-spark-android/spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-customitemsdropdown.md), [MultiSelectDropdown · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-examples-samples-text-dropdownexamples-5b36760d-multiselectdropdown.md), [SingleSelectDropdown · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-examples-samples-text-dropdownexamples-5b36760d-singleselectdropdown.md), [SingleSelectDropdown · spark-catalog](../leboncoin-spark-android/spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-singleselectdropdown.md) |
| 0.18 | 3 | [FileUploadPreviewPDFViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](../leboncoin-spark-android/spark-catalog-navigationtrackingsideeffect.md) |
| 0.18 | 1 | [ButtonDemo](docs-buttondemo.md) |
| 0.18 | 2 | [AlertDialog](bits-ui-alertdialog.md), [Dialog](bits-ui-dialog.md) |
| 0.18 | 1 | [PortalConsumer](bits-ui-portalconsumer.md) |
| 0.18 | 2 | [MenuSub](bits-ui-menusub.md), [Popover](bits-ui-popover.md) |
| 0.18 | 1 | [ContextMenu](bits-ui-contextmenu.md) |
| 0.18 | 1 | [FloatingLayer](bits-ui-floatinglayer.md) |
| 0.18 | 1 | [TextSelectionLayer](bits-ui-textselectionlayer.md) |
| 0.19 | 1 | [DropdownMenuDemoTransition](docs-dropdownmenudemotransition.md) |
| 0.19 | 2 | [DialogOpenOnMountTest](../sveltejs-kit/tests-dialogopenonmounttest.md), [PopoverDemoTransition](docs-popoverdemotransition.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/bits-ui/src/lib/bits/utilities/config/components/bits-config.svelte`
- Read on 2026-12-02
- Fingerprint `f0821e5fb1b6`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
