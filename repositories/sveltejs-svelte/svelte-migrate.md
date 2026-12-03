---
component: sveltejs/svelte#src/compiler/migrate/index.js:Migrate
name: Migrate
repository: sveltejs/svelte
origin: installed
owner: null
ownerSource: null
version: 5.57.3
score: 49.87
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.3833
  composition: 0.5
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.1667
  resilience: 0.5
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 16
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - few-todos
  - loading-state-handling
  - no-debug-output
  - simple-functions
  - small-files
  - state-coverage
  - style-overrides
  - test-existence
  - tree-shakability
  - usage-examples
  - usage-guidance
similar:
  - sveltejs/svelte#src/legacy/legacy-client.js:LegacyClient
  - sveltejs/svelte#src/legacy/legacy-server.js:LegacyServer
  - sveltejs/svelte#src/compiler/print/index.js:Print
  - sveltejs/svelte#src/internal/server/index.js:Server
  - ant-design/x#es/code-highlighter/CodeHighlighter.js:CodeHighlighter
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 72f679949811
---

# Migrate

[← all components](../../README.md) · 49.9 · svelte · sveltejs/svelte

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Migrate
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Migrate"]{1.000, 0.500, 0.000, 0.000, 0.167, 0.383, 1.000, 0.500, 0.500, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 11 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 2 of 6 | 38%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 50% |
| Composition & Integration | 0.03 | 50% | 1 of 2 · 1 could not be checked | 50% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 15 runtime dependencies against a threshold of 3. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Debug leftovers | Code Quality | 0% | The component ships no debugging output. | Remove the 1 debug artifact(s). They pollute the console, risk leaking information, and signal unfinished work. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 91 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1644 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Deferred work | Code Quality | 60% | The component's source records little deferred work in comments. | Resolve or file issues for the 2 TODO/FIXME/HACK comment(s). Deferred work belongs in the issue tracker, not the source. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 561549 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 83916 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Dependency weight | Performance | 12% | The component delivers 742.8 KB of code from outside its repository, most of it from acorn, @sveltejs/acorn-typescript, aria-query. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `src/compiler/migrate/index.js:587` | `no-unused-vars` | error | Catch parameter 'e' is caught but never used. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read what the component renders.** Rhodist could not work out from the source code what the component renders, usually because it is built in a way Rhodist cannot follow yet. The checks that look at what it renders are left out rather than passed. Left out: Semantic elements (Accessibility), Valid roles (Accessibility), Required annotations (Accessibility), Defined annotations (Accessibility), Annotation values (Accessibility), Exposed controls (Accessibility), Labels from the page (Accessibility), Button names (Accessibility), Link names (Accessibility), Form field names (Accessibility), Image names (Accessibility), Composed content (Composition & Integration).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

> [!WARNING]
>
> Rhodist could not work out what this component renders. Accessibility is left out of its score rather than scored, because every accessibility check looks at what the component renders.

## What it is built on

This component renders no other component.

## Measures the same as

Rhodist measured this component as identical to 4 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [LegacyClient](svelte-legacyclient.md) | identical |
| [LegacyServer](svelte-legacyserver.md) | identical |
| [Print](svelte-print.md) | identical |
| [Server](svelte-server.md) | identical |

Where Rhodist could not read what a component renders, the match is based on the rest — its inputs, styles and package — so it means less.

## How it compares

```mermaid
quadrantChart
    title Migrate
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Migrate +4 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    CodeHighlighter: [0.82, 0.74]
    TeleportStub: [0.62, 0.53]
    Dist · vitejs/plugin-vue +1 tied: [0.33, 0.59]
    FileUploadPreviewImageViewer: [0.32, 0.90]
    AppCss +8 tied: [0.18, 0.61]
    ColorSample +2 tied: [0.17, 0.64]
    DefaultRenderEmpty: [0.09, 0.84]
    LoadingBar: [0.08, 0.65]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 4 | [LegacyClient](svelte-legacyclient.md), [LegacyServer](svelte-legacyserver.md), [Print](svelte-print.md), [Server](svelte-server.md) |
| 0.08 | 1 | [CodeHighlighter](../ant-design-x/ant-design-x-codehighlighter.md) |
| 0.09 | 1 | [TeleportStub](../vuejs-test-utils/vue-test-utils-teleportstub.md) |
| 0.11 | 2 | [Dist · @vitejs/plugin-vue](../vitejs-vite-plugin-vue/vitejs-plugin-vue-dist.md), [Dist · @vitejs/plugin-vue](../vitejs-vite-plugin-vue/vitejs-plugin-vue-dist.md) |
| 0.11 | 1 | [FileUploadPreviewImageViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewimageviewer.md) |
| 0.12 | 9 | [AppCss](../huntabyte-bits-ui/docs-appcss.md), [Fragment](svelte-fragment.md), [IsUsingKeyboardTest](../sveltejs-kit/tests-isusingkeyboardtest.md), [Legacy](svelte-legacy.md), [PortalWrapper](../react-component-util/rc-component-util-portalwrapper.md), [Render](svelte-render.md) and 3 more |
| 0.12 | 3 | [ColorSample](../leboncoin-spark-android/spark-catalog-colorsample.md), [DirectiveTestHost](../angular-angular/angular-core-directivetesthost.md), [Src](../sveltejs-language-tools/svelte-check-src.md) |
| 0.13 | 1 | [DefaultRenderEmpty](../ant-design-ant-design/antd-defaultrenderempty.md) |
| 0.13 | 1 | [LoadingBar](../tusen-ai-naive-ui/naive-ui-loadingbar.md) |
| 0.13 | 1 | [DraggableCore](../react-grid-layout-react-draggable/react-draggable-draggablecore.md) |
| 0.13 | 1 | [SwitchCardPreviewContent](../leboncoin-spark-android/spark-switchcardpreviewcontent.md) |
| 0.14 | 1 | [ComponentAnatomy](../shoelace-style-webawesome/awesome-me-webawesome-componentanatomy.md) |
| 0.14 | 1 | [ScrollLock](../huntabyte-bits-ui/bits-ui-scrolllock.md) |
| 0.15 | 4 | [MockList](../react-component-virtual-list/rc-component-virtual-list-mocklist.md), [NumberFieldDecrement](../mui-base-ui/base-ui-react-numberfielddecrement.md), [NumberFieldIncrement](../mui-base-ui/base-ui-react-numberfieldincrement.md), [OperationNode](../react-component-tabs/rc-component-tabs-operationnode.md) |
| 0.15 | 1 | [TrackScrollJank](../leboncoin-spark-android/spark-catalog-trackscrolljank.md) |
| 0.15 | 1 | [BadgeIntentPreview](../leboncoin-spark-android/spark-badgeintentpreview.md) |
| 0.15 | 1 | [PopoverSample](../leboncoin-spark-android/spark-catalog-popoversample.md) |
| 0.16 | 2 | [StepperAnimateScenario](../leboncoin-spark-android/spark-catalog-stepperanimatescenario.md), [StepperInputAnimateScenario](../leboncoin-spark-android/spark-catalog-stepperinputanimatescenario.md) |
| 0.16 | 3 | [AccordionDemoMultiple](../huntabyte-bits-ui/docs-accordiondemomultiple.md), [AccordionDemoSingle](../huntabyte-bits-ui/docs-accordiondemosingle.md), [SegmentedGaugeMarkedSegmentView](../leboncoin-spark-ios/sparkcomponentsegmentedgauge-segmentedgaugemarkedsegmentview.md) |
| 0.16 | 1 | [IconExampleScreen](../leboncoin-spark-android/spark-catalog-iconexamplescreen.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 9. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/compiler/migrate/index.js`
- Read on 2026-12-02
- Fingerprint `72f679949811`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
