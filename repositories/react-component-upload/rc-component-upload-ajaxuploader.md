---
component: react-component/upload#es/AjaxUploader.js:AjaxUploader
name: AjaxUploader
repository: react-component/upload
origin: installed
owner: null
ownerSource: null
version: 1.1.1
score: 61.32
dimensions:
  accessibility: 1
  api-design: 0.25
  code-quality: 0.9792
  composition: 0
  dependencies: 1
  documentation: 0.2143
  i18n: 1
  performance: 0.6667
  resilience: 0.3333
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 15
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - form-integration
  - input-documentation
  - loading-state-handling
  - required-input-defaults
  - ssr-compatibility
  - style-overrides
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - react-component/tree#es/Tree.js:Tree
  - ant-design/antd-style#es/factories/createThemeProvider/AntdProvider.js:AntdProvider
  - leboncoin/spark-web#packages/components/src/rating-display/RatingDisplayContext.tsx:RatingDisplayProvider
  - NG-ZORRO/ng-zorro-antd#components/upload/upload-btn.component.ts:NzUploadBtn
  - vercel/next.js#dist/esm/pages/_app.js:App
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: d6a73da39e32
---

# AjaxUploader

[← all components](../../README.md) · 61.3 · react · react-component/upload

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title AjaxUploader
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["AjaxUploader"]{1.000, 1.000, 0.250, 0.214, 0.000, 0.667, 0.979, 1.000, 1.000, 0.333, 0.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 3 | 25%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 67% |
| Code Quality | 0.08 | 70% | 6 of 6 | 98% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 33%, below threshold |
| Composition & Integration | 0.05 | 50% | 0 of 4 | 0%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: origin, parsedFile. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'origin', 'parsedFile', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: origin, parsedFile. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/AjaxUploader.js:1` | `no-func-assign` | error | '_extends' is a function. |
| `es/AjaxUploader.js:179` | `no-unused-vars` | error | Catch parameter 'e' is caught but never used. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
Tag          text from prop  ·  role="(dynamic)"
├─ input
└─ children  text from prop  ·  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title AjaxUploader
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    AjaxUploader: [0.93, 0.50] radius: 8, color: #1a7f37
    Tree: [0.82, 0.39]
    AntdProvider +1 tied: [0.53, 0.68]
    NzUploadBtn: [0.43, 0.52]
    App · next +1 tied: [0.37, 0.27]
    CatchAllPage: [0.33, 0.10]
    Item: [0.31, 0.64]
    Group: [0.29, 0.65]
    Menu.Group +3 tied: [0.08, 0.89]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [Tree](../react-component-tree/rc-component-tree-tree.md) |
| 0.25 | 2 | [AntdProvider](../ant-design-antd-style/antd-style-antdprovider.md), [RatingDisplayProvider](../leboncoin-spark-web/spark-ui-components-ratingdisplayprovider.md) |
| 0.26 | 1 | [NzUploadBtn](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzuploadbtn.md) |
| 0.26 | 2 | [App · next](../vercel-next-js/next-app.md), [App · next](../vercel-next-js/next-app.md) |
| 0.26 | 1 | [CatchAllPage](../tailwindlabs-headlessui/playground-react-catchallpage.md) |
| 0.26 | 1 | [Item](../framer-motion/framer-motion-item.md) |
| 0.26 | 1 | [Group](../framer-motion/framer-motion-group.md) |
| 0.27 | 4 | [Menu.Group](../leboncoin-spark-web/spark-ui-components-menu-group.md), [Menu.Portal](../leboncoin-spark-web/spark-ui-components-menu-portal.md), [Menu.Positioner](../leboncoin-spark-web/spark-ui-components-menu-positioner.md), [Menu.RadioGroup](../leboncoin-spark-web/spark-ui-components-menu-radiogroup.md) |
| 0.28 | 3 | [IdProvider](../tailwindlabs-headlessui/headlessui-react-idprovider.md), [PopoverProvider](../leboncoin-spark-web/spark-ui-components-popoverprovider.md), [PrimitiveNode](../rhodist-pilot-primitives/repo-ssr-testing-primitivenode.md) |
| 0.28 | 1 | [MainTreeProvider](../tailwindlabs-headlessui/headlessui-react-maintreeprovider.md) |
| 0.28 | 1 | [Marquee](../tusen-ai-naive-ui/naive-ui-marquee.md) |
| 0.28 | 1 | [FloatingProvider](../tailwindlabs-headlessui/headlessui-react-floatingprovider.md) |
| 0.28 | 8 | [Combobox.LeadingIcon](../leboncoin-spark-web/spark-ui-components-combobox-leadingicon.md), [ComboboxGroupProvider](../leboncoin-spark-web/spark-ui-components-comboboxgroupprovider.md), [Dropdown.LeadingIcon](../leboncoin-spark-web/spark-ui-components-dropdown-leadingicon.md), [DropdownGroupProvider](../leboncoin-spark-web/spark-ui-components-dropdowngroupprovider.md), [Select.LeadingIcon](../leboncoin-spark-web/spark-ui-components-select-leadingicon.md), [SelectGroupProvider](../leboncoin-spark-web/spark-ui-components-selectgroupprovider.md) and 2 more |
| 0.28 | 1 | [ThemeSwitcher](../ant-design-antd-style/antd-style-themeswitcher.md) |
| 0.28 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-checkbox-page-page.md) |
| 0.28 | 2 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-collapsible-page-page.md), [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-toggle-group-page-page.md) |
| 0.28 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-avatar-page-page.md) |
| 0.28 | 2 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-progress-page-page.md), [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-switch-page-page.md) |
| 0.28 | 2 | [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackconsole.md), [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackconsole.md) |
| 0.28 | 1 | [Typography.Paragraph](../ant-design-ant-design/antd-typography-paragraph.md) |
| 0.29 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md) |
| 0.29 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-toolbar-page-page.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/AjaxUploader.js`
- Read on 2026-12-02
- Fingerprint `d6a73da39e32`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
