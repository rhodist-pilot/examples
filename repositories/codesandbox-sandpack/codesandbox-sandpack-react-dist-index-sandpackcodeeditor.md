---
name: SandpackCodeEditor
repository: codesandbox/sandpack
source: dist/index.mjs
framework: React
written or installed: installed
author: CodeSandbox
score: 68.31
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - loading state handling
  - no dead code
  - no direct markup
  - simple functions
  - small files
  - ssr compatibility
  - style overrides
  - tree shakability
very similar components:
  - SandpackCodeEditor · @codesandbox/sandpack-react
  - SandpackCodeViewer · @codesandbox/sandpack-react
  - SandpackCodeViewer · @codesandbox/sandpack-react
component version: 2.20.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SandpackCodeEditor

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SandpackCodeEditor
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SandpackCodeEditor"]{1.0000, 1.0000, 1.0000, 0.0000, 0.1667, 0.4333, 1.0000, 0.5000, 0.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 19 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 228892 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 38578 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 1.4 MB of code from outside its repository, most of it from @codemirror/view, @codemirror/state, @codemirror/language. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 144. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 5256 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Dead code.** Remove the 2 pieces of dead code — statements that can never run, and private declarations nothing uses. _Effort: small._
- **Lint violations.** Fix these 68 errors. This does not affect the score. _Effort: medium._

  <details>
  <summary>All 68</summary>

  - `index.mjs:69`: Expected expression to be used
  - `index.mjs:301`: Do not use `new Array(singleArgument)`.
  - `index.mjs:475`: React Hook useEffect has a missing dependency: 'setPreferredTheme'
  - `index.mjs:1612`: Expected expression to be used
  - `index.mjs:1613`: Expected expression to be used
  - `index.mjs:1650`: Expected expression to be used
  - `index.mjs:1651`: Expected expression to be used
  - `index.mjs:1671`: Redundant double negation
  - `index.mjs:1702`: React Hook useCallback has missing dependencies: 'options.experimental\_enableServiceWorker', 'options.experimental\_enableStableServiceWorkerId', 'options.logLevel', 'handleMessage', 'setState', 'options.bundlerURL', 'asyncSandpackId', 'customSetup', 'options.fileResolver', 'options.externalResources', 'options.skipEval', 'options.bundlerTimeOut', 'customSetup.npmRegistries', 'options.startRoute', 'options', 'unregisterAllClients', 'sandboxId', and 'teamId'
  - `index.mjs:1745`: React Hook useCallback has a missing dependency: 'unregisterBundler'
  - `index.mjs:1769`: React Hook useCallback has a missing dependency: 'setState'
  - `index.mjs:1784`: React Hook useCallback has missing dependencies: 'options', 'options.initModeObserverOptions', and 'options.autorun'
  - `index.mjs:1792`: Expected expression to be used
  - `index.mjs:1802`: Expected expression to be used
  - `index.mjs:1803`: Expected expression to be used
  - `index.mjs:1812`: Expected expression to be used
  - `index.mjs:1819`: React Hook useCallback has unnecessary dependency: unregisterAllClients
  - `index.mjs:1820`: React Hook useCallback has a complex expression in the dependency array.
  - `index.mjs:1821`: React Hook useCallback has a complex expression in the dependency array.
  - `index.mjs:1850`: Expected expression to be used
  - `index.mjs:1971`: Expected expression to be used
  - `index.mjs:2040`: React Hook useEffect has a missing dependency: 'setState'
  - `index.mjs:2084`: React Hook useEffect has missing dependencies: 'setState', and 'props'
  - `index.mjs:2181`: React Hook useEffect has a missing dependency: 'clientOperations'
  - `index.mjs:2435`: Expected expression to be used
  - `index.mjs:2444`: Expected expression to be used
  - `index.mjs:2452`: Expected expression to be used
  - `index.mjs:2459`: Expected expression to be used
  - `index.mjs:2496`: Expected expression to be used
  - `index.mjs:2500`: Expected expression to be used
  - `index.mjs:2753`: Parameter 'update' is declared but never used. Unused parameters should start with a '\_'.
  - `index.mjs:2883`: Avoid passing children using a prop.
  - `index.mjs:2930`: React Hook useEffect has a missing dependency: 'setShouldInitEditor'
  - `index.mjs:2970`: Expected expression to be used
  - `index.mjs:3033`: Expected expression to be used
  - `index.mjs:3087`: React hook useEffect depends on `extensions`, which changes every render
  - `index.mjs:3087`: React hook useEffect depends on `extensionsKeymap`, which changes every render
  - `index.mjs:3119`: Expected expression to be used
  - `index.mjs:3126`: React Hook useEffect has a missing dependency: 'filePath'
  - `index.mjs:3128`: Expected expression to be used
  - `index.mjs:3284`: React Hook useEffect has a missing dependency: 'setState'
  - `index.mjs:3350`: React Hook useEffect has missing dependencies: 'sandpack', and 'clientPropsOverride'
  - `index.mjs:3408`: React Hook useEffect has missing dependencies: 'setLoadingMessage', 'setTotalDependencies', 'listen', and 'setIsReady'
  - `index.mjs:3450`: Expected expression to be used
  - `index.mjs:3454`: React Hook useEffect has missing dependencies: 'listen', and 'setLogs'
  - `index.mjs:3797`: React Hook useEffect has a missing dependency: 'setParamsValues'
  - `index.mjs:3910`: React Hook useEffect has a missing dependency: 'setShouldShowStdout'
  - `index.mjs:4023`: Expected expression to be used
  - `index.mjs:4100`: React Hook useEffect has missing dependencies: 'updateFile', 'deleteFile', and 'listen'
  - `index.mjs:4255`: Expected expression to be used
  - `index.mjs:4425`: Expected expression to be used
  - `index.mjs:4760`: React Hook useCallback has a missing dependency: 'setState'
  - `index.mjs:4767`: React Hook useCallback has a missing dependency: 'setState'
  - `index.mjs:4801`: React Hook useEffect has missing dependencies: 'setState', 'listen', 'runAllTests', and 'onComplete'
  - `index.mjs:4947`: React Hook useEffect has a missing dependency: 'listen'
  - `index.mjs:5050`: Catch parameter '\_b' is caught but never used.
  - `index.mjs:5056`: Catch parameter 'e' is caught but never used.
  - `index.mjs:5237`: Do not use `new Array(singleArgument)`.
  - `index.mjs:5245`: Catch parameter '\_b' is caught but never used.
  - `index.mjs:5393`: React Hook useEffect has missing dependencies: 'listen', and 'setLogs'
  - `index.mjs:5447`: Expected expression to be used
  - `index.mjs:5466`: Expected expression to be used
  - `index.mjs:5527`: Expected expression to be used
  - `index.mjs:5528`: Expected expression to be used
  - `index.mjs:5529`: Expected expression to be used
  - `index.mjs:5530`: Expected expression to be used
  - `index.mjs:5641`: React Hook useEffect has a missing dependency: 'onDragMove'
  - `index.mjs:5650`: React Hook useEffect has missing dependencies: 'options', and 'setConsoleVisibility'

  </details>
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Security

- **Markup written around the framework.** Write content through the framework rather than around it. Markup assigned straight into the render tree — an innerHTML write, a web view handed an HTML string — bypasses the framework's own injection safeguards. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CodeMirror"] --> c["SandpackCodeEditor"]
  p1["FileTabs"] --> c
  p2["RunButton$1"] --> c
  p3["SandpackStack"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SandpackCodeEditor
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SandpackCodeEditor · codesandbox/sandpack-react: [0.93, 0.50] radius: 8, color: #1a7f37
    SandpackCodeEditor · codesandbox/sandpack-react: [0.82, 0.50]
    SandpackCodeViewer · codesandbox/sandpack-react: [0.82, 0.44]
    SandpackCodeViewer · codesandbox/sandpack-react: [0.82, 0.44]
    TabPanel: [0.58, 0.40]
    Tabs.Content: [0.46, 0.71]
    TabsPanel: [0.46, 0.79]
    TabsContent · radix-ui/react-tabs: [0.41, 0.69]
    TabsContent · bits-ui: [0.40, 0.52]
```

The most similar is SandpackCodeEditor · @codesandbox/sandpack-react. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SandpackCodeEditor · @codesandbox/sandpack-react](codesandbox-sandpack-react-dist-unstyled-index-sandpackcodeeditor.md) | @codesandbox/sandpack-react | React | 68.3 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can carry a label. | — |
| [SandpackCodeViewer · @codesandbox/sandpack-react](codesandbox-sandpack-react-dist-index-sandpackcodeviewer.md) | @codesandbox/sandpack-react | React | 64.5 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can carry a label. | — |
| [SandpackCodeViewer · @codesandbox/sandpack-react](codesandbox-sandpack-react-dist-unstyled-index-sandpackcodeviewer.md) | @codesandbox/sandpack-react | React | 64.5 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can carry a label. | — |
| [TabPanel](../rhodist-pilot-acme-design-system/acme-react-tabpanel.md) | @acme/react | React | 62.1 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can carry a label. | Only TabPanel has a tab panel that can show content, and has room for content in a tab panel. |
| [Tabs.Content](../rhodist-pilot-spark-web/spark-ui-components-tabs-content.md) | @spark-ui/components | React | 81.0 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can carry a label. | Only Tabs.Content has a tab panel that can show content, take focus and be hidden. |
| [TabsPanel](../mui-base-ui/base-ui-react-tabspanel.md) | @base-ui/react | React | 86.0 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can carry a label. | Only TabsPanel has a tab panel that can show content, take focus and be hidden. |
| [TabsContent · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabscontent.md) | @radix-ui/react-tabs | React | 79.6 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can carry a label. | Only TabsContent · @radix-ui/react-tabs has a tab panel that can show content, take focus and be hidden. |
| [TabsContent · bits-ui](../rhodist-pilot-bits-ui/bits-ui-tabscontent.md) | bits-ui | Svelte | 69.7 | Both are tab panels. Both can appear only sometimes, and have a tab panel that can carry a label. | Only TabsContent · bits-ui has a tab panel that can show content, take focus and be hidden. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
