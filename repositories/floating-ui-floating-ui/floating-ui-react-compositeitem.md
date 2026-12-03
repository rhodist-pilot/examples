---
component: floating-ui/floating-ui#dist/floating-ui.react.mjs:CompositeItem
name: CompositeItem
repository: floating-ui/floating-ui
origin: installed
owner: atomiks
ownerSource: manifest
version: 0.26.16
score: 56.66
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.4833
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 1
  resilience: 0.6667
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 15
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - import-hygiene
  - input-documentation
  - loading-state-handling
  - simple-functions
  - small-files
  - ssr-compatibility
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - shoelace-style/webawesome#packages/webawesome/docs/assets/scripts/component-anatomy.js:ComponentAnatomy
  - vitejs/vite-plugin-vue#dist/index.mjs:Dist
  - vitejs/vite-plugin-vue#dist/index.mjs:Dist
  - tusen-ai/naive-ui#src/loading-bar/src/LoadingBar.tsx:LoadingBar
  - ant-design/x#es/code-highlighter/CodeHighlighter.js:CodeHighlighter
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: c9fc08742275
---

# CompositeItem

[← all components](../../README.md) · 56.7 · react · floating-ui/floating-ui

**Author:** `atomiks` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title CompositeItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["CompositeItem"]{1.000, 0.500, 0.000, 0.000, 1.000, 0.483, 1.000, 0.667, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 3 | 50%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 3 of 6 | 48%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 2 of 3 | 67% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: render. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 160 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 3982 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: render. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 0% | Fix the 77 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Bundle size | Performance | 0% | Raw bundle is 144572 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 19320 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## What the linter found

77 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `dist/floating-ui.react.mjs:50` | `unicorn/no-new-array` | error | Do not use `new Array(singleArgument)`. |
| `dist/floating-ui.react.mjs:107` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:133` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:159` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:182` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:307` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:490` | `react/exhaustive-deps` | error | Functions returned from `useEffectEvent` must not be included in the dependency array. |
| `dist/floating-ui.react.mjs:576` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:577` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:613` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:614` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:622` | `no-func-assign` | error | '_extends' is a function. |
| `dist/floating-ui.react.mjs:670` | `unicorn/no-new-array` | error | Do not use `new Array(singleArgument)`. |
| `dist/floating-ui.react.mjs:676` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:682` | `unicorn/no-new-array` | error | Do not use `new Array(singleArgument)`. |
| `dist/floating-ui.react.mjs:688` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:796` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:839` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:841` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:1097` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:1111` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:1112` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:1113` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:1119` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/floating-ui.react.mjs:1120` | `no-unused-expressions` | error | Expected expression to be used |

52 more, by rule: `no-unused-expressions` ×28, `react/exhaustive-deps` ×21, `no-unassigned-vars` ×1, `no-unused-vars` ×1, `unicorn/no-new-array` ×1.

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

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ToolbarLink](../mui-base-ui/base-ui-react-toolbarlink.md) | 60.0 |
| [Toggle](../mui-base-ui/base-ui-react-toggle.md) | 63.3 |
| [RadioRoot](../mui-base-ui/base-ui-react-radioroot.md) | 63.6 |
| [NavigationMenuLink](../mui-base-ui/base-ui-react-navigationmenulink.md) | 65.4 |
| [ToolbarInput](../mui-base-ui/base-ui-react-toolbarinput.md) | 65.4 |
| [ToolbarButton](../mui-base-ui/base-ui-react-toolbarbutton.md) | 65.8 |
| [NavigationMenuTrigger](../mui-base-ui/base-ui-react-navigationmenutrigger.md) | 67.2 |

## How it compares

```mermaid
quadrantChart
    title CompositeItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CompositeItem: [0.93, 0.50] radius: 8, color: #1a7f37
    ComponentAnatomy: [0.82, 0.51]
    Dist · vitejs/plugin-vue +1 tied: [0.53, 0.48]
    LoadingBar: [0.38, 0.57]
    CodeHighlighter: [0.26, 0.67]
    AcmeElement: [0.17, 0.85]
    MyCustomElement: [0.13, 0.49]
    ContextMenuTrigger: [0.10, 0.59]
    AcmeFormElement: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.12 | 1 | [ComponentAnatomy](../shoelace-style-webawesome/awesome-me-webawesome-componentanatomy.md) |
| 0.14 | 2 | [Dist · @vitejs/plugin-vue](../vitejs-vite-plugin-vue/vitejs-plugin-vue-dist.md), [Dist · @vitejs/plugin-vue](../vitejs-vite-plugin-vue/vitejs-plugin-vue-dist.md) |
| 0.16 | 1 | [LoadingBar](../tusen-ai-naive-ui/naive-ui-loadingbar.md) |
| 0.17 | 1 | [CodeHighlighter](../ant-design-x/ant-design-x-codehighlighter.md) |
| 0.17 | 1 | [AcmeElement](../acme-design-system/fixture-feature-lit-base-class-acmeelement.md) |
| 0.18 | 1 | [MyCustomElement](../tailwindlabs-headlessui/playground-react-mycustomelement.md) |
| 0.18 | 1 | [ContextMenuTrigger](../mui-base-ui/base-ui-react-contextmenutrigger.md) |
| 0.18 | 1 | [AcmeFormElement](../acme-design-system/fixture-feature-lit-base-class-acmeformelement.md) |
| 0.18 | 1 | [NumberFieldScrubAreaCursor](../mui-base-ui/base-ui-react-numberfieldscrubareacursor.md) |
| 0.18 | 5 | [LegacyClient](../sveltejs-svelte/svelte-legacyclient.md), [LegacyServer](../sveltejs-svelte/svelte-legacyserver.md), [Migrate](../sveltejs-svelte/svelte-migrate.md), [Print](../sveltejs-svelte/svelte-print.md), [Server](../sveltejs-svelte/svelte-server.md) |
| 0.19 | 1 | [SetUpEdgeToEdgeDialog](../leboncoin-spark-android/spark-setupedgetoedgedialog.md) |
| 0.19 | 1 | [RenderSorter](../tusen-ai-naive-ui/naive-ui-rendersorter.md) |
| 0.19 | 1 | [NzListItemAction](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemaction.md) |
| 0.20 | 2 | [MainButton · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-examples-samples-dialog-modal-modalsample-9ccf9745-mainbutton.md), [SupportButton · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-examples-samples-dialog-modal-modalsample-9ccf9745-supportbutton.md) |
| 0.20 | 1 | [MenuMask](../tusen-ai-naive-ui/naive-ui-menumask.md) |
| 0.20 | 2 | [SelectGroupHeader](../tusen-ai-naive-ui/naive-ui-selectgroupheader.md), [SelectOption](../tusen-ai-naive-ui/naive-ui-selectoption.md) |
| 0.20 | 2 | [FloatingOverlay · @floating-ui/react](floating-ui-react-floatingoverlay.md), [FloatingOverlay · @floating-ui/react](floating-ui-react-floatingoverlay.md) |
| 0.20 | 1 | [DropdownGroupHeader](../tusen-ai-naive-ui/naive-ui-dropdowngroupheader.md) |
| 0.20 | 1 | [TeleportStub](../vuejs-test-utils/vue-test-utils-teleportstub.md) |
| 0.21 | 4 | [MockList](../react-component-virtual-list/rc-component-virtual-list-mocklist.md), [NumberFieldDecrement](../mui-base-ui/base-ui-react-numberfielddecrement.md), [NumberFieldIncrement](../mui-base-ui/base-ui-react-numberfieldincrement.md), [OperationNode](../react-component-tabs/rc-component-tabs-operationnode.md) |
| 0.21 | 1 | [RenderFilter](../tusen-ai-naive-ui/naive-ui-renderfilter.md) |
| 0.21 | 1 | [RootCmp](../angular-angular/angular-router-rootcmp.md) |
| 0.21 | 2 | [MainButton · spark-catalog](../leboncoin-spark-android/spark-catalog-configurator-samples-modal-modalconfigurator-1eca462f-mainbutton.md), [SupportButton · spark-catalog](../leboncoin-spark-android/spark-catalog-configurator-samples-modal-modalconfigurator-1eca462f-supportbutton.md) |
| 0.21 | 1 | [NModalProvider](../tusen-ai-naive-ui/naive-ui-nmodalprovider.md) |
| 0.21 | 2 | [IconSwitchTransition](../tusen-ai-naive-ui/naive-ui-iconswitchtransition.md), [Wrapper](../tusen-ai-naive-ui/naive-ui-wrapper.md) |
| 0.21 | 1 | [FileUploadPreviewImageViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewimageviewer.md) |
| 0.21 | 1 | [WebAwesomeFormAssociatedElement](../shoelace-style-webawesome/awesome-me-webawesome-webawesomeformassociatedelement.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `dist/floating-ui.react.mjs`
- Read on 2026-12-02
- Fingerprint `c9fc08742275`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
