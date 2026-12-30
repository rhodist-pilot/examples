---
name: SandpackCodeViewer
repository: codesandbox/sandpack
source: dist/unstyled/index.mjs
framework: React
written or installed: installed
author: CodeSandbox
score: 64.48
findings:
  - boolean input hygiene
  - component description
  - composed content
  - empty state handling
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - loading state handling
  - no dead code
  - no direct markup
  - null tolerance
  - pluralization
  - simple functions
  - small files
  - ssr compatibility
  - style overrides
  - tree shakability
very similar components:
  - SandpackCodeEditor · @codesandbox/sandpack-react
  - SandpackCodeEditor · @codesandbox/sandpack-react
  - SandpackCodeViewer · @codesandbox/sandpack-react
component version: 2.20.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SandpackCodeViewer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SandpackCodeViewer
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SandpackCodeViewer"]{1.0000, 1.0000, 0.7500, 0.2449, 0.1667, 0.4333, 1.0000, 0.0000, 0.4286, 0.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 217.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 35.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 1.4 MB of code from outside its repository, mostly from @codemirror/view, @codemirror/state, @codemirror/language. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: showTabs, showLineNumbers, code, wrapContent. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 144 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 5647 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Unused code.** The component contains 2 pieces of code that can never run or that nothing uses. Remove it. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 74 errors. Fix each one. This does not affect the score. _Effort: medium._

  <details>
  <summary>All 74</summary>

  - `index.mjs:61`: Expected expression to be used
  - `index.mjs:514`: Do not use `new Array(singleArgument)`.
  - `index.mjs:643`: React Hook useEffect has a missing dependency: 'setPreferredTheme'
  - `index.mjs:1798`: Expected expression to be used
  - `index.mjs:1799`: Expected expression to be used
  - `index.mjs:1834`: Expected expression to be used
  - `index.mjs:1835`: Expected expression to be used
  - `index.mjs:1860`: Redundant double negation
  - `index.mjs:1892`: React Hook useCallback has missing dependencies: 'customSetup.npmRegistries', 'options.bundlerTimeOut', 'options.startRoute', 'options', 'unregisterAllClients', 'sandboxId', 'options.experimental\_enableServiceWorker', 'teamId', 'options.experimental\_enableStableServiceWorkerId', 'options.logLevel', 'options.bundlerURL', 'handleMessage', 'setState', 'asyncSandpackId', 'options.fileResolver', 'customSetup', 'options.externalResources', and 'options.skipEval'
  - `index.mjs:1926`: React Hook useCallback has a missing dependency: 'unregisterBundler'
  - `index.mjs:1953`: React Hook useCallback has a missing dependency: 'setState'
  - `index.mjs:1979`: React Hook useCallback has missing dependencies: 'options.initModeObserverOptions', 'options', and 'options.autorun'
  - `index.mjs:1983`: Expected expression to be used
  - `index.mjs:1994`: Expected expression to be used
  - `index.mjs:1995`: Expected expression to be used
  - `index.mjs:2003`: Expected expression to be used
  - `index.mjs:2009`: React Hook useCallback has a complex expression in the dependency array.
  - `index.mjs:2009`: React Hook useCallback has a complex expression in the dependency array.
  - `index.mjs:2009`: React Hook useCallback has unnecessary dependency: unregisterAllClients
  - `index.mjs:2035`: Expected expression to be used
  - `index.mjs:2155`: Expected expression to be used
  - `index.mjs:2202`: React Hook useEffect has a missing dependency: 'setState'
  - `index.mjs:2247`: React Hook useEffect has missing dependencies: 'setState', and 'props'
  - `index.mjs:2374`: React Hook useEffect has a missing dependency: 'clientOperations'
  - `index.mjs:2476`: Expected expression to be used
  - `index.mjs:2485`: Expected expression to be used
  - `index.mjs:2494`: Expected expression to be used
  - `index.mjs:2502`: Expected expression to be used
  - `index.mjs:2582`: Expected expression to be used
  - `index.mjs:2791`: React Hook useCallback was passed a dependency list that is not an array literal. This means we can't statically verify whether you've passed the correct dependencies.
  - `index.mjs:2799`: Parameter 'update' is declared but never used. Unused parameters should start with a '\_'.
  - `index.mjs:2886`: Avoid passing children using a prop.
  - `index.mjs:2929`: React Hook useEffect has a missing dependency: 'setShouldInitEditor'
  - `index.mjs:2962`: React Hook useEffect has missing dependencies: 'filePath', and 'code'
  - `index.mjs:2967`: Expected expression to be used
  - `index.mjs:3013`: React Hook useEffect has missing dependencies: 'langSupport', 'highlightTheme', 'showInlineErrors', 'onCodeUpdate', 'extensions', 'setInternalCode', and 'extensionsKeymap'
  - `index.mjs:3017`: Expected expression to be used
  - `index.mjs:3057`: React hook useEffect depends on `extensions`, which changes every render
  - `index.mjs:3057`: React hook useEffect depends on `extensionsKeymap`, which changes every render
  - `index.mjs:3059`: React Hook useEffect has a missing dependency: 'editorState'
  - `index.mjs:3064`: React Hook useEffect has a missing dependency: 'internalCode'
  - `index.mjs:3086`: Expected expression to be used
  - `index.mjs:3089`: React Hook useEffect has a missing dependency: 'filePath'
  - `index.mjs:3090`: Expected expression to be used
  - `index.mjs:3263`: React Hook useEffect has missing dependencies: 'listen', and 'setState'
  - `index.mjs:3276`: React Hook useEffect has a complex expression in the dependency array.
  - `index.mjs:3280`: React Hook useEffect has a missing dependency: 'setState'
  - `index.mjs:3345`: React Hook useEffect has missing dependencies: 'sandpack', and 'clientPropsOverride'
  - `index.mjs:3412`: React Hook useEffect has missing dependencies: 'setLoadingMessage', 'setTotalDependencies', 'listen', and 'setIsReady'
  - `index.mjs:3457`: React Hook useEffect has missing dependencies: 'listen', and 'setLogs'
  - `index.mjs:3695`: Unexpected control character
  - `index.mjs:3812`: React Hook useEffect has a missing dependency: 'setParamsValues'
  - `index.mjs:3927`: React Hook useEffect has a missing dependency: 'setShouldShowStdout'
  - `index.mjs:4032`: Expected expression to be used
  - `index.mjs:4155`: React Hook useEffect has missing dependencies: 'updateFile', 'deleteFile', and 'listen'
  - `index.mjs:4214`: React Hook useEffect has missing dependencies: 'clientId', 'setBaseUrl', 'setBackEnabled', 'setForwardEnabled', 'listen', and 'setRelativeUrl'
  - `index.mjs:4299`: React Hook useEffect has missing dependencies: 'setComputedAutoHeight', and 'listen'
  - `index.mjs:4369`: React Hook useEffect has a missing dependency: 'sandpack'
  - `index.mjs:4848`: React Hook useCallback has a missing dependency: 'setState'
  - `index.mjs:4862`: React Hook useCallback has a missing dependency: 'setState'
  - `index.mjs:4896`: React Hook useEffect has missing dependencies: 'setState', 'listen', 'runAllTests', and 'onComplete'
  - `index.mjs:5033`: React Hook useEffect has a missing dependency: 'listen'
  - `index.mjs:5177`: Catch parameter '\_b' is caught but never used.
  - `index.mjs:5180`: Catch parameter 'e' is caught but never used.
  - `index.mjs:5339`: Do not use `new Array(singleArgument)`.
  - `index.mjs:5346`: Catch parameter '\_b' is caught but never used.
  - `index.mjs:5423`: React Hook useEffect has missing dependencies: 'listen', and 'setLogs'
  - `index.mjs:5489`: Expected expression to be used
  - `index.mjs:5552`: Expected expression to be used
  - `index.mjs:5553`: Expected expression to be used
  - `index.mjs:5554`: Expected expression to be used
  - `index.mjs:5555`: Expected expression to be used
  - `index.mjs:5649`: React Hook useEffect has a missing dependency: 'onDragMove'
  - `index.mjs:5658`: React Hook useEffect has missing dependencies: 'setConsoleVisibility', and 'options'

  </details>
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **On/off inputs.** Some on/off inputs look like one choice split into several: showTabs / showLineNumbers. Combine them into a single input that lists the options. _Effort: large._

#### Security

- **HTML written directly.** The component writes HTML directly, skipping its framework's safety checks. Let the framework write the content. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CodeMirror"] --> c["SandpackCodeViewer"]
  p1["FileTabs"] --> c
  p2["RunButton$1"] --> c
  p3["SandpackStack"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SandpackCodeViewer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SandpackCodeViewer · codesandbox/sandpack-react: [0.93, 0.50] radius: 8, color: #1a7f37
    SandpackCodeEditor · codesandbox/sandpack-react: [0.82, 0.56]
    SandpackCodeEditor · codesandbox/sandpack-react: [0.82, 0.56]
    SandpackCodeViewer · codesandbox/sandpack-react: [0.82, 0.50]
    TabPanel: [0.58, 0.46]
    Tabs.Content: [0.46, 0.78]
    TabsPanel: [0.46, 0.86]
    TabsContent · radix-ui/react-tabs: [0.41, 0.75]
    TabsContent · bits-ui: [0.40, 0.59]
```

The most similar is SandpackCodeEditor · @codesandbox/sandpack-react. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SandpackCodeEditor · @codesandbox/sandpack-react](codesandbox-sandpack-react-dist-index-sandpackcodeeditor.md) | @codesandbox/sandpack-react | React | 68.3 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can carry a label. | — |
| [SandpackCodeEditor · @codesandbox/sandpack-react](codesandbox-sandpack-react-dist-unstyled-index-sandpackcodeeditor.md) | @codesandbox/sandpack-react | React | 68.3 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can carry a label. | — |
| [SandpackCodeViewer · @codesandbox/sandpack-react](codesandbox-sandpack-react-dist-index-sandpackcodeviewer.md) | @codesandbox/sandpack-react | React | 64.5 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can carry a label. | — |
| [TabPanel](../rhodist-pilot-acme-design-system/acme-react-tabpanel.md) | @acme/react | React | 62.1 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can carry a label. | Only TabPanel has a tab panel that can show content, and has room for content in a tab panel. |
| [Tabs.Content](../rhodist-pilot-spark-web/spark-ui-components-tabs-content.md) | @spark-ui/components | React | 81.0 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can carry a label. | Only Tabs.Content has a tab panel that can show content, take focus and be hidden. |
| [TabsPanel](../mui-base-ui/base-ui-react-tabspanel.md) | @base-ui/react | React | 86.0 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can carry a label. | Only TabsPanel has a tab panel that can show content, take focus and be hidden. |
| [TabsContent · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabscontent.md) | @radix-ui/react-tabs | React | 79.6 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can carry a label. | Only TabsContent · @radix-ui/react-tabs has a tab panel that can show content, take focus and be hidden. |
| [TabsContent · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabscontent.md) | bits-ui | Svelte | 69.7 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can carry a label. | Only TabsContent · bits-ui has a tab panel that can show content, take focus and be hidden. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
