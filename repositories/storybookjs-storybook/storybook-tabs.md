---
component: storybookjs/storybook#dist/components/index.js:Tabs
name: Tabs
repository: storybookjs/storybook
origin: installed
owner: null
ownerSource: null
version: 10.5.4
score: 57.87
dimensions:
  accessibility: 1
  api-design: 0.4833
  code-quality: 0.45
  composition: 0.25
  dependencies: 1
  documentation: 0
  i18n: 0.7143
  performance: 0.5
  resilience: 0.6191
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 19
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - few-runtime-dependencies
  - few-todos
  - import-hygiene
  - input-documentation
  - loading-state-handling
  - simple-functions
  - small-files
  - ssr-compatibility
  - state-coverage
  - style-overrides
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - clauderic/dnd-kit#dist/core.esm.js:DndContext
  - clauderic/dnd-kit#dist/core.esm.js:DragOverlay
  - xyflow/xyflow#dist/esm/index.js:EdgeText
  - tailwindlabs/headlessui#packages/@headlessui-react/src/internal/form-fields.tsx:FormFields
  - storybookjs/storybook#dist/_browser-chunks/WithTooltip-7X4HQR7L.js:Tooltip
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 1b04dc615c1c
---

# Tabs

[← all components](../../README.md) · 57.9 · react · storybookjs/storybook

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Tabs
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Tabs"]{1.000, 1.000, 0.483, 0.000, 0.000, 0.500, 0.450, 1.000, 0.714, 0.619, 0.250, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 48%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 2 of 6 | 45%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 3 of 3 | 71% |
| Resilience & Error Handling | 0.05 | 50% | 3 of 5 | 62% |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 25%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 17 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, selected, actions, absolute, bordered, tools, backgroundColor, id, menuName, emptyState, showToolsWhenEmpty. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 328 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 15635 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: children, selected, actions, absolute, bordered, tools, backgroundColor, id, menuName, emptyState, showToolsWhenEmpty. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Deferred work | Code Quality | 40% | The component's source records little deferred work in comments. | Resolve or file issues for the 3 TODO/FIXME/HACK comment(s). Deferred work belongs in the issue tracker, not the source. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 90 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 0% | Fix the 739 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Bundle size | Performance | 0% | Raw bundle is 2370780 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 350680 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Dependency weight | Performance | 28% | The component delivers 253.4 KB of code from outside its repository, most of it from @storybook/icons, use-sync-external-store, @storybook/global. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What the linter found

739 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `dist/components/index.js:98` | `unicorn/prefer-string-starts-ends-with` | error | Prefer String#startsWith over a regex with a caret. |
| `dist/components/index.js:674` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1137` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1155` | `no-unused-vars` | error | Identifier 'React7' is imported but never used. |
| `dist/components/index.js:1159` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1171` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1189` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1216` | `no-unused-vars` | error | Variable 'Slottable' is declared but never used. Unused variables should start with a '_'. |
| `dist/components/index.js:1224` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1280` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1283` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1286` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1300` | `no-unused-vars` | error | Identifier '$670gB$useLayoutEffect' is imported but never used. |
| `dist/components/index.js:1300` | `no-unused-vars` | error | Identifier '$670gB$useMemo' is imported but never used. |
| `dist/components/index.js:1313` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1324` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1339` | `no-unused-vars` | error | Parameter 'onStoreChange' is declared but never used. Unused parameters should start with a '_'. |
| `dist/components/index.js:1349` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1356` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1363` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1370` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1385` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1401` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1430` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1457` | `no-unused-expressions` | error | Expected expression to be used |

714 more, by rule: `no-unused-expressions` ×609, `no-unused-vars` ×75, `react/no-this-in-sfc` ×22, `constructor-super` ×5, `no-constant-binary-expression` ×1, `react/exhaustive-deps` ×1, `unicorn/no-useless-spread` ×1.

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 5 deep: 1 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Wrapper5
├─ FlexBar          text from prop
│  └─ TabBar        text from i18n  ·  role="tablist"
│     ├─ TabButton  text from computed  ·  for each item  ·  role="tab"  ·  aria-selected="(dynamic)"
│     │  └─ title   when title is a function
│     └─ AddonTab
└─ Content3         text from computed
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **TabButton** — Responds to pointer input but not to the keyboard.
- (~) **title** — Rhodist could not tell what kind of element \<title> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Content3 | — | _not audited_ |
| FlexBar | — | _not audited_ |
| TabBar | — | _not audited_ |
| TabButton | — | _not audited_ |
| Wrapper5 | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Tabs
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Tabs: [0.93, 0.50] radius: 8, color: #1a7f37
    DndContext: [0.82, 0.44]
    DragOverlay: [0.68, 0.41]
    EdgeText: [0.66, 0.48]
    FormFields: [0.44, 0.44]
    Tooltip · storybook: [0.26, 0.40]
    Toast: [0.18, 0.61]
    NzSpin: [0.10, 0.90]
    Page: [0.08, 0.38]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.39 | 1 | [DndContext](../clauderic-dnd-kit/dnd-kit-core-dndcontext.md) |
| 0.40 | 1 | [DragOverlay](../clauderic-dnd-kit/dnd-kit-core-dragoverlay.md) |
| 0.40 | 1 | [EdgeText](../xyflow-xyflow/xyflow-react-edgetext.md) |
| 0.42 | 1 | [FormFields](../tailwindlabs-headlessui/headlessui-react-formfields.md) |
| 0.43 | 1 | [Tooltip · storybook](storybook-tooltip.md) |
| 0.44 | 1 | [Toast](../leboncoin-spark-web/spark-ui-components-toast.md) |
| 0.44 | 1 | [NzSpin](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzspin.md) |
| 0.45 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-primitive-merge-page-page.md) |
| 0.45 | 1 | [Composite](../floating-ui-floating-ui/floating-ui-react-composite.md) |
| 0.45 | 1 | [NzBreadCrumb](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbreadcrumb.md) |
| 0.45 | 1 | [TableHeaderRowRenderer](../leboncoin-spark-web/spark-ui-components-tableheaderrowrenderer.md) |
| 0.45 | 1 | [Toaster](../timolins-react-hot-toast/react-hot-toast-toaster.md) |
| 0.45 | 1 | [ResponseBodyLine](../react-component-table/rc-component-table-responsebodyline.md) |
| 0.45 | 1 | [Welcome](../ant-design-x/ant-design-x-welcome.md) |
| 0.45 | 2 | [RedirectErrorBoundary · next](../vercel-next-js/next-redirecterrorboundary.md), [RedirectErrorBoundary · next](../vercel-next-js/next-redirecterrorboundary.md) |
| 0.45 | 1 | [RootLayout](../tailwindlabs-headlessui/playground-react-rootlayout.md) |
| 0.45 | 2 | [Dialog.CloseButton](../leboncoin-spark-web/spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](../leboncoin-spark-web/spark-ui-components-drawer-closebutton.md) |
| 0.45 | 1 | [A11yReport](../leboncoin-spark-web/spark-a11yreport.md) |
| 0.45 | 2 | [SandpackCodeEditor · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackcodeeditor.md), [SandpackCodeEditor · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackcodeeditor.md) |
| 0.45 | 1 | [NzGraphNode](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzgraphnode.md) |
| 0.46 | 1 | [Background](../xyflow-xyflow/xyflow-react-background.md) |
| 0.46 | 1 | [MainTreeProvider](../tailwindlabs-headlessui/headlessui-react-maintreeprovider.md) |
| 0.46 | 2 | [SandpackCodeViewer · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackcodeviewer.md), [SandpackCodeViewer · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackcodeviewer.md) |
| 0.46 | 3 | [IdProvider](../tailwindlabs-headlessui/headlessui-react-idprovider.md), [PopoverProvider](../leboncoin-spark-web/spark-ui-components-popoverprovider.md), [PrimitiveNode](../rhodist-pilot-primitives/repo-ssr-testing-primitivenode.md) |
| 0.46 | 1 | [Tooltip · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-tooltip.md) |
| 0.46 | 2 | [Head · next](../vercel-next-js/next-head.md), [Head · next](../vercel-next-js/next-head.md) |
| 0.46 | 2 | [DialogProvider](../leboncoin-spark-web/spark-ui-components-dialogprovider.md), [DrawerProvider](../leboncoin-spark-web/spark-ui-components-drawerprovider.md) |
| 0.46 | 1 | [TableRootWrapper](../leboncoin-spark-web/spark-ui-components-tablerootwrapper.md) |
| 0.46 | 1 | [SubItem](../huntabyte-bits-ui/docs-subitem.md) |
| 0.46 | 2 | [App · next](../vercel-next-js/next-app.md), [App · next](../vercel-next-js/next-app.md) |
| 0.46 | 1 | [AccordionSingleForceMountTest](../sveltejs-kit/tests-accordionsingleforcemounttest.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `dist/components/index.js`
- Read on 2026-12-02
- Fingerprint `1b04dc615c1c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
