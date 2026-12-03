---
component: nanxiaobei/antd-img-crop#dist/antd-img-crop.esm.js:ImgCrop
name: ImgCrop
repository: nanxiaobei/antd-img-crop
origin: installed
owner: nanxiaobei@gmail.com
ownerSource: manifest
version: 4.30.0
score: 56.15
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.6667
  composition: 0.25
  dependencies: 1
  documentation: 0.4375
  i18n: 0
  performance: 0.6667
  resilience: 0.75
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 15
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-inputs
  - import-hygiene
  - input-documentation
  - locale-aware-formatting
  - required-input-defaults
  - simple-functions
  - ssr-compatibility
  - style-overrides
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - react-component/virtual-list#es/Filler.js:Filler
  - react-component/table#es/FixedHolder/index.js:FixedHolder
  - ant-design/ant-design#components/qr-code/index.tsx:QRCode
  - ant-design/x#es/think/Think.js:Think
  - theKashey/react-remove-scroll#dist/es2019/UI.js:RemoveScroll
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 48834d154724
---

# ImgCrop

[← all components](../../README.md) · 56.1 · react · nanxiaobei/antd-img-crop

**Author:** <nanxiaobei@gmail.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title ImgCrop
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ImgCrop"]{1.000, 0.500, 0.438, 0.000, 0.667, 0.667, 1.000, 0.000, 0.750, 0.250, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 50%, below threshold |
| Documentation | 0.10 | 70% | 3 of 7 | 44%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 67% |
| Code Quality | 0.08 | 70% | 4 of 6 | 67%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 75% |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 25%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 25 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: quality, fillColor, zoomSlider, rotationSlider, aspectSlider, showReset, resetText, aspect, minZoom, maxZoom, minAspect, maxAspect, cropShape, showGrid, cropperProps, modalClassName, modalTitle, modalWidth, modalOk, modalCancel, onModalOk, onModalCancel, modalProps, beforeCrop, children. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 38 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: quality, fillColor, zoomSlider, rotationSlider, aspectSlider, showReset, resetText, aspect, minZoom, maxZoom, minAspect, maxAspect, cropShape, showGrid, cropperProps, modalClassName, modalTitle, modalWidth, modalOk, modalCancel, onModalOk, onModalCancel, modalProps, beforeCrop, children. |
| Missing required inputs | Resilience & Error Handling | 25% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'cropperProps', 'modalWidth', 'modalOk', 'modalCancel', 'onModalOk', 'onModalCancel', 'modalProps', 'beforeCrop', 'children', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Usage examples | Documentation | 67% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 2 of 3 found. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 10% | Fix the 6 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Dependency weight | Performance | 57% | The component delivers 75.3 KB of code from outside its repository, most of it from react-easy-crop, tslib, normalize-wheel. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What the linter found

6 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `dist/antd-img-crop.esm.js:181` | `no-unused-vars` | error | Catch parameter 'err' is caught but never used. |
| `dist/antd-img-crop.esm.js:203` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/antd-img-crop.esm.js:212` | `require-yield` | error | This generator function does not have `yield` |
| `dist/antd-img-crop.esm.js:218` | `require-yield` | error | This generator function does not have `yield` |
| `dist/antd-img-crop.esm.js:227` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/antd-img-crop.esm.js:232` | `no-unused-expressions` | error | Expected expression to be used |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
└─ AntModal
   └─ EasyCrop$1
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| AntModal | `antd/es/modal` | _not audited_ |
| EasyCrop$1 | — | _not audited_ |
| [Fragment](../sveltejs-svelte/svelte-fragment.md) | `react/jsx-runtime` | 53.2 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title ImgCrop
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ImgCrop: [0.93, 0.50] radius: 8, color: #1a7f37
    Filler: [0.82, 0.62]
    FixedHolder: [0.60, 0.59]
    QRCode: [0.18, 0.88]
    Think: [0.18, 0.54]
    RemoveScroll: [0.17, 0.90]
    CollapsePanel: [0.12, 0.67]
    Collapse: [0.10, 0.56]
    NextScript · next +1 tied: [0.08, 0.35]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [Filler](../react-component-virtual-list/rc-component-virtual-list-filler.md) |
| 0.30 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.33 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.33 | 1 | [Think](../ant-design-x/ant-design-x-think.md) |
| 0.33 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2019-ui-removescroll.md) |
| 0.34 | 1 | [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.34 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.34 | 2 | [NextScript · next](../vercel-next-js/next-nextscript.md), [NextScript · next](../vercel-next-js/next-nextscript.md) |
| 0.34 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.34 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.35 | 1 | [Marquee](../justin-chu-react-fast-marquee/react-fast-marquee-marquee.md) |
| 0.35 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.35 | 1 | [ScrollBar](../react-component-virtual-list/rc-component-virtual-list-scrollbar.md) |
| 0.35 | 1 | [RawOptionList](../react-component-cascader/rc-component-cascader-rawoptionlist.md) |
| 0.35 | 1 | [Sources](../ant-design-x/ant-design-x-sources.md) |
| 0.35 | 1 | [ThoughtChain](../ant-design-x/ant-design-x-thoughtchain.md) |
| 0.35 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.35 | 1 | [List](../react-component-virtual-list/rc-component-virtual-list-list.md) |
| 0.35 | 1 | [Mermaid](../ant-design-x/ant-design-x-mermaid.md) |
| 0.35 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.36 | 1 | [UploadList](../ant-design-ant-design/antd-uploadlist.md) |
| 0.36 | 1 | [InternalPanel](../ant-design-ant-design/antd-internalpanel.md) |
| 0.36 | 2 | [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md), [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md) |
| 0.36 | 1 | [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) |
| 0.36 | 1 | [Tabs](../react-component-tabs/rc-component-tabs-tabs.md) |
| 0.36 | 1 | [SparkAdaptiveUIStackView](../leboncoin-spark-ios/spark-sparkadaptiveuistackview.md) |
| 0.36 | 1 | [Transform](../react-component-color-picker/rc-component-color-picker-transform.md) |
| 0.36 | 1 | [Notifications](../react-component-notification/rc-component-notification-notifications.md) |
| 0.36 | 1 | [StickyScrollBar](../react-component-table/rc-component-table-stickyscrollbar.md) |
| 0.36 | 1 | [Affix](../tusen-ai-naive-ui/naive-ui-affix.md) |
| 0.37 | 1 | [Dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) |
| 0.37 | 1 | [Flex](../ant-design-ant-design/antd-flex.md) |
| 0.37 | 1 | [ComboboxProvider](../leboncoin-spark-web/spark-ui-components-comboboxprovider.md) |
| 0.37 | 1 | [Frozen](../tailwindlabs-headlessui/headlessui-react-frozen.md) |
| 0.37 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.37 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.38 | 1 | [Grid](../tusen-ai-naive-ui/naive-ui-grid.md) |
| 0.38 | 1 | [ForwardBubbleList](../ant-design-x/ant-design-x-forwardbubblelist.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `dist/antd-img-crop.esm.js`
- Read on 2026-12-02
- Fingerprint `48834d154724`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
