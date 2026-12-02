---
component: sveltejs/kit#tests/src/tests/checkbox/checkbox-external-form-test.svelte:CheckboxExternalFormTest
name: CheckboxExternalFormTest
repository: sveltejs/kit
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 77.53
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 1
  resilience: 1
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - input-documentation
  - state-coverage
  - style-overrides
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - sveltejs/kit#tests/src/tests/separator/separator-test.svelte:SeparatorTest
  - sveltejs/kit#tests/src/tests/tooltip/tooltip-singleton-test.svelte:TooltipSingletonTest
  - sveltejs/kit#tests/src/tests/dialog/dialog-single-focusable-test.svelte:DialogSingleFocusableTest
  - sveltejs/kit#tests/src/tests/tooltip/tooltip-tether-gap-test.svelte:TooltipTetherGapTest
  - sveltejs/kit#tests/src/tests/label/label-test.svelte:LabelTest
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 5863a13cef06
---

# CheckboxExternalFormTest

[← all components](../../README.md) · 77.5 · svelte · sveltejs/kit

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title CheckboxExternalFormTest
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["CheckboxExternalFormTest"]{1.000, 0.800, 0.000, 0.800, 1.000, 1.000, 1.000, 1.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 3 of 3 · 1 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onFormSubmit. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
main
├─ form           onsubmit
└─ Checkbox.Root
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Checkbox.Root | `bits-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title CheckboxExternalFormTest
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CheckboxExternalFormTest: [0.93, 0.50] radius: 8, color: #1a7f37
    SeparatorTest: [0.82, 0.27]
    TooltipSingletonTest: [0.60, 0.30]
    DialogSingleFocusableTest: [0.38, 0.30]
    TooltipTetherGapTest: [0.36, 0.28]
    LabelTest: [0.17, 0.16]
    DialogScrollbarGutterTest: [0.14, 0.30]
    TextSelectionLayerTest: [0.10, 0.13]
    SliderRangeTest: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [SeparatorTest](tests-separatortest.md) |
| 0.25 | 1 | [TooltipSingletonTest](tests-tooltipsingletontest.md) |
| 0.26 | 1 | [DialogSingleFocusableTest](tests-dialogsinglefocusabletest.md) |
| 0.26 | 1 | [TooltipTetherGapTest](tests-tooltiptethergaptest.md) |
| 0.27 | 1 | [LabelTest](tests-labeltest.md) |
| 0.27 | 1 | [DialogScrollbarGutterTest](tests-dialogscrollbarguttertest.md) |
| 0.27 | 1 | [TextSelectionLayerTest](tests-textselectionlayertest.md) |
| 0.28 | 1 | [SliderRangeTest](tests-sliderrangetest.md) |
| 0.28 | 1 | [TooltipSingletonForceMountTest](tests-tooltipsingletonforcemounttest.md) |
| 0.28 | 1 | [PaginationTest](tests-paginationtest.md) |
| 0.28 | 1 | [PopoverScrollJitterTest](tests-popoverscrolljittertest.md) |
| 0.28 | 1 | [DialogIntegrationTest](tests-dialogintegrationtest.md) |
| 0.29 | 1 | [TooltipSafePolygonIntermediateTargetTest](tests-tooltipsafepolygonintermediatetargettest.md) |
| 0.29 | 1 | [AspectRatioDemo](../huntabyte-bits-ui/docs-aspectratiodemo.md) |
| 0.29 | 1 | [DropdownMenuDemoTransition](../huntabyte-bits-ui/docs-dropdownmenudemotransition.md) |
| 0.29 | 3 | [AccordionDemoMultiple](../huntabyte-bits-ui/docs-accordiondemomultiple.md), [AccordionDemoSingle](../huntabyte-bits-ui/docs-accordiondemosingle.md), [SegmentedGaugeMarkedSegmentView](../leboncoin-spark-ios/sparkcomponentsegmentedgauge-segmentedgaugemarkedsegmentview.md) |
| 0.29 | 2 | [DialogOpenOnMountTest](tests-dialogopenonmounttest.md), [PopoverDemoTransition](../huntabyte-bits-ui/docs-popoverdemotransition.md) |
| 0.29 | 1 | [ToggleGroupDemo](../huntabyte-bits-ui/docs-togglegroupdemo.md) |
| 0.29 | 1 | [ButtonDemo](../huntabyte-bits-ui/docs-buttondemo.md) |
| 0.29 | 1 | [SliderManyStepsTest](tests-slidermanystepstest.md) |
| 0.29 | 3 | [FileUploadPreviewPDFViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](../leboncoin-spark-android/spark-catalog-navigationtrackingsideeffect.md) |
| 0.29 | 1 | [TooltipDemoTransition](../huntabyte-bits-ui/docs-tooltipdemotransition.md) |
| 0.29 | 1 | [CheckboxTest](tests-checkboxtest.md) |
| 0.29 | 1 | [AvatarTest](tests-avatartest.md) |
| 0.29 | 1 | [HomeToolbar](../huntabyte-bits-ui/docs-hometoolbar.md) |
| 0.29 | 1 | [SwitchTest](tests-switchtest.md) |
| 0.29 | 1 | [LightSwitch](../huntabyte-bits-ui/docs-lightswitch.md) |
| 0.29 | 1 | [AvatarDemo](../huntabyte-bits-ui/docs-avatardemo.md) |
| 0.29 | 1 | [DropdownMenuInitiallyOpenTest](tests-dropdownmenuinitiallyopentest.md) |
| 0.30 | 1 | [SelectDemoCustomAnchor](../huntabyte-bits-ui/docs-selectdemocustomanchor.md) |
| 0.30 | 1 | [AlertDialogReplaceContentTest](tests-alertdialogreplacecontenttest.md) |
| 0.30 | 1 | [DropdownMenuTooltipTriggerTest](tests-dropdownmenutooltiptriggertest.md) |
| 0.30 | 2 | [Form · next](../vercel-next-js/next-form.md), [Form · next](../vercel-next-js/next-form.md) |
| 0.30 | 1 | [MeterTest](tests-metertest.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `tests/src/tests/checkbox/checkbox-external-form-test.svelte`
- Read on 2026-12-02
- Fingerprint `5863a13cef06`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
