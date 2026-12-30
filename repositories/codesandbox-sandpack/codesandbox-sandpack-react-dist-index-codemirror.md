---
name: CodeMirror
repository: codesandbox/sandpack
source: dist/index.mjs
framework: React
written or installed: installed
author: CodeSandbox
score: 64.88
findings:
  - component description
  - composed content
  - few runtime dependencies
  - form integration
  - import hygiene
  - loading state handling
  - no dead code
  - no direct markup
  - semantic elements
  - simple functions
  - small files
  - ssr compatibility
  - style overrides
  - translatable text
  - tree shakability
very similar components:
  - CodeMirror · @codesandbox/sandpack-react
component version: 2.20.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# CodeMirror

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CodeMirror
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["CodeMirror"]{0.8800, 1.0000, 1.0000, 0.0000, 0.1667, 0.4333, 1.0000, 0.6667, 0.5000, 0.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 19 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 228.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 38.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 1.4 MB of code from outside its repository, mostly from @codemirror/view, @codemirror/state, @codemirror/language. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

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

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Internationalization

- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Security

- **HTML written directly.** The component writes HTML directly, skipping its framework's safety checks. Let the framework write the content. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Fragment"] --> c["CodeMirror"]
```

## Similarity

```mermaid
quadrantChart
    title CodeMirror
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CodeMirror · codesandbox/sandpack-react: [0.93, 0.50] radius: 8, color: #1a7f37
    CodeMirror · codesandbox/sandpack-react: [0.89, 0.50]
    Input: [0.42, 0.68]
    ComboboxInput: [0.36, 0.75]
    Combobox.Input: [0.35, 0.75]
    NumberFieldInput: [0.34, 0.74]
    Stepper.Input: [0.34, 0.67]
    NzSelectSearch: [0.34, 0.56]
    OneTimePasswordFieldInput: [0.34, 0.66]
```

The most similar is CodeMirror · @codesandbox/sandpack-react. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CodeMirror · @codesandbox/sandpack-react](codesandbox-sandpack-react-dist-unstyled-index-codemirror.md) | @codesandbox/sandpack-react | React | 64.9 | Both are text fields. Both have a text field that can carry a label, suggest entries, respond to keys and take focus. | — |
| [Input](../react-component-input/rc-component-input-input.md) | @rc-component/input | React | 75.7 | Both are text fields. Both can take focus, have a text field that can suggest entries and respond to keys, and have text that can show content. | Only this one has a text field that can carry a label and take focus. Only Input has a text field that can react to focus, and has a button that can take focus and carry a label. |
| [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) | @base-ui/react | React | 79.7 | Both are text fields. Both can take focus, have a text field that can carry a label and respond to keys, and have text that can show content. | Only this one has a text field that can suggest entries and take focus, and has text in a text field. Only ComboboxInput has a text field that can work in a form, be required and react to focus. |
| [Combobox.Input](../rhodist-pilot-spark-web/spark-ui-components-combobox-input.md) | @spark-ui/components | React | 79.7 | Both are text fields. Both have a text field that can carry a label and respond to keys, and have text that can show content. | Only this one has a text field that can suggest entries and take focus, and has text in a text field. Only Combobox.Input has a text field that can be pressed, carry a description and be marked invalid. |
| [NumberFieldInput](../mui-base-ui/base-ui-react-numberfieldinput.md) | @base-ui/react | React | 79.4 | Both are text fields. Both have a text field that can carry a label, suggest entries and respond to keys. | Only this one has a text field that can take focus, has text that can show content, and has text in a text field. Only NumberFieldInput has a text field that can react to pasting, be required and be marked invalid. |
| [Stepper.Input](../rhodist-pilot-spark-web/spark-ui-components-stepper-input.md) | @spark-ui/components | React | 75.3 | Both are text fields. Both have a text field that can carry a label, suggest entries and respond to keys. | Only this one has a text field that can take focus, has text that can show content, and has text in a text field. Only Stepper.Input has a text field that can react to pasting, be required and be marked invalid. |
| [NzSelectSearch](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzselectsearch.md) | ng-zorro-antd | Angular | 68.3 | Both are text fields. Both can appear only sometimes, have a text field that can suggest entries, and have text. | Only this one has a text field that can carry a label, respond to keys and take focus. Only NzSelectSearch has a text field that can take focus when shown, be disabled and change a value. |
| [OneTimePasswordFieldInput](../rhodist-pilot-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldinput.md) | @radix-ui/react-one-time-password-field | React | 74.6 | Both are text fields. Both have a text field that can carry a label, suggest entries and respond to keys, and have text that can show content. | Only this one has a text field that can take focus, and has text in a text field. Only OneTimePasswordFieldInput has a text field that can be pressed, check a pattern and ask for a kind of keyboard. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
