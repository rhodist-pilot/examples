---
component: codesandbox/sandpack#dist/unstyled/index.mjs:SandpackCodeEditor
name: SandpackCodeEditor
repository: codesandbox/sandpack
origin: installed
owner: CodeSandbox
ownerSource: manifest
version: 2.20.0
score: 54.02
dimensions:
  accessibility: 0.75
  api-design: 1
  code-quality: 0.4333
  composition: 0
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.1667
  resilience: 0.5
  security: 0.8696
  testing: 0
  token-compliance: 1
  versioning: null
findings: 20
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - loading-state-handling
  - no-dead-code
  - no-direct-markup
  - semantic-elements
  - simple-functions
  - small-files
  - ssr-compatibility
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - tree-shakability
  - usage-examples
  - usage-guidance
similar:
  - codesandbox/sandpack#dist/index.mjs:SandpackCodeEditor
  - codesandbox/sandpack#dist/index.mjs:SandpackCodeViewer
  - codesandbox/sandpack#dist/unstyled/index.mjs:SandpackCodeViewer
  - tailwindlabs/headlessui#playgrounds/react/app/[...slug]/page.tsx:CatchAllPage
  - vercel/next.js#dist/esm/pages/_app.js:App
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 26af10f2dd93
---

# SandpackCodeEditor

[← all components](../../README.md) · 54.0 · react · codesandbox/sandpack

**Author:** `CodeSandbox` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title SandpackCodeEditor
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SandpackCodeEditor"]{0.750, 1.000, 1.000, 0.000, 0.000, 0.167, 0.433, 1.000, 0.000, 0.500, 0.000, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 3 of 4 | 75%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 2 of 6 | 43%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 50% |
| Composition & Integration | 0.03 | 50% | 0 of 3 | 0%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 19 runtime dependencies against a threshold of 3. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Markup written around the framework | Security | 0% | The component writes content through its framework, never straight into the render tree. | Write content through the framework rather than around it. Markup assigned straight into the render tree — an innerHTML write, a web view handed an HTML string — bypasses the framework's own injection safeguards. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 144 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 5647 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Dead code | Code Quality | 60% | The component holds no code that can never run or is never used. | Remove the 2 piece(s) of dead code — statements that can never run, and private declarations nothing uses. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 0% | Fix the 74 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Bundle size | Performance | 0% | Raw bundle is 217829 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 35097 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Dependency weight | Performance | 7% | The component delivers 1.4 MB of code from outside its repository, most of it from @codemirror/view, @codemirror/state, @codemirror/language. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What the linter found

74 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `dist/unstyled/index.mjs:61` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/unstyled/index.mjs:514` | `unicorn/no-new-array` | error | Do not use `new Array(singleArgument)`. |
| `dist/unstyled/index.mjs:643` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'setPreferredTheme' |
| `dist/unstyled/index.mjs:1798` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/unstyled/index.mjs:1799` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/unstyled/index.mjs:1834` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/unstyled/index.mjs:1835` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/unstyled/index.mjs:1860` | `no-extra-boolean-cast` | error | Redundant double negation |
| `dist/unstyled/index.mjs:1892` | `react/exhaustive-deps` | error | React Hook useCallback has missing dependencies: 'customSetup.npmRegistries', 'options.bundlerTimeOut', 'options.startRoute', 'options', 'unregisterAllClients', 'sandboxId', 'options.experimental_enableServiceWorker', 'teamId', 'options.experimental_enableStableServiceWorkerId', 'options.logLevel', 'options.bundlerURL', 'handleMessage', 'setState', 'asyncSandpackId', 'options.fileResolver', 'customSetup', 'options.externalResources', and 'options.skipEval' |
| `dist/unstyled/index.mjs:1926` | `react/exhaustive-deps` | error | React Hook useCallback has a missing dependency: 'unregisterBundler' |
| `dist/unstyled/index.mjs:1953` | `react/exhaustive-deps` | error | React Hook useCallback has a missing dependency: 'setState' |
| `dist/unstyled/index.mjs:1979` | `react/exhaustive-deps` | error | React Hook useCallback has missing dependencies: 'options.initModeObserverOptions', 'options', and 'options.autorun' |
| `dist/unstyled/index.mjs:1983` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/unstyled/index.mjs:1994` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/unstyled/index.mjs:1995` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/unstyled/index.mjs:2003` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/unstyled/index.mjs:2009` | `react/exhaustive-deps` | error | React Hook useCallback has a complex expression in the dependency array. |
| `dist/unstyled/index.mjs:2009` | `react/exhaustive-deps` | error | React Hook useCallback has a complex expression in the dependency array. |
| `dist/unstyled/index.mjs:2009` | `react/exhaustive-deps` | error | React Hook useCallback has unnecessary dependency: unregisterAllClients |
| `dist/unstyled/index.mjs:2035` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/unstyled/index.mjs:2155` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/unstyled/index.mjs:2202` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'setState' |
| `dist/unstyled/index.mjs:2247` | `react/exhaustive-deps` | error | React Hook useEffect has missing dependencies: 'setState', and 'props' |
| `dist/unstyled/index.mjs:2374` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'clientOperations' |
| `dist/unstyled/index.mjs:2476` | `no-unused-expressions` | error | Expected expression to be used |

49 more, by rule: `react/exhaustive-deps` ×28, `no-unused-expressions` ×14, `no-unused-vars` ×4, `no-control-regex` ×1, `react/no-children-prop` ×1, `unicorn/no-new-array` ×1.

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 3 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SandpackStack      text from computed
├─ FileTabs        when shouldShowTabs is true
└─ div             text from computed  ·  aria-labelledby="(dynamic)"  ·  role="tabpanel"
   ├─ CodeMirror
   └─ RunButton$1  when showRunButton is true
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| CodeMirror | — | _not audited_ |
| FileTabs | — | _not audited_ |
| RunButton$1 | — | _not audited_ |
| SandpackStack | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [SandpackCodeEditor](codesandbox-sandpack-react-dist-index-sandpackcodeeditor.md) | identical |

## How it compares

```mermaid
quadrantChart
    title SandpackCodeEditor
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SandpackCodeEditor · codesandbox/sandpack-react +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    SandpackCodeViewer · codesandbox/sandpack-react +1 tied: [0.82, 0.50]
    CatchAllPage: [0.13, 0.27]
    App · next +1 tied: [0.12, 0.43]
    ThemeEditor: [0.11, 0.59]
    ThemeSwitcher: [0.10, 0.61]
    FieldRoot: [0.09, 0.79]
    RootCmp: [0.08, 0.70]
    PopoverGroup: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [SandpackCodeEditor · @codesandbox/sandpack-react](codesandbox-sandpack-react-dist-index-sandpackcodeeditor.md) |
| 0.02 | 2 | [SandpackCodeViewer · @codesandbox/sandpack-react](codesandbox-sandpack-react-dist-index-sandpackcodeviewer.md), [SandpackCodeViewer · @codesandbox/sandpack-react](codesandbox-sandpack-react-dist-unstyled-index-sandpackcodeviewer.md) |
| 0.23 | 1 | [CatchAllPage](../tailwindlabs-headlessui/playground-react-catchallpage.md) |
| 0.23 | 2 | [App · next](../vercel-next-js/next-app.md), [App · next](../vercel-next-js/next-app.md) |
| 0.23 | 1 | [ThemeEditor](../tusen-ai-naive-ui/naive-ui-themeeditor.md) |
| 0.24 | 1 | [ThemeSwitcher](../ant-design-antd-style/antd-style-themeswitcher.md) |
| 0.24 | 1 | [FieldRoot](../mui-base-ui/base-ui-react-fieldroot.md) |
| 0.24 | 1 | [RootCmp](../angular-angular/angular-router-rootcmp.md) |
| 0.24 | 1 | [PopoverGroup](../tailwindlabs-headlessui/headlessui-react-popovergroup.md) |
| 0.24 | 29 | [AccountBookFilled](../ant-design-ant-design-icons/ant-design-icons-accountbookfilled.md), [AccountBookOutlined](../ant-design-ant-design-icons/ant-design-icons-accountbookoutlined.md), [AccountBookTwoTone](../ant-design-ant-design-icons/ant-design-icons-accountbooktwotone.md), [AimOutlined](../ant-design-ant-design-icons/ant-design-icons-aimoutlined.md), [AlertFilled](../ant-design-ant-design-icons/ant-design-icons-alertfilled.md), [AlertOutlined](../ant-design-ant-design-icons/ant-design-icons-alertoutlined.md) and 23 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 29. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `dist/unstyled/index.mjs`
- Read on 2026-12-02
- Fingerprint `26af10f2dd93`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
