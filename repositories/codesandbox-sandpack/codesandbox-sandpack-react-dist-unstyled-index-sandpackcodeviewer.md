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
rhodist version: source-42e1f44fabbe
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

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 217829 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 35097 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 1.4 MB of code from outside its repository, most of it from @codemirror/view, @codemirror/state, @codemirror/language. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: showTabs, showLineNumbers, code, wrapContent. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 144. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 5647 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Dead code.** Remove the 2 pieces of dead code — statements that can never run, and private declarations nothing uses. _Effort: small._
- **Lint violations.** Fix these 74 errors. This does not affect the score. _Effort: medium._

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
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: showTabs / showLineNumbers. _Effort: large._

#### Security

- **Markup written around the framework.** Write content through the framework rather than around it. Markup assigned straight into the render tree — an innerHTML write, a web view handed an HTML string — bypasses the framework's own injection safeguards. _Effort: medium._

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
    TabsPanel: [0.46, 0.84]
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
| [TabsPanel](../mui-base-ui/base-ui-react-tabspanel.md) | @base-ui/react | React | 85.0 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can carry a label. | Only TabsPanel has a tab panel that can show content, take focus and be hidden. |
| [TabsContent · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabscontent.md) | @radix-ui/react-tabs | React | 79.6 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can carry a label. | Only TabsContent · @radix-ui/react-tabs has a tab panel that can show content, take focus and be hidden. |
| [TabsContent · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabscontent.md) | bits-ui | Svelte | 69.7 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can carry a label. | Only TabsContent · bits-ui has a tab panel that can show content, take focus and be hidden. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
