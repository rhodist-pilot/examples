---
component: vercel/next.js#dist/esm/pages/_document.js:NextScript
name: NextScript
repository: vercel/next.js
origin: installed
owner: null
ownerSource: null
version: 16.2.11
score: 51.51
dimensions:
  accessibility: null
  api-design: 0.2
  code-quality: 0.5892
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.6349
  resilience: 0.2632
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 17
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - input-documentation
  - required-input-defaults
  - simple-functions
  - small-files
  - state-coverage
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - vercel/next.js#dist/esm/pages/_document.js:Document
  - vercel/next.js#dist/esm/pages/_document.js:Document
  - vercel/next.js#dist/esm/pages/_document.js:Head
  - vercel/next.js#dist/esm/pages/_document.js:Head
  - theKashey/react-remove-scroll#dist/es2019/UI.js:RemoveScroll
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e5b37a650b1c
---

# NextScript

[← all components](../../README.md) · 51.5 · react · vercel/next.js

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title NextScript
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["NextScript"]{1.000, 0.200, 0.000, 0.000, 0.635, 0.589, 1.000, 0.263, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 4 | 20%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 3 · 2 could not be checked | 63% |
| Code Quality | 0.08 | 70% | 3 of 6 · 2 could not be checked | 59%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 26%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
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
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 38 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: assetPrefix, buildManifest, assetQueryString, disableOptimizedLoading, crossOrigin, dynamicImports, assetPrefix, isDevelopment, assetQueryString, disableOptimizedLoading, crossOrigin, assetPrefix, buildManifest, isDevelopment, assetQueryString, mutableAssetQueryString, disableOptimizedLoading, crossOrigin, assetPrefix, scriptLoader, crossOrigin, nextScriptWorkers, strategy, src, children, dangerouslySetInnerHTML, scriptLoader, disableOptimizedLoading, crossOrigin, strategy, crossOrigin, nonce, strategy, children, dangerouslySetInnerHTML, src, key, value. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 43 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: assetPrefix, buildManifest, assetQueryString, disableOptimizedLoading, crossOrigin, dynamicImports, assetPrefix, isDevelopment, assetQueryString, disableOptimizedLoading, crossOrigin, assetPrefix, buildManifest, isDevelopment, assetQueryString, mutableAssetQueryString, disableOptimizedLoading, crossOrigin, assetPrefix, scriptLoader, crossOrigin, nextScriptWorkers, strategy, src, children, dangerouslySetInnerHTML, scriptLoader, disableOptimizedLoading, crossOrigin, strategy, crossOrigin, nonce, strategy, children, dangerouslySetInnerHTML, src, key, value. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing required inputs | Resilience & Error Handling | 26% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'assetPrefix', 'buildManifest', 'assetQueryString', 'disableOptimizedLoading', 'dynamicImports', 'assetPrefix', 'isDevelopment', 'assetQueryString', 'disableOptimizedLoading', 'assetPrefix', 'buildManifest', 'isDevelopment', 'assetQueryString', 'mutableAssetQueryString', 'disableOptimizedLoading', 'assetPrefix', 'scriptLoader', 'nextScriptWorkers', 'strategy', 'dangerouslySetInnerHTML', 'scriptLoader', 'disableOptimizedLoading', 'strategy', 'nonce', 'strategy', 'dangerouslySetInnerHTML', 'key', 'value', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| File size | Code Quality | 54% | The component is small enough to read in one sitting. | The component is 579 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the code its authors wrote.** The only code available is what a build produced, not the code its authors wrote, which is usual for an installed package. The checks on how code is written are left out, because nobody chose the code a build generates and nobody can fix it there. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
└─ script  when disableRuntimeJS is false
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **script** — Rhodist could not tell what kind of element \<script> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NextScript
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NextScript: [0.93, 0.50] radius: 8, color: #1a7f37
    Document · next +1 tied: [0.82, 0.50]
    Head · next +1 tied: [0.80, 0.50]
    RemoveScroll: [0.51, 0.90]
    FixedHolder: [0.26, 0.65]
    RawOptionList: [0.17, 0.74]
    QRCodeCanvas: [0.12, 0.77]
    MeterRoot +1 tied: [0.11, 0.87]
    ErrorBoundaryHandler · next +1 tied: [0.08, 0.56]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 2 | [Document · next](next-document.md), [Document · next](next-document.md) |
| 0.20 | 2 | [Head · next](next-head.md), [Head · next](next-head.md) |
| 0.23 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2019-ui-removescroll.md) |
| 0.26 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.26 | 1 | [RawOptionList](../react-component-cascader/rc-component-cascader-rawoptionlist.md) |
| 0.27 | 1 | [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) |
| 0.27 | 2 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md), [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) |
| 0.28 | 2 | [ErrorBoundaryHandler · next](next-errorboundaryhandler.md), [ErrorBoundaryHandler · next](next-errorboundaryhandler.md) |
| 0.28 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.28 | 1 | [InternalPanel](../ant-design-ant-design/antd-internalpanel.md) |
| 0.28 | 1 | [Flex](../ant-design-ant-design/antd-flex.md) |
| 0.28 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.28 | 1 | [Filler](../react-component-virtual-list/rc-component-virtual-list-filler.md) |
| 0.29 | 1 | [Switch](../leboncoin-spark-web/spark-ui-components-switch.md) |
| 0.29 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.30 | 1 | [Icon](../leboncoin-spark-web/spark-ui-components-icon.md) |
| 0.30 | 1 | [ManagerProvider](../storybookjs-storybook/storybook-managerprovider.md) |
| 0.30 | 1 | [Dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) |
| 0.30 | 1 | [Cell](../react-component-table/rc-component-table-cell.md) |
| 0.30 | 1 | [CircularMeter.Content](../leboncoin-spark-web/spark-ui-components-circularmeter-content.md) |
| 0.30 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.30 | 1 | [TabsIndicator](../mui-base-ui/base-ui-react-tabsindicator.md) |
| 0.31 | 2 | [ComboboxItemProvider](../leboncoin-spark-web/spark-ui-components-comboboxitemprovider.md), [DropdownItemProvider](../leboncoin-spark-web/spark-ui-components-dropdownitemprovider.md) |
| 0.31 | 1 | [Transform](../react-component-color-picker/rc-component-color-picker-transform.md) |
| 0.31 | 1 | [QRCodeSVG](../react-component-qrcode/rc-component-qrcode-qrcodesvg.md) |
| 0.31 | 1 | [FloatingPortalLite](../mui-base-ui/base-ui-react-floatingportallite.md) |
| 0.31 | 1 | [InputIcon](../leboncoin-spark-web/spark-ui-components-inputicon.md) |
| 0.31 | 1 | [ColorInput](../tusen-ai-naive-ui/naive-ui-colorinput.md) |
| 0.31 | 1 | [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.31 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.31 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.31 | 1 | [Frozen](../tailwindlabs-headlessui/headlessui-react-frozen.md) |
| 0.32 | 2 | [CloseProvider](../tailwindlabs-headlessui/headlessui-react-closeprovider.md), [DisabledProvider](../tailwindlabs-headlessui/headlessui-react-disabledprovider.md) |
| 0.32 | 1 | [TransferListItem](../tusen-ai-naive-ui/naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Other versions in this audit

This page describes version 16.2.11 (installed). The organization also uses these versions of the same component. Each is scored separately and not compared with this one, because they are the same component at different points in time.

| Version | Where | Score |
| :--- | :--- | ---: |
| 16.2.2 | installed from vercel/next.js | 51.5 |

## Where these numbers came from

- Source: `dist/esm/pages/_document.js`
- Read on 2026-12-02
- Fingerprint `e5b37a650b1c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
