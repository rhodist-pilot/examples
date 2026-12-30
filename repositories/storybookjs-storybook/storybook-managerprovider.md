---
name: ManagerProvider
repository: storybookjs/storybook
source: dist/manager-api/index.js
framework: React
written or installed: installed
owner: none
score: 61.82
findings:
  - component description
  - few inputs
  - few runtime dependencies
  - few todos
  - import hygiene
  - input documentation
  - loading state handling
  - no known vulnerabilities
  - required input defaults
  - simple functions
  - small files
  - ssr compatibility
  - tree shakability
  - typed inputs
very similar components: none
component version: 10.5.4
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ManagerProvider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ManagerProvider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ManagerProvider"]{1.0000, 0.5000, 0.0000, 0.1667, 0.4333, 0.8800, 1.0000, 0.6349, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: api, state, provider, store, fullAPI, provider, globalParameters, kindParameters, stories, value, store, provider, singleStory, docsOptions, url, id, url, version, type, source, refId, type, store, fullAPI, provider, globals, storyGlobals, userGlobals, globals, storyGlobals, userGlobals, globals, globalTypes, store, provider, singleStory, store, notifications, notifications, provider, fullAPI, provider, store, navigate, fullAPI, store, fullAPI, provider, fullAPI, store, navigate, provider, state, storyId, viewMode, docsOptions, id, refId, id, refId, storyId, viewMode, id, id, kind, title, story, name, storyId, storyId, args, filters, state, singleStory, store, navigate, provider, fullAPI, userGlobals, initialGlobals, store, asset, subpath, versioned, renderer, ref, color, size, fullAPI, store, provider, data, children, effect, filter, children, universalTestProviderStore, useUniversalStore. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 17 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 1.4 MB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 210.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 313.8 KB of code from outside its repository, mostly from @storybook/icons, semver, @storybook/global. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 168 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 3129 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 4 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Import structure.** The code has 24 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 147 errors. Fix each one. This does not affect the score. _Effort: medium._

  <details>
  <summary>All 147</summary>

  - `index.js:89`: Expected expression to be used
  - `index.js:112`: Expected expression to be used
  - `index.js:114`: Expected expression to be used
  - `index.js:117`: Expected expression to be used
  - `index.js:121`: Expected expression to be used
  - `index.js:122`: Expected expression to be used
  - `index.js:129`: Expected expression to be used
  - `index.js:131`: Expected expression to be used
  - `index.js:133`: Expected expression to be used
  - `index.js:136`: Expected expression to be used
  - `index.js:156`: Expected expression to be used
  - `index.js:201`: Expected expression to be used
  - `index.js:240`: Expected expression to be used
  - `index.js:269`: Expected expression to be used
  - `index.js:299`: Expected expression to be used
  - `index.js:329`: Expected expression to be used
  - `index.js:332`: Expected expression to be used
  - `index.js:352`: Expected expression to be used
  - `index.js:398`: Expected expression to be used
  - `index.js:408`: Expected expression to be used
  - `index.js:453`: Expected expression to be used
  - `index.js:456`: Expected expression to be used
  - `index.js:469`: Expected expression to be used
  - `index.js:513`: Parameter 'fullAPI' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:568`: Expected expression to be used
  - `index.js:683`: this expression is assigned to itself
  - `index.js:683`: Expected expression to be used
  - `index.js:708`: Expected expression to be used
  - `index.js:753`: Expected expression to be used
  - `index.js:761`: Expected expression to be used
  - `index.js:789`: Unnecessary escape character '/'
  - `index.js:789`: Unnecessary escape character '/'
  - `index.js:793`: Expected expression to be used
  - `index.js:843`: Expected expression to be used
  - `index.js:847`: Expected expression to be used
  - `index.js:855`: Expected expression to be used
  - `index.js:880`: Expected expression to be used
  - `index.js:906`: Parameter 'ready' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:910`: Expected expression to be used
  - `index.js:933`: Promise executor functions should not be `async`.
  - `index.js:948`: Expected expression to be used
  - `index.js:1006`: Expected expression to be used
  - `index.js:1012`: Expected expression to be used
  - `index.js:1020`: Expected expression to be used
  - `index.js:1257`: Expected expression to be used
  - `index.js:1260`: Expected expression to be used
  - `index.js:1271`: Empty fallbacks in spreads are unnecessary
  - `index.js:1318`: Expected expression to be used
  - `index.js:1340`: Expected expression to be used
  - `index.js:1348`: Expected expression to be used
  - `index.js:1372`: Expected expression to be used
  - `index.js:1374`: Expected expression to be used
  - `index.js:1382`: Expected expression to be used
  - `index.js:1417`: Expected expression to be used
  - `index.js:1466`: Expected expression to be used
  - `index.js:1482`: Expected expression to be used
  - `index.js:1483`: Expected expression to be used
  - `index.js:1588`: Expected expression to be used
  - `index.js:1604`: Expected expression to be used
  - `index.js:1612`: Expected expression to be used
  - `index.js:1616`: Expected expression to be used
  - `index.js:1631`: Expected expression to be used
  - `index.js:1656`: Expected expression to be used
  - `index.js:1659`: Expected expression to be used
  - `index.js:1668`: Expected expression to be used
  - `index.js:1671`: Expected expression to be used
  - `index.js:1683`: Expected expression to be used
  - `index.js:1707`: Expected expression to be used
  - `index.js:1747`: Expected expression to be used
  - `index.js:1748`: Expected expression to be used
  - `index.js:1800`: Expected expression to be used
  - `index.js:1804`: Expected expression to be used
  - `index.js:1833`: Expected expression to be used
  - `index.js:1901`: Expected expression to be used
  - `index.js:1933`: Expected expression to be used
  - `index.js:1954`: Expected expression to be used
  - `index.js:2008`: Expected expression to be used
  - `index.js:2018`: Expected expression to be used
  - `index.js:2026`: Expected expression to be used
  - `index.js:2063`: Expected expression to be used
  - `index.js:2158`: Expected expression to be used
  - `index.js:2167`: Expected expression to be used
  - `index.js:2182`: Expected expression to be used
  - `index.js:2191`: Expected expression to be used
  - `index.js:2201`: Expected expression to be used
  - `index.js:2215`: Expected expression to be used
  - `index.js:2221`: Expected expression to be used
  - `index.js:2224`: Expected expression to be used
  - `index.js:2231`: Expected expression to be used
  - `index.js:2238`: Expected expression to be used
  - `index.js:2242`: Expected expression to be used
  - `index.js:2254`: Expected expression to be used
  - `index.js:2262`: Expected expression to be used
  - `index.js:2269`: Expected expression to be used
  - `index.js:2288`: Expected expression to be used
  - `index.js:2304`: Expected expression to be used
  - `index.js:2307`: Expected expression to be used
  - `index.js:2321`: Expected expression to be used
  - `index.js:2329`: Expected expression to be used
  - `index.js:2379`: Expected expression to be used
  - `index.js:2387`: Parameter 'err' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:2390`: Parameter 'err' is declared but never used. Unused parameters should start with a '\_'.
  - `index.js:2448`: Expected expression to be used
  - `index.js:2483`: Expected expression to be used
  - `index.js:2516`: Expected expression to be used
  - `index.js:2541`: Expected expression to be used
  - `index.js:2542`: Expected expression to be used
  - `index.js:2546`: Expected expression to be used
  - `index.js:2559`: Expected expression to be used
  - `index.js:2564`: Expected expression to be used
  - `index.js:2567`: Expected expression to be used
  - `index.js:2603`: Empty fallbacks in spreads are unnecessary
  - `index.js:2636`: Expected expression to be used
  - `index.js:2641`: Expected expression to be used
  - `index.js:2650`: Redundant double negation
  - `index.js:2702`: Expected expression to be used
  - `index.js:2709`: Expected expression to be used
  - `index.js:2712`: Expected expression to be used
  - `index.js:2737`: Expected expression to be used
  - `index.js:2746`: Expected expression to be used
  - `index.js:2757`: Expected expression to be used
  - `index.js:2787`: Expected expression to be used
  - `index.js:2810`: Expected expression to be used
  - `index.js:2812`: Expected expression to be used
  - `index.js:2821`: Expected expression to be used
  - `index.js:2844`: Expected expression to be used
  - `index.js:2846`: Expected expression to be used
  - `index.js:2847`: Expected expression to be used
  - `index.js:2864`: Expected expression to be used
  - `index.js:2911`: Expected expression to be used
  - `index.js:2950`: React Hook useMemo has a missing dependency: 'comboData'
  - `index.js:2950`: React Hook useMemo has unnecessary dependency: managerContext.state
  - `index.js:2950`: Using a spread operator here creates a new array unnecessarily.
  - `index.js:2954`: React Hook useMemo was passed a dependency list that is not an array literal. This means we can't statically verify whether you've passed the correct dependencies.
  - `index.js:2971`: React Hook useEffect was passed a dependency list that is not an array literal. This means we can't statically verify whether you've passed the correct dependencies.
  - `index.js:2996`: Expected expression to be used
  - `index.js:2997`: Expected expression to be used
  - `index.js:2997`: React Hook useEffect has missing dependencies: 'api', 'defaultState', and 'stateId'
  - `index.js:3008`: React Hook useMemo has missing dependencies: 'setState', 'api', and 'defaultState'
  - `index.js:3013`: Expected expression to be used
  - `index.js:3017`: Expected expression to be used
  - `index.js:3067`: Expected to call `super()`.
  - `index.js:3068`: Expected expression to be used
  - `index.js:3089`: Expected expression to be used
  - `index.js:3117`: Expected expression to be used
  - `index.js:3120`: Expected expression to be used
  - `index.js:3139`: Expected expression to be used

  </details>
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 98 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: api, state, provider, store, fullAPI, provider, globalParameters, kindParameters, stories, value, store, provider, singleStory, docsOptions, url, id, url, version, type, source, refId, type, store, fullAPI, provider, globals, storyGlobals, userGlobals, globals, storyGlobals, userGlobals, globals, globalTypes, store, provider, singleStory, store, notifications, notifications, provider, fullAPI, provider, store, navigate, fullAPI, store, fullAPI, provider, fullAPI, store, navigate, provider, state, storyId, viewMode, docsOptions, id, refId, id, refId, storyId, viewMode, id, id, kind, title, story, name, storyId, storyId, args, filters, state, singleStory, store, navigate, provider, fullAPI, userGlobals, initialGlobals, store, asset, subpath, versioned, renderer, ref, color, size, fullAPI, store, provider, data, children, effect, filter, children, universalTestProviderStore, useUniversalStore. Add a type to each one. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: api, provider, store, fullAPI, provider, globalParameters, kindParameters, stories, value, store, provider, url, id, url, version, source, store, fullAPI, provider, globals, storyGlobals, userGlobals, globals, storyGlobals, userGlobals, globals, globalTypes, store, provider, store, notifications, notifications, provider, fullAPI, provider, store, navigate, fullAPI, store, fullAPI, provider, fullAPI, store, navigate, provider, viewMode, id, id, viewMode, id, id, kind, args, filters, store, navigate, provider, fullAPI, userGlobals, initialGlobals, store, versioned, renderer, fullAPI, store, provider, children, effect, children, universalTestProviderStore, useUniversalStore. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: semver 7.8.0 (moderate, GHSA-rfgr-cjwv-66j6, fixed in 7.8.6). Update or replace them, critical ones first. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["EffectOnMount"] --> c["ManagerProvider"]
  p1["ManagerConsumer"] --> c
  p2["ManagerContext.Provider"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ManagerProvider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ManagerProvider: [0.93, 0.50] radius: 8, color: #1a7f37
    A: [0.14, 0.68]
    Affix: [0.14, 0.56]
    Ai: [0.14, 0.92]
    AlertDescription: [0.14, 0.39]
    AlertDialog: [0.14, 0.65]
    AlertDialog.Body: [0.14, 0.78]
    AlertDialogProvider: [0.14, 0.87]
    AnimatedButtons: [0.14, 0.51]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [Affix](../rhodist-pilot-naive-ui/naive-ui-affix.md) | naive-ui | Vue | 65.7 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [Ai](../rhodist-pilot-spark-android/spark-ai.md) | spark | Jetpack Compose | 87.0 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDescription](../rhodist-pilot-bits-ui/docs-alertdescription.md) | docs | Svelte | 55.4 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialog.md) | @radix-ui/react-alert-dialog | React | 70.8 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog.Body](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-body.md) | @spark-ui/components | React | 78.6 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogProvider](../rhodist-pilot-spark-web/spark-ui-components-alertdialogprovider.md) | @spark-ui/components | React | 83.8 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AnimatedButtons](../rhodist-pilot-spark-web/spark-animatedbuttons.md) | spark | React | 62.4 | Both can show content, and have room for content. | Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
