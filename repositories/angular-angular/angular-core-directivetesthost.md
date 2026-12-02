---
component: angular/angular#fesm2022/testing.mjs:DirectiveTestHost
name: DirectiveTestHost
repository: angular/angular
origin: installed
owner: angular
ownerSource: manifest
version: 22.3.0
score: 53.08
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.5
  composition: 0.5
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.4615
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - import-hygiene
  - simple-functions
  - small-bundle
  - small-compressed-bundle
  - small-files
  - style-overrides
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - sveltejs/language-tools#dist/src/index.js:Src
  - huntabyte/bits-ui#docs/src/lib/components/code-renders/app-css.svelte:AppCss
  - sveltejs/svelte#src/compiler/phases/3-transform/client/visitors/Fragment.js:Fragment
  - sveltejs/kit#tests/src/tests/utilities/is-using-keyboard/is-using-keyboard-test.svelte:IsUsingKeyboardTest
  - sveltejs/svelte#src/compiler/legacy.js:Legacy
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: b2fbdf9bb975
---

# DirectiveTestHost

[← all components](../../README.md) · 53.1 · angular · angular/angular

**Author:** `angular` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title DirectiveTestHost
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["DirectiveTestHost"]{1.000, 0.500, 0.000, 0.000, 0.462, 0.500, 1.000, 0.500, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 11 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 0 of 4 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 5 | 46%, below threshold |
| Code Quality | 0.08 | 70% | 3 of 6 · 2 could not be checked | 50%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 2 · 1 could not be checked | 50% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 46 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 861810 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 116744 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 2685 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read what the component renders.** Rhodist could not work out from the source code what the component renders, usually because it is built in a way Rhodist cannot follow yet. The checks that look at what it renders are left out rather than passed. Left out: Semantic elements (Accessibility), Valid roles (Accessibility), Required annotations (Accessibility), Defined annotations (Accessibility), Annotation values (Accessibility), Exposed controls (Accessibility), Labels from the page (Accessibility), Button names (Accessibility), Link names (Accessibility), Form field names (Accessibility), Image names (Accessibility), Composed content (Composition & Integration).
- **Read the code its authors wrote.** The only code available is what a build produced, not the code its authors wrote, which is usual for an installed package. The checks on how code is written are left out, because nobody chose the code a build generates and nobody can fix it there. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

> [!WARNING]
>
> Rhodist could not work out what this component renders. Accessibility is left out of its score rather than scored, because every accessibility check looks at what the component renders.

## What it is built on

This component renders no other component.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [Src](../sveltejs-language-tools/svelte-check-src.md) | identical |

Where Rhodist could not read what a component renders, the match is based on the rest — its inputs, styles and package — so it means less.

## How it compares

```mermaid
quadrantChart
    title DirectiveTestHost
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DirectiveTestHost +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    AppCss +8 tied: [0.82, 0.58]
    ColorSample: [0.70, 0.66]
    DefaultRenderEmpty: [0.56, 0.79]
    DraggableCore: [0.52, 0.47]
    SwitchCardPreviewContent: [0.41, 0.89]
    ScrollLock: [0.30, 0.66]
    MockList +3 tied: [0.22, 0.75]
    BadgeIntentPreview: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [Src](../sveltejs-language-tools/svelte-check-src.md) |
| 0.01 | 9 | [AppCss](../huntabyte-bits-ui/docs-appcss.md), [Fragment](../sveltejs-svelte/svelte-fragment.md), [IsUsingKeyboardTest](../sveltejs-kit/tests-isusingkeyboardtest.md), [Legacy](../sveltejs-svelte/svelte-legacy.md), [PortalWrapper](../react-component-util/rc-component-util-portalwrapper.md), [Render](../sveltejs-svelte/svelte-render.md) and 3 more |
| 0.03 | 1 | [ColorSample](../leboncoin-spark-android/spark-catalog-colorsample.md) |
| 0.04 | 1 | [DefaultRenderEmpty](../ant-design-ant-design/antd-defaultrenderempty.md) |
| 0.05 | 1 | [DraggableCore](../react-grid-layout-react-draggable/react-draggable-draggablecore.md) |
| 0.06 | 1 | [SwitchCardPreviewContent](../leboncoin-spark-android/spark-switchcardpreviewcontent.md) |
| 0.07 | 1 | [ScrollLock](../huntabyte-bits-ui/bits-ui-scrolllock.md) |
| 0.08 | 4 | [MockList](../react-component-virtual-list/rc-component-virtual-list-mocklist.md), [NumberFieldDecrement](../mui-base-ui/base-ui-react-numberfielddecrement.md), [NumberFieldIncrement](../mui-base-ui/base-ui-react-numberfieldincrement.md), [OperationNode](../react-component-tabs/rc-component-tabs-operationnode.md) |
| 0.09 | 1 | [BadgeIntentPreview](../leboncoin-spark-android/spark-badgeintentpreview.md) |
| 0.11 | 3 | [AccordionDemoMultiple](../huntabyte-bits-ui/docs-accordiondemomultiple.md), [AccordionDemoSingle](../huntabyte-bits-ui/docs-accordiondemosingle.md), [SegmentedGaugeMarkedSegmentView](../leboncoin-spark-ios/sparkcomponentsegmentedgauge-segmentedgaugemarkedsegmentview.md) |
| 0.11 | 1 | [ButtonDemo](../huntabyte-bits-ui/docs-buttondemo.md) |
| 0.11 | 3 | [FileUploadPreviewPDFViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](../leboncoin-spark-android/spark-catalog-navigationtrackingsideeffect.md) |
| 0.12 | 1 | [RenderSorter](../tusen-ai-naive-ui/naive-ui-rendersorter.md) |
| 0.12 | 3 | [ButtonUISpinner](../leboncoin-spark-ios/spark-buttonuispinner.md), [IconButtonUIView](../leboncoin-spark-ios/spark-iconbuttonuiview.md), [SegmentedGaugeSegmentMarkerUIView](../leboncoin-spark-ios/spark-segmentedgaugesegmentmarkeruiview.md) |
| 0.12 | 1 | [StepLabel](../leboncoin-spark-android/spark-steplabel.md) |
| 0.12 | 1 | [SetUpEdgeToEdgeDialog](../leboncoin-spark-android/spark-setupedgetoedgedialog.md) |
| 0.12 | 5 | [LegacyClient](../sveltejs-svelte/svelte-legacyclient.md), [LegacyServer](../sveltejs-svelte/svelte-legacyserver.md), [Migrate](../sveltejs-svelte/svelte-migrate.md), [Print](../sveltejs-svelte/svelte-print.md), [Server](../sveltejs-svelte/svelte-server.md) |
| 0.12 | 1 | [CheckboxCardImageContentExample](../leboncoin-spark-android/spark-catalog-checkboxcardimagecontentexample.md) |
| 0.12 | 1 | [MemoChildren](../react-component-dialog/rc-component-dialog-memochildren.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 9. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `fesm2022/testing.mjs`
- Read on 2026-12-02
- Fingerprint `b2fbdf9bb975`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
