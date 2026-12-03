---
component: react-grid-layout/react-draggable#build/cjs/chunk-ACOTSM7X.mjs:DraggableCore
name: DraggableCore
repository: react-grid-layout/react-draggable
origin: installed
owner: Matt Zabriskie
ownerSource: manifest
version: 4.7.2
score: 50.54
dimensions:
  accessibility: null
  api-design: 0.25
  code-quality: 0.6247
  composition: 0
  dependencies: 1
  documentation: 0.3125
  i18n: null
  performance: 0.6667
  resilience: 0
  security: 0.8696
  testing: 0
  token-compliance: 1
  versioning: null
findings: 17
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - input-documentation
  - no-direct-markup
  - required-input-defaults
  - simple-functions
  - small-files
  - ssr-compatibility
  - style-overrides
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/code-renders/app-css.svelte:AppCss
  - sveltejs/svelte#src/compiler/phases/3-transform/client/visitors/Fragment.js:Fragment
  - sveltejs/kit#tests/src/tests/utilities/is-using-keyboard/is-using-keyboard-test.svelte:IsUsingKeyboardTest
  - sveltejs/svelte#src/compiler/legacy.js:Legacy
  - react-component/util#es/PortalWrapper.js:PortalWrapper
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 7d2d7fff324b
---

# DraggableCore

[← all components](../../README.md) · 50.5 · react · react-grid-layout/react-draggable

**Author:** `Matt Zabriskie` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title DraggableCore
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["DraggableCore"]{1.000, 0.250, 0.313, 0.000, 0.667, 0.625, 1.000, 0.000, 0.000, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 3 | 25%, below threshold |
| Documentation | 0.10 | 70% | 2 of 7 | 31%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 67% |
| Code Quality | 0.08 | 70% | 4 of 6 | 62%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 0 of 3 | 0%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: x, y. |
| Markup written around the framework | Security | 0% | The component writes content through its framework, never straight into the render tree. | Write content through the framework rather than around it. Markup assigned straight into the render tree — an innerHTML write, a web view handed an HTML string — bypasses the framework's own injection safeguards. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'x', 'y', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 37 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: x, y. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| File size | Code Quality | 25% | The component is small enough to read in one sitting. | The component is 751 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 43% | Raw bundle is 32904 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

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

## How it compares

```mermaid
quadrantChart
    title DraggableCore
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DraggableCore: [0.93, 0.50] radius: 8, color: #1a7f37
    AppCss +8 tied: [0.82, 0.59]
    ColorSample: [0.79, 0.68]
    DirectiveTestHost +1 tied: [0.79, 0.58]
    DefaultRenderEmpty: [0.67, 0.80]
    SwitchCardPreviewContent: [0.65, 0.89]
    ScrollLock: [0.60, 0.67]
    BadgeIntentPreview: [0.25, 0.90]
    MockList +3 tied: [0.08, 0.76]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.04 | 9 | [AppCss](../huntabyte-bits-ui/docs-appcss.md), [Fragment](../sveltejs-svelte/svelte-fragment.md), [IsUsingKeyboardTest](../sveltejs-kit/tests-isusingkeyboardtest.md), [Legacy](../sveltejs-svelte/svelte-legacy.md), [PortalWrapper](../react-component-util/rc-component-util-portalwrapper.md), [Render](../sveltejs-svelte/svelte-render.md) and 3 more |
| 0.05 | 1 | [ColorSample](../leboncoin-spark-android/spark-catalog-colorsample.md) |
| 0.05 | 2 | [DirectiveTestHost](../angular-angular/angular-core-directivetesthost.md), [Src](../sveltejs-language-tools/svelte-check-src.md) |
| 0.05 | 1 | [DefaultRenderEmpty](../ant-design-ant-design/antd-defaultrenderempty.md) |
| 0.05 | 1 | [SwitchCardPreviewContent](../leboncoin-spark-android/spark-switchcardpreviewcontent.md) |
| 0.06 | 1 | [ScrollLock](../huntabyte-bits-ui/bits-ui-scrolllock.md) |
| 0.08 | 1 | [BadgeIntentPreview](../leboncoin-spark-android/spark-badgeintentpreview.md) |
| 0.09 | 4 | [MockList](../react-component-virtual-list/rc-component-virtual-list-mocklist.md), [NumberFieldDecrement](../mui-base-ui/base-ui-react-numberfielddecrement.md), [NumberFieldIncrement](../mui-base-ui/base-ui-react-numberfieldincrement.md), [OperationNode](../react-component-tabs/rc-component-tabs-operationnode.md) |
| 0.11 | 3 | [AccordionDemoMultiple](../huntabyte-bits-ui/docs-accordiondemomultiple.md), [AccordionDemoSingle](../huntabyte-bits-ui/docs-accordiondemosingle.md), [SegmentedGaugeMarkedSegmentView](../leboncoin-spark-ios/sparkcomponentsegmentedgauge-segmentedgaugemarkedsegmentview.md) |
| 0.11 | 1 | [RenderSorter](../tusen-ai-naive-ui/naive-ui-rendersorter.md) |
| 0.12 | 3 | [FileUploadPreviewPDFViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](../leboncoin-spark-android/spark-catalog-navigationtrackingsideeffect.md) |
| 0.12 | 1 | [ButtonDemo](../huntabyte-bits-ui/docs-buttondemo.md) |
| 0.12 | 1 | [StepLabel](../leboncoin-spark-android/spark-steplabel.md) |
| 0.12 | 1 | [ContextIsolator](../ant-design-ant-design/antd-contextisolator.md) |
| 0.13 | 2 | [MemoChildren](../react-component-dialog/rc-component-dialog-memochildren.md), [PopupContent](../react-component-trigger/rc-component-trigger-popupcontent.md) |
| 0.13 | 2 | [SelectGroupHeader](../tusen-ai-naive-ui/naive-ui-selectgroupheader.md), [SelectOption](../tusen-ai-naive-ui/naive-ui-selectoption.md) |
| 0.13 | 1 | [ExampleItem](../leboncoin-spark-android/spark-catalog-exampleitem.md) |
| 0.13 | 1 | [ThemePicker](../leboncoin-spark-android/spark-catalog-themepicker.md) |
| 0.13 | 1 | [SetUpEdgeToEdgeDialog](../leboncoin-spark-android/spark-setupedgetoedgedialog.md) |
| 0.13 | 3 | [ButtonUISpinner](../leboncoin-spark-ios/spark-buttonuispinner.md), [IconButtonUIView](../leboncoin-spark-ios/spark-iconbuttonuiview.md), [SegmentedGaugeSegmentMarkerUIView](../leboncoin-spark-ios/spark-segmentedgaugesegmentmarkeruiview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 9. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `build/cjs/chunk-ACOTSM7X.mjs`
- Read on 2026-12-02
- Fingerprint `7d2d7fff324b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
