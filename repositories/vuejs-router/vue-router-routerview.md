---
component: vuejs/router#dist/vue-router.mjs:RouterView
name: RouterView
repository: vuejs/router
origin: installed
owner: posva13@gmail.com
ownerSource: manifest
version: 4.6.5
score: 63.96
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 0.5833
  composition: 0.25
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 1
  resilience: 0.75
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - input-documentation
  - loading-state-handling
  - simple-functions
  - small-files
  - ssr-compatibility
  - state-coverage
  - style-overrides
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/theme-editor/src/ThemeEditor.tsx:ThemeEditor
  - tailwindlabs/headlessui#playgrounds/react/app/[...slug]/page.tsx:CatchAllPage
  - vercel/next.js#dist/esm/pages/_app.js:App
  - vercel/next.js#dist/esm/pages/_app.js:App
  - tusen-ai/naive-ui#src/dropdown/src/Dropdown.tsx:Dropdown
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 9dad24b1e651
---

# RouterView

[← all components](../../README.md) · 64.0 · vue · vuejs/router

**Author:** <posva13@gmail.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title RouterView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["RouterView"]{1.000, 1.000, 0.000, 0.000, 1.000, 0.583, 1.000, 0.750, 0.250, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 4 of 6 | 58%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 2 of 3 | 75% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 25%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: name, route. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 126 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1356 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 90385 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 18% | Gzipped bundle is 13513 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `dist/vue-router.mjs:1066` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/vue-router.mjs:1086` | `no-unused-vars` | error | Parameter 'oldName' is declared but never used. Unused parameters should start with a '_'. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
slots.default  conditionally rendered
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **slots.default** — Rhodist could not tell what kind of element \<slots.default> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title RouterView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RouterView: [0.93, 0.50] radius: 8, color: #1a7f37
    ThemeEditor: [0.82, 0.40]
    CatchAllPage: [0.31, 0.10]
    App · next +1 tied: [0.28, 0.25]
    Dropdown: [0.25, 0.50]
    NzListItemExtra: [0.24, 0.62]
    RootCmp: [0.13, 0.51]
    MenuItemGroup +1 tied: [0.08, 0.46]
    MultipleContent: [0.08, 0.35]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.08 | 1 | [ThemeEditor](../tusen-ai-naive-ui/naive-ui-themeeditor.md) |
| 0.14 | 1 | [CatchAllPage](../tailwindlabs-headlessui/playground-react-catchallpage.md) |
| 0.15 | 2 | [App · next](../vercel-next-js/next-app.md), [App · next](../vercel-next-js/next-app.md) |
| 0.15 | 1 | [Dropdown](../tusen-ai-naive-ui/naive-ui-dropdown.md) |
| 0.15 | 1 | [NzListItemExtra](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemextra.md) |
| 0.17 | 1 | [RootCmp](../angular-angular/angular-router-rootcmp.md) |
| 0.17 | 2 | [MenuItemGroup](../react-component-menu/rc-component-menu-menuitemgroup.md), [SubMenu](../react-component-menu/rc-component-menu-submenu.md) |
| 0.17 | 1 | [MultipleContent](../react-component-select/rc-component-select-multiplecontent.md) |
| 0.17 | 1 | [NPerformantEllipsis](../tusen-ai-naive-ui/naive-ui-nperformantellipsis.md) |
| 0.17 | 1 | [Ellipsis](../tusen-ai-naive-ui/naive-ui-ellipsis.md) |
| 0.17 | 2 | [ComboboxItem](../mui-base-ui/base-ui-react-comboboxitem.md), [SelectContent](../react-component-select/rc-component-select-selectcontent.md) |
| 0.17 | 1 | [MenuItem](../react-component-menu/rc-component-menu-menuitem.md) |
| 0.17 | 25 | [AccountBookFilled](../ant-design-ant-design-icons/ant-design-icons-accountbookfilled.md), [AccountBookOutlined](../ant-design-ant-design-icons/ant-design-icons-accountbookoutlined.md), [AccountBookTwoTone](../ant-design-ant-design-icons/ant-design-icons-accountbooktwotone.md), [AimOutlined](../ant-design-ant-design-icons/ant-design-icons-aimoutlined.md), [AlertFilled](../ant-design-ant-design-icons/ant-design-icons-alertfilled.md), [AlertOutlined](../ant-design-ant-design-icons/ant-design-icons-alertoutlined.md) and 19 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 25. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Other versions in this audit

This page describes version 4.6.5 (installed). The organization also uses these versions of the same component. Each is scored separately and not compared with this one, because they are the same component at different points in time.

| Version | Where | Score |
| :--- | :--- | ---: |
| 4.3.2 | installed from vuejs/router | 63.1 |

## Where these numbers came from

- Source: `dist/vue-router.mjs`
- Read on 2026-12-02
- Fingerprint `9dad24b1e651`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
