---
component: xyflow/xyflow#dist/esm/index.js:Panel
name: Panel
repository: xyflow/xyflow
origin: installed
owner: null
ownerSource: null
version: 12.11.2
score: 60.68
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 0.3333
  composition: 0.625
  dependencies: 1
  documentation: 0.1429
  i18n: 1
  performance: 1
  resilience: 0.4667
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 16
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - input-documentation
  - loading-state-handling
  - no-debug-output
  - required-input-defaults
  - simple-functions
  - small-files
  - ssr-compatibility
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - mui/base-ui#utils/FloatingPortalLite.mjs:FloatingPortalLite
  - react-component/steps#es/StepIcon.js:StepIcon
  - mui/base-ui#tabs/indicator/TabsIndicator.mjs:TabsIndicator
  - floating-ui/floating-ui#dist/floating-ui.react.mjs:FloatingOverlay
  - floating-ui/floating-ui#dist/floating-ui.react.mjs:FloatingOverlay
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 61486d739591
---

# Panel

[← all components](../../README.md) · 60.7 · react · xyflow/xyflow

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Panel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Panel"]{1.000, 0.667, 0.143, 0.000, 1.000, 0.333, 1.000, 1.000, 0.467, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 2 of 6 | 33%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 47%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: position, children, className, style. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Debug leftovers | Code Quality | 0% | The component ships no debugging output. | Remove the 3 debug artifact(s). They pollute the console, risk leaking information, and signal unfinished work. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 58 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 3614 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: position, children, className, style. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing required inputs | Resilience & Error Handling | 33% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'children', 'className', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 0% | Fix the 44 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Bundle size | Performance | 0% | Raw bundle is 161381 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 27136 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Dependency weight | Performance | 44% | The component delivers 127.8 KB of code from outside its repository, most of it from d3-selection, d3-transition, d3-zoom. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What the linter found

44 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `dist/esm/index.js:163` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'store' |
| `dist/esm/index.js:275` | `react/exhaustive-deps` | error | React Hook useEffect has missing dependencies: 'setDefaultNodesAndEdges', 'reset', 'props.defaultNodes', and 'props.defaultEdges' |
| `dist/esm/index.js:318` | `react/exhaustive-deps` | error | React Hook useEffect was passed a dependency list that is not an array literal. This means we can't statically verify whether you've passed the correct dependencies. |
| `dist/esm/index.js:436` | `react/exhaustive-deps` | error | React Hook useEffect has missing dependencies: 'options.preventDefault', 'options.target', 'options.actInsideInputWithModifier', 'keysToWatch', and 'keyCodes' |
| `dist/esm/index.js:505` | `react/exhaustive-deps` | error | React Hook useMemo has a missing dependency: 'store' |
| `dist/esm/index.js:950` | `react/exhaustive-deps` | error | React Hook useCallback has a missing dependency: 'store' |
| `dist/esm/index.js:987` | `react/exhaustive-deps` | error | React Hook useCallback has a missing dependency: 'store' |
| `dist/esm/index.js:1003` | `react/exhaustive-deps` | error | React Hook useMemo has missing dependencies: 'edgeQueue', and 'nodeQueue' |
| `dist/esm/index.js:1048` | `react/exhaustive-deps` | error | React Hook useMemo has missing dependencies: 'store', 'batchContext.nodeQueue', and 'batchContext.edgeQueue' |
| `dist/esm/index.js:1222` | `react/exhaustive-deps` | error | React Hook useMemo has missing dependencies: 'viewportHelper', and 'generalHelper' |
| `dist/esm/index.js:1242` | `react/exhaustive-deps` | error | React Hook useEffect has missing dependencies: 'store', and 'deleteElements' |
| `dist/esm/index.js:1248` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'store' |
| `dist/esm/index.js:1266` | `react/exhaustive-deps` | error | React Hook useEffect has missing dependencies: 'store', and 'domNode' |
| `dist/esm/index.js:1277` | `react/exhaustive-deps` | error | The ref's value `.current` is accessed directly in the effect cleanup function. |
| `dist/esm/index.js:1278` | `react/exhaustive-deps` | error | The ref's value `.current` is accessed directly in the effect cleanup function. |
| `dist/esm/index.js:1308` | `react/exhaustive-deps` | error | React Hook useCallback has a missing dependency: 'store' |
| `dist/esm/index.js:1316` | `react/exhaustive-deps` | error | React Hook useEffect has missing dependencies: 'maxZoom', 'defaultViewport', 'translateExtent', 'store', and 'minZoom' |
| `dist/esm/index.js:1716` | `react/exhaustive-deps` | error | React Hook useCallback has a missing dependency: 'store' |
| `dist/esm/index.js:1757` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/esm/index.js:2125` | `react/exhaustive-deps` | error | React Hook useCallback received a function whose dependencies are unknown. |
| `dist/esm/index.js:2174` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'resizeObserver' |
| `dist/esm/index.js:2183` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'resizeObserver' |
| `dist/esm/index.js:2201` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'store' |
| `dist/esm/index.js:2454` | `react/exhaustive-deps` | error | React Hook useMemo has a missing dependency: 'store' |
| `dist/esm/index.js:2940` | `react/exhaustive-deps` | error | React Hook useCallback has missing dependencies: 'onError', and 'id' |

19 more, by rule: `react/exhaustive-deps` ×17, `unicorn/no-useless-spread` ×2.

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div          text from prop
└─ children  text from prop  ·  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Panel
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Panel: [0.93, 0.50] radius: 8, color: #1a7f37
    FloatingPortalLite: [0.82, 0.55]
    StepIcon: [0.59, 0.60]
    TabsIndicator: [0.39, 0.75]
    FloatingOverlay · floating-ui/react +1 tied: [0.26, 0.43]
    CircularMeter.Content: [0.25, 0.86]
    HoistFormFields: [0.23, 0.46]
    InternalPanel: [0.14, 0.90]
    DragOverlay: [0.08, 0.31]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 1 | [FloatingPortalLite](../mui-base-ui/base-ui-react-floatingportallite.md) |
| 0.21 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.22 | 1 | [TabsIndicator](../mui-base-ui/base-ui-react-tabsindicator.md) |
| 0.23 | 2 | [FloatingOverlay · @floating-ui/react](../floating-ui-floating-ui/floating-ui-react-floatingoverlay.md), [FloatingOverlay · @floating-ui/react](../floating-ui-floating-ui/floating-ui-react-floatingoverlay.md) |
| 0.23 | 1 | [CircularMeter.Content](../leboncoin-spark-web/spark-ui-components-circularmeter-content.md) |
| 0.24 | 1 | [HoistFormFields](../tailwindlabs-headlessui/headlessui-react-hoistformfields.md) |
| 0.24 | 1 | [InternalPanel](../ant-design-ant-design/antd-internalpanel.md) |
| 0.25 | 1 | [DragOverlay](../clauderic-dnd-kit/dnd-kit-core-dragoverlay.md) |
| 0.25 | 1 | [EdgeText](xyflow-react-edgetext.md) |
| 0.25 | 1 | [WaToast](../shoelace-style-webawesome/awesome-me-webawesome-watoast.md) |
| 0.25 | 2 | [SandpackLayout · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpacklayout.md), [SandpackLayout · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpacklayout.md) |
| 0.25 | 1 | [WaMarkdown](../shoelace-style-webawesome/awesome-me-webawesome-wamarkdown.md) |
| 0.25 | 1 | [AlertDescription](../huntabyte-bits-ui/docs-alertdescription.md) |
| 0.26 | 1 | [Content](../react-component-notification/rc-component-notification-content.md) |
| 0.26 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.26 | 1 | [ComputedValue](../leboncoin-spark-web/spark-computedvalue.md) |
| 0.26 | 1 | [RelativeLineHeight](../leboncoin-spark-web/spark-relativelineheight.md) |
| 0.27 | 2 | [Slider.MaxValue](../leboncoin-spark-web/spark-ui-components-slider-maxvalue.md), [Slider.MinValue](../leboncoin-spark-web/spark-ui-components-slider-minvalue.md) |
| 0.27 | 1 | [Mermaid](../ant-design-x/ant-design-x-mermaid.md) |
| 0.27 | 1 | [UploadTrigger](../tusen-ai-naive-ui/naive-ui-uploadtrigger.md) |
| 0.27 | 1 | [BackdropStack](../leboncoin-spark-android/spark-catalog-backdropstack.md) |
| 0.27 | 1 | [Transform](../react-component-color-picker/rc-component-color-picker-transform.md) |
| 0.27 | 1 | [NzListItemMetaDescription](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.27 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.27 | 1 | [NzDropdownMenu](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) |
| 0.27 | 1 | [Flex](../ant-design-ant-design/antd-flex.md) |
| 0.27 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.27 | 1 | [Carousel.PagePicker](../leboncoin-spark-web/spark-ui-components-carousel-pagepicker.md) |
| 0.27 | 1 | [FadeInFadeOutWithScale](../leboncoin-spark-android/spark-fadeinfadeoutwithscale.md) |
| 0.28 | 1 | [DndContext](../clauderic-dnd-kit/dnd-kit-core-dndcontext.md) |
| 0.28 | 1 | [Carousel.Controls](../leboncoin-spark-web/spark-ui-components-carousel-controls.md) |
| 0.28 | 4 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md), [UploadDragger](../tusen-ai-naive-ui/naive-ui-uploaddragger.md) |
| 0.28 | 1 | [Steps](../huntabyte-bits-ui/docs-steps.md) |
| 0.28 | 1 | [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `dist/esm/index.js`
- Read on 2026-12-02
- Fingerprint `61486d739591`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
