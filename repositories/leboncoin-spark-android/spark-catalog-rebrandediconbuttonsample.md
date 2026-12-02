---
component: leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/buttons/RebrandedIconButtonsExamples.kt:RebrandedIconButtonSample
name: RebrandedIconButtonSample
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 60.34
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - input-naming
  - state-coverage
  - style-overrides
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/buttons/ButtonsExamples.kt:ButtonSample
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/buttons/IconButtonsExamples.kt:IconButtonSample
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/buttons/RebrandedButtonsExamples.kt:RebrandedButtonSample
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/toggles/IconToggleButtonsExamples.kt:IconToggleButtonSample
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/tags/TagsExamples.kt:TagSample
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 265b5f80cdd7
---

# RebrandedIconButtonSample

[← all components](../../README.md) · 60.3 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title RebrandedIconButtonSample
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["RebrandedIconButtonSample"]{1.000, 0.600, 0.071, 0.000, 0.333, 1.000, 1.000, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 11 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 19 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: button. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: button (slot). |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read what the component renders.** Rhodist could not work out from the source code what the component renders, usually because it is built in a way Rhodist cannot follow yet. The checks that look at what it renders are left out rather than passed. Left out: Semantic elements (Accessibility), Valid roles (Accessibility), Required annotations (Accessibility), Defined annotations (Accessibility), Annotation values (Accessibility), Exposed controls (Accessibility), Labels from the page (Accessibility), Button names (Accessibility), Link names (Accessibility), Form field names (Accessibility), Image names (Accessibility).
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

## Measures the same as

Rhodist measured this component as identical to 3 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [ButtonSample](spark-catalog-buttonsample.md) | identical |
| [IconButtonSample](spark-catalog-iconbuttonsample.md) | identical |
| [RebrandedButtonSample](spark-catalog-rebrandedbuttonsample.md) | identical |

Where Rhodist could not read what a component renders, the match is based on the rest — its inputs, styles and package — so it means less.

## How it compares

```mermaid
quadrantChart
    title RebrandedIconButtonSample
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RebrandedIconButtonSample +3 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    IconToggleButtonSample +1 tied: [0.82, 0.50]
    MemoChildren +1 tied: [0.42, 0.48]
    ContextIsolator: [0.31, 0.77]
    SpinnerPreview: [0.29, 0.90]
    EmphasizeDim1 +7 tied: [0.22, 0.60]
    SparkTenantTheme: [0.17, 0.52]
    PortalConsumer: [0.11, 0.70]
    PopoverSample: [0.08, 0.42]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 3 | [ButtonSample](spark-catalog-buttonsample.md), [IconButtonSample](spark-catalog-iconbuttonsample.md), [RebrandedButtonSample](spark-catalog-rebrandedbuttonsample.md) |
| 0.12 | 2 | [IconToggleButtonSample](spark-catalog-icontogglebuttonsample.md), [TagSample](spark-catalog-tagsample.md) |
| 0.15 | 2 | [MemoChildren](../react-component-dialog/rc-component-dialog-memochildren.md), [PopupContent](../react-component-trigger/rc-component-trigger-popupcontent.md) |
| 0.16 | 1 | [ContextIsolator](../ant-design-ant-design/antd-contextisolator.md) |
| 0.16 | 1 | [SpinnerPreview](spark-spinnerpreview.md) |
| 0.16 | 8 | [EmphasizeDim1](spark-core-emphasizedim1.md), [EmphasizeDim2](spark-core-emphasizedim2.md), [EmphasizeDim3](spark-core-emphasizedim3.md), [EmphasizeDim4](spark-core-emphasizedim4.md), [EmphasizeDim5](spark-core-emphasizedim5.md), [EmphasizeDisable](spark-core-emphasizedisable.md) and 2 more |
| 0.17 | 1 | [SparkTenantTheme](spark-catalog-sparktenanttheme.md) |
| 0.17 | 1 | [PortalConsumer](../huntabyte-bits-ui/bits-ui-portalconsumer.md) |
| 0.17 | 1 | [PopoverSample](spark-catalog-popoversample.md) |
| 0.17 | 1 | [FloatingLayer](../huntabyte-bits-ui/bits-ui-floatinglayer.md) |
| 0.18 | 1 | [Pressable](../adobe-react-spectrum/react-aria-interactions-pressable.md) |
| 0.19 | 3 | [ButtonUISpinner](../leboncoin-spark-ios/spark-buttonuispinner.md), [IconButtonUIView](../leboncoin-spark-ios/spark-iconbuttonuiview.md), [SegmentedGaugeSegmentMarkerUIView](../leboncoin-spark-ios/spark-segmentedgaugesegmentmarkeruiview.md) |
| 0.19 | 9 | [AppCss](../huntabyte-bits-ui/docs-appcss.md), [Fragment](../sveltejs-svelte/svelte-fragment.md), [IsUsingKeyboardTest](../sveltejs-kit/tests-isusingkeyboardtest.md), [Legacy](../sveltejs-svelte/svelte-legacy.md), [PortalWrapper](../react-component-util/rc-component-util-portalwrapper.md), [Render](../sveltejs-svelte/svelte-render.md) and 3 more |
| 0.19 | 3 | [ColorSample](spark-catalog-colorsample.md), [DirectiveTestHost](../angular-angular/angular-core-directivetesthost.md), [Src](../sveltejs-language-tools/svelte-check-src.md) |
| 0.19 | 1 | [DraggableCore](../react-grid-layout-react-draggable/react-draggable-draggablecore.md) |
| 0.20 | 1 | [DefaultRenderEmpty](../ant-design-ant-design/antd-defaultrenderempty.md) |
| 0.20 | 1 | [SwitchCardPreviewContent](spark-switchcardpreviewcontent.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 9. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/buttons/RebrandedIconButtonsExamples.kt`
- Read on 2026-12-02
- Fingerprint `265b5f80cdd7`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
