---
component: xyflow/xyflow#dist/esm/index.js:MiniMap
name: MiniMap
repository: xyflow/xyflow
origin: installed
owner: null
ownerSource: null
version: 12.11.2
score: 55.87
dimensions:
  accessibility: 0.7273
  api-design: 0.3333
  code-quality: 0.3333
  composition: 0.375
  dependencies: 1
  documentation: 0.3125
  i18n: 0.5
  performance: 1
  resilience: 0.4571
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 21
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - error-containment
  - few-inputs
  - import-hygiene
  - input-documentation
  - keyboard-operability
  - loading-state-handling
  - no-debug-output
  - required-input-defaults
  - semantic-elements
  - simple-functions
  - small-files
  - ssr-compatibility
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - xyflow/xyflow#dist/esm/index.js:MiniMapNode
  - xyflow/xyflow#dist/esm/index.js:Controls
  - ant-design/ant-design-icons#es/components/AntdIcon.js:Icon
  - ant-design/ant-design-icons#es/components/AntdIconLight.js:Icon
  - clauderic/dnd-kit#dist/core.esm.js:DragOverlay
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 87e35dc8a425
---

# MiniMap

[← all components](../../README.md) · 55.9 · react · xyflow/xyflow

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title MiniMap
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["MiniMap"]{0.727, 1.000, 0.333, 0.313, 0.000, 1.000, 0.333, 1.000, 0.500, 0.457, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 7 | 73%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 5 | 33%, below threshold |
| Documentation | 0.10 | 70% | 2 of 7 | 31%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 2 of 6 | 33%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 50% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 46%, below threshold |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 21 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: style, className, nodeStrokeColor, nodeColor, nodeClassName, nodeBorderRadius, nodeStrokeWidth, nodeComponent, bgColor, maskColor, maskStrokeColor, maskStrokeWidth, position, onClick, onNodeClick, pannable, zoomable, ariaLabel, inversePan, zoomStep, offsetScale. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Debug leftovers | Code Quality | 0% | The component ships no debugging output. | Remove the 3 debug artifact(s). They pollute the console, risk leaking information, and signal unfinished work. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 58 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 3614 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: style, className, nodeStrokeColor, nodeColor, nodeClassName, nodeBorderRadius, nodeStrokeWidth, nodeComponent, bgColor, maskColor, maskStrokeColor, maskStrokeWidth, position, onClick, onNodeClick, pannable, zoomable, ariaLabel, inversePan, zoomStep, offsetScale. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing required inputs | Resilience & Error Handling | 29% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'className', 'nodeStrokeColor', 'nodeColor', 'nodeStrokeWidth', 'nodeComponent', 'bgColor', 'maskColor', 'maskStrokeColor', 'maskStrokeWidth', 'inversePan', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 0% | Fix the 44 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Bundle size | Performance | 0% | Raw bundle is 161381 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 18% | Gzipped bundle is 27136 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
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

5 elements, nested 3 deep: 2 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Panel
└─ svg                text from computed  ·  role="img"  ·  aria-labelledby="(dynamic)"
   ├─ title           text from prop  ·  when _ariaLabel is true
   ├─ MiniMapNodes$1
   └─ path
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **svg** — Responds to pointer input but not to the keyboard.
- (~) **title** — Rhodist could not tell what kind of element \<title> is.
- (!) **MiniMapNodes$1** — Interactive, with no accessible name.
- (!) **MiniMapNodes$1** — Responds to pointer input but not to the keyboard.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| MiniMapNodes$1 | — | _not audited_ |
| Panel | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ComponentDecisionTree](../leboncoin-spark-web/spark-componentdecisiontree.md) | 38.4 |

## How it compares

```mermaid
quadrantChart
    title MiniMap
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    MiniMap: [0.93, 0.50] radius: 8, color: #1a7f37
    MiniMapNode: [0.82, 0.10]
    Controls: [0.19, 0.54]
    Icon · ant-design/icons +1 tied: [0.17, 0.74]
    DragOverlay: [0.14, 0.46]
    Composite: [0.12, 0.61]
    Background: [0.10, 0.42]
    EdgeText: [0.08, 0.55]
    ThoughtChain.Item: [0.08, 0.52]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [MiniMapNode](xyflow-react-minimapnode.md) |
| 0.38 | 1 | [Controls](xyflow-react-controls.md) |
| 0.39 | 2 | [Icon · @ant-design/icons](../ant-design-ant-design-icons/ant-design-icons-es-components-antdicon-icon.md), [Icon · @ant-design/icons](../ant-design-ant-design-icons/ant-design-icons-es-components-antdiconlight-icon.md) |
| 0.39 | 1 | [DragOverlay](../clauderic-dnd-kit/dnd-kit-core-dragoverlay.md) |
| 0.40 | 1 | [Composite](../floating-ui-floating-ui/floating-ui-react-composite.md) |
| 0.40 | 1 | [Background](xyflow-react-background.md) |
| 0.40 | 1 | [EdgeText](xyflow-react-edgetext.md) |
| 0.40 | 1 | [ThoughtChain.Item](../ant-design-x/ant-design-x-thoughtchain-item.md) |
| 0.41 | 1 | [MenuPositioner](../mui-base-ui/base-ui-react-menupositioner.md) |
| 0.41 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.41 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.41 | 1 | [SelectPositioner](../mui-base-ui/base-ui-react-selectpositioner.md) |
| 0.41 | 1 | [PopoverPositioner](../mui-base-ui/base-ui-react-popoverpositioner.md) |
| 0.41 | 1 | [Content](../react-component-dialog/rc-component-dialog-content.md) |
| 0.42 | 1 | [Actions](../ant-design-x/ant-design-x-actions.md) |
| 0.42 | 1 | [Welcome](../ant-design-x/ant-design-x-welcome.md) |
| 0.42 | 1 | [ComboboxPositioner](../mui-base-ui/base-ui-react-comboboxpositioner.md) |
| 0.42 | 1 | [PreviewCardPositioner](../mui-base-ui/base-ui-react-previewcardpositioner.md) |
| 0.42 | 1 | [NavigationMenuPositioner](../mui-base-ui/base-ui-react-navigationmenupositioner.md) |
| 0.42 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.42 | 1 | [TooltipPositioner](../mui-base-ui/base-ui-react-tooltippositioner.md) |
| 0.42 | 1 | [Tour](../ant-design-ant-design/antd-tour.md) |
| 0.42 | 1 | [DndContext](../clauderic-dnd-kit/dnd-kit-core-dndcontext.md) |
| 0.43 | 1 | [NodeResizeControl](xyflow-react-noderesizecontrol.md) |
| 0.43 | 1 | [Notification](../react-component-notification/rc-component-notification-notification.md) |
| 0.43 | 1 | [Icon · @ant-design/icons](../ant-design-ant-design-icons/ant-design-icons-es-components-icon-icon.md) |
| 0.43 | 1 | [UploadList](../ant-design-ant-design/antd-uploadlist.md) |
| 0.43 | 1 | [NumberFieldScrubArea](../mui-base-ui/base-ui-react-numberfieldscrubarea.md) |
| 0.43 | 1 | [Toggle](../mui-base-ui/base-ui-react-toggle.md) |
| 0.44 | 1 | [Attachments](../ant-design-x/ant-design-x-attachments.md) |
| 0.44 | 1 | [Menubar](../mui-base-ui/base-ui-react-menubar.md) |
| 0.44 | 1 | [RadioRoot](../mui-base-ui/base-ui-react-radioroot.md) |
| 0.44 | 1 | [Handle](xyflow-react-handle.md) |
| 0.44 | 1 | [ForwardSystemBubble](../ant-design-x/ant-design-x-forwardsystembubble.md) |
| 0.44 | 1 | [MotionTreeNode](../react-component-tree/rc-component-tree-motiontreenode.md) |
| 0.44 | 1 | [Mermaid](../ant-design-x/ant-design-x-mermaid.md) |
| 0.44 | 1 | [Link2](../storybookjs-storybook/storybook-link2.md) |
| 0.44 | 1 | [ActionButton](../ant-design-x/ant-design-x-actionbutton.md) |
| 0.44 | 1 | [ScrollingList.NextButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-nextbutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `dist/esm/index.js`
- Read on 2026-12-02
- Fingerprint `87e35dc8a425`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
