---
name: SandpackConsole
repository: codesandbox/sandpack
source: dist/index.mjs
framework: React
written or installed: installed
author: CodeSandbox
score: 67.25
findings:
  - boolean input hygiene
  - composed content
  - empty state handling
  - few inputs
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
  - translatable text
  - tree shakability
very similar components: none
component version: 2.20.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SandpackConsole

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SandpackConsole
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SandpackConsole"]{1.0000, 1.0000, 0.7952, 0.4286, 0.1667, 0.4333, 1.0000, 0.4000, 0.3091, 0.0000, 0.8696}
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

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 228.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 38.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 1.4 MB of code from outside its repository, mostly from @codemirror/view, @codemirror/state, @codemirror/language. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 8 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 3 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Documentation

- **Input documentation.** Undocumented inputs: clientId, showHeader, showSyntaxError, showSetupProgress, showRestartButton, showResetConsoleButton, maxMessageCount, onLogsChange, resetOnPreviewRestart, standalone, actionsChildren. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Code Quality

- **Complexity.** One function has 144 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 5256 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Unused code.** The component contains 2 pieces of code that can never run or that nothing uses. Remove it. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 68 errors. Fix each one. This does not affect the score. _Effort: medium._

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
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **On/off inputs.** Some on/off inputs look like one choice split into several: showHeader / showSyntaxError / showSetupProgress / showRestartButton / showResetConsoleButton. Combine them into a single input that lists the options. _Effort: large._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Security

- **HTML written directly.** The component writes HTML directly, skipping its framework's safety checks. Let the framework write the content. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Ansi"] --> c["SandpackConsole"]
  p1["CleanIcon"] --> c
  p2["CodeMirror"] --> c
  p3["ConsoleIcon"] --> c
  p4["ConsoleList"] --> c
  p5["DependenciesProgress"] --> c
  p6["Fragment"] --> c
  p7["Header"] --> c
  p8["RestartIcon"] --> c
  p9["RoundedButton"] --> c
  p10["2 more"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SandpackConsole
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SandpackConsole · codesandbox/sandpack-react: [0.93, 0.50] radius: 8, color: #1a7f37
    SandpackConsole · codesandbox/sandpack-react: [0.62, 0.50]
    PromoBanner: [0.61, 0.34]
    TooltipTriggerDetachTest: [0.61, 0.60]
    SelectValueChildTest: [0.57, 0.62]
    AccordionHiddenUntilFoundTest: [0.55, 0.67]
    AccordionMultiHiddenUntilFoundTest: [0.55, 0.67]
    AlertDialogForceMountTest: [0.55, 0.65]
    CollapsibleForceMountTest: [0.55, 0.65]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SandpackConsole · @codesandbox/sandpack-react](codesandbox-sandpack-react-dist-unstyled-index-sandpackconsole.md) | @codesandbox/sandpack-react | React | 67.3 | Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Not found in either: what it is for. |
| [PromoBanner](../rhodist-pilot-acme-storefront/acme-storefront-promobanner.md) | @acme/storefront | Vue | 57.9 | Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Not found in either: what it is for. |
| [TooltipTriggerDetachTest](../rhodist-pilot-bits-ui/tests-tooltiptriggerdetachtest.md) | tests | Svelte | 73.3 | Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Not found in this one: what it is for. |
| [SelectValueChildTest](../rhodist-pilot-bits-ui/tests-selectvaluechildtest.md) | tests | Svelte | 74.7 | Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Only this one has a button and text. Only SelectValueChildTest has text in a main and a button in a main. Not found in this one: what it is for. |
| [AccordionHiddenUntilFoundTest](../rhodist-pilot-bits-ui/tests-accordionhiddenuntilfoundtest.md) | tests | Svelte | 77.5 | Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Only this one has a button and text. Only AccordionHiddenUntilFoundTest has text in a main and a button in a main. Not found in this one: what it is for. |
| [AccordionMultiHiddenUntilFoundTest](../rhodist-pilot-bits-ui/tests-accordionmultihiddenuntilfoundtest.md) | tests | Svelte | 77.5 | Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Only this one has a button and text. Only AccordionMultiHiddenUntilFoundTest has text in a main and a button in a main. Not found in this one: what it is for. |
| [AlertDialogForceMountTest](../rhodist-pilot-bits-ui/tests-alertdialogforcemounttest.md) | tests | Svelte | 76.0 | Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Only this one has a button and text. Only AlertDialogForceMountTest has text in a main and a button in a main. Not found in this one: what it is for. |
| [CollapsibleForceMountTest](../rhodist-pilot-bits-ui/tests-collapsibleforcemounttest.md) | tests | Svelte | 76.5 | Both can appear only sometimes, have a button that can be pressed, and have text that can show content. | Only this one has a button and text. Only CollapsibleForceMountTest has text in a main and a button in a main. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
