---
component: react-component/virtual-list#es/mock.js:MockList
name: MockList
repository: react-component/virtual-list
origin: installed
owner: smith3816@gmail.com
ownerSource: manifest
version: 1.6.1
score: 70.12
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 0.707
  composition: 0.375
  dependencies: 1
  documentation: 0.5833
  i18n: null
  performance: 0.5952
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 9
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - simple-functions
  - style-overrides
  - test-existence
  - tree-shakability
  - usage-examples
similar:
  - mui/base-ui#number-field/decrement/NumberFieldDecrement.mjs:NumberFieldDecrement
  - mui/base-ui#number-field/increment/NumberFieldIncrement.mjs:NumberFieldIncrement
  - react-component/tabs#es/TabNavList/OperationNode.js:OperationNode
  - huntabyte/bits-ui#docs/src/lib/components/code-renders/app-css.svelte:AppCss
  - sveltejs/svelte#src/compiler/phases/3-transform/client/visitors/Fragment.js:Fragment
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 3bd00e50cbfe
---

# MockList

[← all components](../../README.md) · 70.1 · react · react-component/virtual-list

**Author:** <smith3816@gmail.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title MockList
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["MockList"]{1.000, 1.000, 0.583, 0.000, 0.595, 0.707, 1.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 3 of 6 | 58%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 71% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 62 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Usage examples | Documentation | 67% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 2 of 3 found. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 0% | Fix the 9 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Bundle size | Performance | 0% | Raw bundle is 47981 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## What the linter found

9 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/List.js:1` | `no-func-assign` | error | '_extends' is a function. |
| `es/List.js:64` | `react/exhaustive-deps` | error | React Hook useMemo has unnecessary dependency: heights.id |
| `es/List.js:148` | `react/exhaustive-deps` | error | React Hook useMemo has missing dependencies: 'heights', 'itemHeight', and 'getKey' |
| `es/List.js:182` | `react/exhaustive-deps` | error | React Hook useMemo has unnecessary dependency: heightUpdatedMark |
| `es/List.js:196` | `react/exhaustive-deps` | error | React Hook useLayoutEffect has missing dependencies: 'mergedData', 'heights', 'start', 'itemHeight', and 'getKey' |
| `es/List.js:294` | `no-extra-boolean-cast` | error | Redundant double negation |
| `es/List.js:364` | `react/exhaustive-deps` | error | React Hook useLayoutEffect has missing dependencies: 'onRawWheel', and 'onFireFoxScroll' |
| `es/List.js:383` | `react/exhaustive-deps` | error | React Hook useLayoutEffect has missing dependencies: 'keepInHorizontalRange', 'offsetLeft', and 'triggerScroll' |
| `es/List.js:422` | `react/exhaustive-deps` | error | React Hook useLayoutEffect has a missing dependency: 'onVisibleChange' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

No elements. Rhodist read the component, and it renders nothing itself, like a provider or a component that only adds behavior.

## What it is built on

This component renders no other component.

## Measures the same as

Rhodist measured this component as identical to 3 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [NumberFieldDecrement](../mui-base-ui/base-ui-react-numberfielddecrement.md) | identical |
| [NumberFieldIncrement](../mui-base-ui/base-ui-react-numberfieldincrement.md) | identical |
| [OperationNode](../react-component-tabs/rc-component-tabs-operationnode.md) | identical |

## How it compares

```mermaid
quadrantChart
    title MockList
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    MockList +3 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    AppCss +8 tied: [0.82, 0.23]
    ColorSample +2 tied: [0.80, 0.27]
    DefaultRenderEmpty: [0.63, 0.54]
    DraggableCore: [0.59, 0.10]
    ButtonUISpinner +2 tied: [0.54, 0.72]
    SwitchCardPreviewContent: [0.53, 0.69]
    ScrollLock: [0.30, 0.35]
    AcmeElement: [0.08, 0.59]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 3 | [NumberFieldDecrement](../mui-base-ui/base-ui-react-numberfielddecrement.md), [NumberFieldIncrement](../mui-base-ui/base-ui-react-numberfieldincrement.md), [OperationNode](../react-component-tabs/rc-component-tabs-operationnode.md) |
| 0.08 | 9 | [AppCss](../huntabyte-bits-ui/docs-appcss.md), [Fragment](../sveltejs-svelte/svelte-fragment.md), [IsUsingKeyboardTest](../sveltejs-kit/tests-isusingkeyboardtest.md), [Legacy](../sveltejs-svelte/svelte-legacy.md), [PortalWrapper](../react-component-util/rc-component-util-portalwrapper.md), [Render](../sveltejs-svelte/svelte-render.md) and 3 more |
| 0.08 | 3 | [ColorSample](../leboncoin-spark-android/spark-catalog-colorsample.md), [DirectiveTestHost](../angular-angular/angular-core-directivetesthost.md), [Src](../sveltejs-language-tools/svelte-check-src.md) |
| 0.09 | 1 | [DefaultRenderEmpty](../ant-design-ant-design/antd-defaultrenderempty.md) |
| 0.09 | 1 | [DraggableCore](../react-grid-layout-react-draggable/react-draggable-draggablecore.md) |
| 0.09 | 3 | [ButtonUISpinner](../leboncoin-spark-ios/spark-buttonuispinner.md), [IconButtonUIView](../leboncoin-spark-ios/spark-iconbuttonuiview.md), [SegmentedGaugeSegmentMarkerUIView](../leboncoin-spark-ios/spark-segmentedgaugesegmentmarkeruiview.md) |
| 0.09 | 1 | [SwitchCardPreviewContent](../leboncoin-spark-android/spark-switchcardpreviewcontent.md) |
| 0.10 | 1 | [ScrollLock](../huntabyte-bits-ui/bits-ui-scrolllock.md) |
| 0.11 | 1 | [AcmeElement](../acme-design-system/fixture-feature-lit-base-class-acmeelement.md) |
| 0.11 | 1 | [BadgeIntentPreview](../leboncoin-spark-android/spark-badgeintentpreview.md) |
| 0.12 | 1 | [MyCustomElement](../tailwindlabs-headlessui/playground-react-mycustomelement.md) |
| 0.12 | 1 | [CodeHighlighter](../ant-design-x/ant-design-x-codehighlighter.md) |
| 0.13 | 1 | [AcmeFormElement](../acme-design-system/fixture-feature-lit-base-class-acmeformelement.md) |
| 0.13 | 3 | [AccordionDemoMultiple](../huntabyte-bits-ui/docs-accordiondemomultiple.md), [AccordionDemoSingle](../huntabyte-bits-ui/docs-accordiondemosingle.md), [SegmentedGaugeMarkedSegmentView](../leboncoin-spark-ios/sparkcomponentsegmentedgauge-segmentedgaugemarkedsegmentview.md) |
| 0.13 | 1 | [ButtonDemo](../huntabyte-bits-ui/docs-buttondemo.md) |
| 0.14 | 3 | [FileUploadPreviewPDFViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](../leboncoin-spark-android/spark-catalog-navigationtrackingsideeffect.md) |
| 0.14 | 1 | [RenderSorter](../tusen-ai-naive-ui/naive-ui-rendersorter.md) |
| 0.14 | 1 | [SetUpEdgeToEdgeDialog](../leboncoin-spark-android/spark-setupedgetoedgedialog.md) |
| 0.14 | 1 | [StepLabel](../leboncoin-spark-android/spark-steplabel.md) |
| 0.14 | 1 | [CheckboxCardImageContentExample](../leboncoin-spark-android/spark-catalog-checkboxcardimagecontentexample.md) |
| 0.15 | 2 | [LegacyClient](../sveltejs-svelte/svelte-legacyclient.md), [LegacyServer](../sveltejs-svelte/svelte-legacyserver.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 9. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/mock.js`
- Read on 2026-12-02
- Fingerprint `3bd00e50cbfe`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
