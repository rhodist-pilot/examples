---
name: Controls
repository: xyflow/xyflow
source: dist/esm/index.js
framework: React
written or installed: installed
owner: none
score: 70.34
findings:
  - component description
  - element access
  - error containment
  - few inputs
  - import hygiene
  - input documentation
  - loading state handling
  - no debug output
  - required input defaults
  - simple functions
  - small files
  - ssr compatibility
  - typed inputs
very similar components: none
component version: 12.11.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Controls

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Controls
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Controls"]{1.0000, 1.0000, 0.4333, 0.0000, 1.0000, 0.3333, 1.0000, 1.0000, 0.5333, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: style, showZoom, showFitView, showInteractive, fitViewOptions, onZoomIn, onZoomOut, onFitView, onInteractiveChange, className, children, position, orientation, aria-label. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Code Quality

- **Debug leftovers.** The component contains 3 debugging statements left over from development. Remove it. _Effort: small._
- **Complexity.** One function has 58 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 3511 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 44 errors. Fix each one. This does not affect the score. _Effort: medium._

  <details>
  <summary>All 44</summary>

  - `index.js:163`: React Hook useEffect has a missing dependency: 'store'
  - `index.js:275`: React Hook useEffect has missing dependencies: 'setDefaultNodesAndEdges', 'reset', 'props.defaultNodes', and 'props.defaultEdges'
  - `index.js:318`: React Hook useEffect was passed a dependency list that is not an array literal. This means we can't statically verify whether you've passed the correct dependencies.
  - `index.js:436`: React Hook useEffect has missing dependencies: 'options.preventDefault', 'options.target', 'options.actInsideInputWithModifier', 'keysToWatch', and 'keyCodes'
  - `index.js:505`: React Hook useMemo has a missing dependency: 'store'
  - `index.js:950`: React Hook useCallback has a missing dependency: 'store'
  - `index.js:987`: React Hook useCallback has a missing dependency: 'store'
  - `index.js:1003`: React Hook useMemo has missing dependencies: 'edgeQueue', and 'nodeQueue'
  - `index.js:1048`: React Hook useMemo has missing dependencies: 'store', 'batchContext.nodeQueue', and 'batchContext.edgeQueue'
  - `index.js:1222`: React Hook useMemo has missing dependencies: 'viewportHelper', and 'generalHelper'
  - `index.js:1242`: React Hook useEffect has missing dependencies: 'store', and 'deleteElements'
  - `index.js:1248`: React Hook useEffect has a missing dependency: 'store'
  - `index.js:1266`: React Hook useEffect has missing dependencies: 'store', and 'domNode'
  - `index.js:1277`: The ref's value `.current` is accessed directly in the effect cleanup function.
  - `index.js:1278`: The ref's value `.current` is accessed directly in the effect cleanup function.
  - `index.js:1308`: React Hook useCallback has a missing dependency: 'store'
  - `index.js:1316`: React Hook useEffect has missing dependencies: 'maxZoom', 'defaultViewport', 'translateExtent', 'store', and 'minZoom'
  - `index.js:1716`: React Hook useCallback has a missing dependency: 'store'
  - `index.js:1757`: Expected expression to be used
  - `index.js:2125`: React Hook useCallback received a function whose dependencies are unknown.
  - `index.js:2174`: React Hook useEffect has a missing dependency: 'resizeObserver'
  - `index.js:2183`: React Hook useEffect has a missing dependency: 'resizeObserver'
  - `index.js:2201`: React Hook useEffect has a missing dependency: 'store'
  - `index.js:2454`: React Hook useMemo has a missing dependency: 'store'
  - `index.js:2940`: React Hook useCallback has missing dependencies: 'onError', and 'id'
  - `index.js:3086`: React Hook useEffect has a missing dependency: 'rfInstance'
  - `index.js:3105`: React Hook useEffect has a missing dependency: 'store'
  - `index.js:3225`: React Hook useEffect has a missing dependency: 'store'
  - `index.js:3242`: React Hook useEffect has a missing dependency: 'store'
  - `index.js:3544`: `Set` accepts an iterable, so it's unnecessary to convert the iterable to an array.
  - `index.js:3554`: `Set` accepts an iterable, so it's unnecessary to convert the iterable to an array.
  - `index.js:3892`: React Hook useCallback has a missing dependency: 'store'
  - `index.js:4121`: React Hook useEffect has a missing dependency: 'store'
  - `index.js:4124`: React Hook useEffect has a missing dependency: 'store'
  - `index.js:4127`: React Hook useEffect has a missing dependency: 'store'
  - `index.js:4170`: React Hook useEffect has a missing dependency: 'store'
  - `index.js:4365`: React Hook useEffect has missing dependencies: 'symbol', and 'store'
  - `index.js:4368`: React Hook useEffect has missing dependencies: 'store', and 'symbol'
  - `index.js:4385`: React Hook useEffect has missing dependencies: 'store', and 'symbol'
  - `index.js:4389`: React Hook useEffect has missing dependencies: 'store', and 'symbol'
  - `index.js:4733`: React Hook useEffect has a missing dependency: 'store'
  - `index.js:4761`: React Hook useCallback has missing dependencies: 'onNodeClick', and 'store'
  - `index.js:4811`: React Hook useCallback received a function whose dependencies are unknown.
  - `index.js:4872`: React Hook useEffect has missing dependencies: 'resizeDirection', 'store', and 'id'

  </details>
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: style, showZoom, showFitView, showInteractive, fitViewOptions, onZoomIn, onZoomOut, onFitView, onInteractiveChange, className, children, position, orientation, aria-label. Add a type to each one. _Effort: medium._
- **Input count.** The component takes 14 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: className, children, aria-label. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Bundle size.** The component's code is 161.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 27.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 127.8 KB of code from outside its repository, mostly from d3-selection, d3-transition, d3-zoom. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ControlButton"] --> c["Controls"]
  p1["FitViewIcon"] --> c
  p2["Fragment"] --> c
  p3["LockIcon"] --> c
  p4["MinusIcon"] --> c
  p5["Panel"] --> c
  p6["PlusIcon"] --> c
  p7["UnlockIcon"] --> c
  c --> u0["ComponentDecisionTree"]
```

**Components built on Controls**

- [ComponentDecisionTree](../rhodist-pilot-spark-web/spark-componentdecisiontree.md)

## Similarity

```mermaid
quadrantChart
    title Controls
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Controls: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialogPortal: [0.40, 0.51]
    CursorHandle: [0.40, 0.57]
    DialogPortal: [0.40, 0.51]
    Follower: [0.40, 0.46]
    ListboxOptions: [0.40, 0.62]
    MenuItems: [0.40, 0.61]
    NavigationMenuContent: [0.40, 0.56]
    NumberFieldScrubAreaCursor: [0.40, 0.82]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AlertDialogPortal](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogportal.md) | @radix-ui/react-alert-dialog | React | 70.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one has an icon that can draw a picture. Not found in this one: what it is for. Not found in AlertDialogPortal: what it is for and what it is made of. |
| [CursorHandle](../compose-foundation/foundation-cursorhandle.md) | foundation | Jetpack Compose | 74.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one has an icon that can draw a picture. Not found in this one: what it is for. Not found in CursorHandle: what it is for and what it is made of. |
| [DialogPortal](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogportal.md) | @radix-ui/react-dialog | React | 71.0 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one has an icon that can draw a picture. Not found in this one: what it is for. Not found in DialogPortal: what it is for and what it is made of. |
| [Follower](../vueuc/vueuc-follower.md) | vueuc | Vue | 68.2 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one has an icon that can draw a picture. Not found in this one: what it is for. Not found in Follower: what it is for and what it is made of. |
| [ListboxOptions](../rhodist-pilot-headlessui/headlessui-react-listboxoptions.md) | @headlessui/react | React | 77.7 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one has an icon that can draw a picture. Not found in this one: what it is for. Not found in ListboxOptions: what it is for and what it is made of. |
| [MenuItems](../rhodist-pilot-headlessui/headlessui-react-menuitems.md) | @headlessui/react | React | 76.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one has an icon that can draw a picture. Not found in this one: what it is for. Not found in MenuItems: what it is for and what it is made of. |
| [NavigationMenuContent](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenucontent.md) | @radix-ui/react-navigation-menu | React | 74.2 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one has an icon that can draw a picture. Not found in this one: what it is for. Not found in NavigationMenuContent: what it is for and what it is made of. |
| [NumberFieldScrubAreaCursor](../mui-base-ui/base-ui-react-numberfieldscrubareacursor.md) | @base-ui/react | React | 89.3 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one has an icon that can draw a picture. Not found in this one: what it is for. Not found in NumberFieldScrubAreaCursor: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
