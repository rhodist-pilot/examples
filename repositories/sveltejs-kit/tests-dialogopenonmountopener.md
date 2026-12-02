---
component: sveltejs/kit#tests/src/tests/dialog/dialog-open-on-mount-opener.svelte:DialogOpenOnMountOpener
name: DialogOpenOnMountOpener
repository: sveltejs/kit
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 73.76
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 1
  resilience: null
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - input-documentation
  - input-naming
  - state-coverage
  - style-overrides
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - huntabyte/bits-ui#docs/src/lib/components/code-renders/app-css.svelte:AppCss
  - sveltejs/svelte#src/compiler/phases/3-transform/client/visitors/Fragment.js:Fragment
  - sveltejs/kit#tests/src/tests/utilities/is-using-keyboard/is-using-keyboard-test.svelte:IsUsingKeyboardTest
  - sveltejs/svelte#src/compiler/legacy.js:Legacy
  - react-component/util#es/PortalWrapper.js:PortalWrapper
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 6d6cb943ccd4
---

# DialogOpenOnMountOpener

[← all components](../../README.md) · 73.8 · svelte · sveltejs/kit

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title DialogOpenOnMountOpener
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["DialogOpenOnMountOpener"]{1.000, 0.600, 0.000, 0.831, 1.000, 1.000, 1.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 4 of 4 | 100% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

4 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onmount. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: onmount (event). |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

No elements. Rhodist read the component, and it renders nothing itself, like a provider or a component that only adds behavior.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title DialogOpenOnMountOpener
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DialogOpenOnMountOpener: [0.93, 0.50] radius: 8, color: #1a7f37
    AppCss +8 tied: [0.82, 0.23]
    ColorSample: [0.80, 0.32]
    DirectiveTestHost +1 tied: [0.80, 0.15]
    DraggableCore: [0.71, 0.10]
    DefaultRenderEmpty: [0.64, 0.47]
    SwitchCardPreviewContent: [0.57, 0.60]
    ScrollLock: [0.28, 0.32]
    MockList +3 tied: [0.08, 0.43]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.16 | 9 | [AppCss](../huntabyte-bits-ui/docs-appcss.md), [Fragment](../sveltejs-svelte/svelte-fragment.md), [IsUsingKeyboardTest](tests-isusingkeyboardtest.md), [Legacy](../sveltejs-svelte/svelte-legacy.md), [PortalWrapper](../react-component-util/rc-component-util-portalwrapper.md), [Render](../sveltejs-svelte/svelte-render.md) and 3 more |
| 0.16 | 1 | [ColorSample](../leboncoin-spark-android/spark-catalog-colorsample.md) |
| 0.16 | 2 | [DirectiveTestHost](../angular-angular/angular-core-directivetesthost.md), [Src](../sveltejs-language-tools/svelte-check-src.md) |
| 0.17 | 1 | [DraggableCore](../react-grid-layout-react-draggable/react-draggable-draggablecore.md) |
| 0.17 | 1 | [DefaultRenderEmpty](../ant-design-ant-design/antd-defaultrenderempty.md) |
| 0.17 | 1 | [SwitchCardPreviewContent](../leboncoin-spark-android/spark-switchcardpreviewcontent.md) |
| 0.18 | 1 | [ScrollLock](../huntabyte-bits-ui/bits-ui-scrolllock.md) |
| 0.18 | 4 | [MockList](../react-component-virtual-list/rc-component-virtual-list-mocklist.md), [NumberFieldDecrement](../mui-base-ui/base-ui-react-numberfielddecrement.md), [NumberFieldIncrement](../mui-base-ui/base-ui-react-numberfieldincrement.md), [OperationNode](../react-component-tabs/rc-component-tabs-operationnode.md) |
| 0.18 | 1 | [BadgeIntentPreview](../leboncoin-spark-android/spark-badgeintentpreview.md) |
| 0.19 | 3 | [AccordionDemoMultiple](../huntabyte-bits-ui/docs-accordiondemomultiple.md), [AccordionDemoSingle](../huntabyte-bits-ui/docs-accordiondemosingle.md), [SegmentedGaugeMarkedSegmentView](../leboncoin-spark-ios/sparkcomponentsegmentedgauge-segmentedgaugemarkedsegmentview.md) |
| 0.20 | 1 | [ButtonDemo](../huntabyte-bits-ui/docs-buttondemo.md) |
| 0.20 | 3 | [FileUploadPreviewPDFViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](../leboncoin-spark-android/spark-catalog-navigationtrackingsideeffect.md) |
| 0.20 | 1 | [RenderSorter](../tusen-ai-naive-ui/naive-ui-rendersorter.md) |
| 0.20 | 1 | [StepLabel](../leboncoin-spark-android/spark-steplabel.md) |
| 0.20 | 1 | [SetUpEdgeToEdgeDialog](../leboncoin-spark-android/spark-setupedgetoedgedialog.md) |
| 0.20 | 3 | [ButtonUISpinner](../leboncoin-spark-ios/spark-buttonuispinner.md), [IconButtonUIView](../leboncoin-spark-ios/spark-iconbuttonuiview.md), [SegmentedGaugeSegmentMarkerUIView](../leboncoin-spark-ios/spark-segmentedgaugesegmentmarkeruiview.md) |
| 0.20 | 1 | [CheckboxCardImageContentExample](../leboncoin-spark-android/spark-catalog-checkboxcardimagecontentexample.md) |
| 0.20 | 2 | [MemoChildren](../react-component-dialog/rc-component-dialog-memochildren.md), [PopupContent](../react-component-trigger/rc-component-trigger-popupcontent.md) |
| 0.20 | 3 | [LegacyClient](../sveltejs-svelte/svelte-legacyclient.md), [LegacyServer](../sveltejs-svelte/svelte-legacyserver.md), [Migrate](../sveltejs-svelte/svelte-migrate.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 9. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `tests/src/tests/dialog/dialog-open-on-mount-opener.svelte`
- Read on 2026-12-02
- Fingerprint `6d6cb943ccd4`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
