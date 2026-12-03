---
component: sveltejs/language-tools#dist/src/index.js:Src
name: Src
repository: sveltejs/language-tools
origin: installed
owner: The Svelte Community
ownerSource: manifest
version: 4.7.8
score: 56.59
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.7833
  composition: 0.5
  dependencies: 1
  documentation: 0.125
  i18n: null
  performance: 0.2857
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - few-todos
  - small-files
  - style-overrides
  - test-existence
  - tree-shakability
  - usage-examples
similar:
  - angular/angular#fesm2022/testing.mjs:DirectiveTestHost
  - huntabyte/bits-ui#docs/src/lib/components/code-renders/app-css.svelte:AppCss
  - sveltejs/svelte#src/compiler/phases/3-transform/client/visitors/Fragment.js:Fragment
  - sveltejs/kit#tests/src/tests/utilities/is-using-keyboard/is-using-keyboard-test.svelte:IsUsingKeyboardTest
  - sveltejs/svelte#src/compiler/legacy.js:Legacy
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: c94c4365d5c0
---

# Src

[← all components](../../README.md) · 56.6 · svelte · sveltejs/language-tools

**Author:** `The Svelte Community` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Src
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["Src"]{1.000, 0.500, 0.125, 0.000, 0.286, 0.783, 1.000, 0.500, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 11 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 1 of 4 | 13%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 0 of 2 | 29%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 78% |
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
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 141891 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Tree-shakability | Performance | 0% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing; it is published as a module consumers can import from. Publish it so the build can leave the rest behind. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Deferred work | Code Quality | 40% | The component's source records little deferred work in comments. | Resolve or file issues for the 3 TODO/FIXME/HACK comment(s). Deferred work belongs in the issue tracker, not the source. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 0% | Fix the 346 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Dependency weight | Performance | 47% | The component delivers 113.0 KB of code from outside its repository, most of it from chokidar, @jridgewell/trace-mapping, @jridgewell/sourcemap-codec. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What the linter found

346 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `dist/src/index.js:846` | `no-func-assign` | error | 'RAL' is a function. |
| `dist/src/index.js:1846` | `no-unused-vars` | error | Parameter '_' is declared but never used. |
| `dist/src/index.js:1861` | `no-unused-vars` | error | Parameter '_' is declared but never used. |
| `dist/src/index.js:2711` | `no-async-promise-executor` | error | Promise executor functions should not be `async`. |
| `dist/src/index.js:3095` | `no-func-assign` | error | 'RIL$1' is a function. |
| `dist/src/index.js:3364` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/src/index.js:7091` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/src/index.js:7098` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/src/index.js:7105` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/src/index.js:8167` | `no-unused-vars` | error | Catch parameter 'err' is caught but never used. |
| `dist/src/index.js:8206` | `no-unused-vars` | error | Catch parameter 'e' is caught but never used. |
| `dist/src/index.js:8211` | `no-unused-vars` | error | Catch parameter 'err' is caught but never used. |
| `dist/src/index.js:8378` | `no-unused-vars` | error | Catch parameter 'ex' is caught but never used. |
| `dist/src/index.js:8385` | `no-unused-vars` | error | Catch parameter 'e' is caught but never used. |
| `dist/src/index.js:8411` | `no-unused-vars` | error | Catch parameter 'ex' is caught but never used. |
| `dist/src/index.js:8592` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/src/index.js:8593` | `no-unused-vars` | error | Parameter 'exports' is declared but never used. Unused parameters should start with a '_'. |
| `dist/src/index.js:8594` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/src/index.js:8594` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/src/index.js:8594` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/src/index.js:8594` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/src/index.js:8594` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/src/index.js:8594` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/src/index.js:8594` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/src/index.js:8594` | `no-unused-expressions` | error | Expected expression to be used |

321 more, by rule: `no-useless-escape` ×127, `no-unused-expressions` ×94, `no-unused-vars` ×53, `no-cond-assign` ×14, `unicorn/no-new-array` ×14, `no-func-assign` ×3, `no-sparse-arrays` ×3, `no-constant-binary-expression` ×2, `no-control-regex` ×2, `no-self-assign` ×2, `unicorn/no-useless-fallback-in-spread` ×2, `unicorn/prefer-string-starts-ends-with` ×2, `oxc/double-comparisons` ×1, `unicorn/no-useless-length-check` ×1, `unicorn/no-useless-spread` ×1.

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read what the component renders.** Rhodist could not work out from the source code what the component renders, usually because it is built in a way Rhodist cannot follow yet. The checks that look at what it renders are left out rather than passed. Left out: Semantic elements (Accessibility), Valid roles (Accessibility), Required annotations (Accessibility), Defined annotations (Accessibility), Annotation values (Accessibility), Exposed controls (Accessibility), Labels from the page (Accessibility), Button names (Accessibility), Link names (Accessibility), Form field names (Accessibility), Image names (Accessibility), Composed content (Composition & Integration).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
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
| [DirectiveTestHost](../angular-angular/angular-core-directivetesthost.md) | identical |

Where Rhodist could not read what a component renders, the match is based on the rest — its inputs, styles and package — so it means less.

## How it compares

```mermaid
quadrantChart
    title Src
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Src +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    AppCss +8 tied: [0.82, 0.51]
    ColorSample: [0.70, 0.62]
    DefaultRenderEmpty: [0.56, 0.77]
    DraggableCore: [0.52, 0.40]
    SwitchCardPreviewContent: [0.41, 0.89]
    ScrollLock: [0.30, 0.61]
    MockList +3 tied: [0.22, 0.73]
    BadgeIntentPreview: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [DirectiveTestHost](../angular-angular/angular-core-directivetesthost.md) |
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

- Source: `dist/src/index.js`
- Read on 2026-12-02
- Fingerprint `c94c4365d5c0`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
