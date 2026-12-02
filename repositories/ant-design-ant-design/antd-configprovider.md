---
component: ant-design/ant-design#components/config-provider/index.tsx:ConfigProvider
name: ConfigProvider
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 72.58
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 0.6101
  composition: 0.375
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.5
  resilience: 0.75
  security: 1
  testing: 0.88
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - lint-compliance
  - simple-functions
  - small-files
  - style-overrides
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-web#packages/components/src/textarea/TextareaGroup.tsx:TextareaGroup
  - ant-design/compatible#es/form/Form.js:Form
  - ant-design/ant-design#components/form/context.tsx:Form.Provider
  - ant-design/ant-design#components/color-picker/components/PanelPicker/GradientColorBar.tsx:GradientColorBar
  - svecosystem/mode-watcher#dist/components/mode-watcher-lite.svelte:ModeWatcherLite
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: fd18df8456c3
---

# ConfigProvider

[← all components](../../README.md) · 72.6 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ConfigProvider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["ConfigProvider"]{1.000, 0.600, 0.143, 0.880, 0.500, 0.610, 1.000, 0.750, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 88% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 8 | 61%, below threshold |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 75% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, iconPrefixCls, theme, holderRender. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 43 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| File size | Code Quality | 31% | The component is small enough to read in one sitting. | The component is 716 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Lint violations | Code Quality | 55% | The component's code meets the organization's lint rules. | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/config-provider/index.tsx:483` | `react/exhaustive-deps` | error | React Hook useCallback has missing dependencies: 'props', and 'parentContext' |
| `components/config-provider/index.tsx:502` | `react/globals` | error | Cannot reassign variables declared outside of the component/hook |
| `components/config-provider/index.tsx:634` | `react/exhaustive-deps` | error | React Hook useMemo was passed a dependency list that is not an array literal. This means we can't statically verify whether you've passed the correct dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ProviderChildren
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| ProviderChildren | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [AntdProvider](../ant-design-antd-style/antd-style-antdprovider.md) | 63.4 |
| [ConfirmDialogWrapper](antd-confirmdialogwrapper.md) | 77.9 |

## How it compares

```mermaid
quadrantChart
    title ConfigProvider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ConfigProvider: [0.93, 0.50] radius: 8, color: #1a7f37
    TextareaGroup: [0.82, 0.58]
    Form: [0.60, 0.30]
    Form.Provider: [0.48, 0.52]
    GradientColorBar: [0.26, 0.37]
    ModeWatcherLite: [0.25, 0.41]
    PageLoader +1 tied: [0.11, 0.10]
    TextareaGroup.LeadingIcon +2 tied: [0.09, 0.53]
    CarouselImplementation +3 tied: [0.08, 0.29]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.16 | 1 | [TextareaGroup](../leboncoin-spark-web/spark-ui-components-textareagroup.md) |
| 0.17 | 1 | [Form](../ant-design-compatible/ant-design-compatible-form.md) |
| 0.18 | 1 | [Form.Provider](antd-form-provider.md) |
| 0.20 | 1 | [GradientColorBar](antd-gradientcolorbar.md) |
| 0.20 | 1 | [ModeWatcherLite](../svecosystem-mode-watcher/mode-watcher-modewatcherlite.md) |
| 0.21 | 2 | [PageLoader](../tailwindlabs-headlessui/playground-react-pageloader.md), [TableHeaderSelectionCheckbox](../leboncoin-spark-web/spark-ui-components-tableheaderselectioncheckbox.md) |
| 0.21 | 3 | [TextareaGroup.LeadingIcon](../leboncoin-spark-web/spark-ui-components-textareagroup-leadingicon.md), [TextareaGroup.TrailingIcon](../leboncoin-spark-web/spark-ui-components-textareagroup-trailingicon.md), [Upload](../react-component-upload/rc-component-upload-upload.md) |
| 0.21 | 4 | [CarouselImplementation](../leboncoin-spark-web/spark-carouselimplementation.md), [GracefulDegradeBoundary · next](../vercel-next-js/next-gracefuldegradeboundary.md), [GracefulDegradeBoundary · next](../vercel-next-js/next-gracefuldegradeboundary.md), [ScrollingListImplementation](../leboncoin-spark-web/spark-scrollinglistimplementation.md) |
| 0.21 | 1 | [Table](antd-table.md) |
| 0.21 | 2 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-label-page-page.md), [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-separator-page-page.md) |
| 0.21 | 1 | [Table.Cell](../leboncoin-spark-web/spark-ui-components-table-cell.md) |
| 0.21 | 1 | [DumiDemo](../umijs-dumi/dumi-dumidemo.md) |
| 0.21 | 1 | [AlertDialog](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialog.md) |
| 0.21 | 2 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-progress-page-page.md), [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-switch-page-page.md) |
| 0.21 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-avatar-page-page.md) |
| 0.22 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-checkbox-page-page.md) |
| 0.22 | 2 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-collapsible-page-page.md), [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-toggle-group-page-page.md) |
| 0.22 | 1 | [NoCompactStyle](antd-nocompactstyle.md) |
| 0.22 | 1 | [Ellipsis](../tusen-ai-naive-ui/naive-ui-ellipsis.md) |
| 0.22 | 1 | [MenuItem](../react-component-menu/rc-component-menu-menuitem.md) |
| 0.22 | 3 | [ContextMenuSub](../radix-ui-primitives/radix-ui-react-context-menu-contextmenusub.md), [DropdownMenuSub](../radix-ui-primitives/radix-ui-react-dropdown-menu-dropdownmenusub.md), [MenubarSub](../radix-ui-primitives/radix-ui-react-menubar-menubarsub.md) |
| 0.22 | 1 | [MultipleContent](../react-component-select/rc-component-select-multiplecontent.md) |
| 0.22 | 1 | [LinkBox](../leboncoin-spark-web/spark-ui-components-linkbox.md) |
| 0.22 | 6 | [AccountBookFilled](../ant-design-ant-design-icons/ant-design-icons-accountbookfilled.md), [AccountBookOutlined](../ant-design-ant-design-icons/ant-design-icons-accountbookoutlined.md), [AccountBookTwoTone](../ant-design-ant-design-icons/ant-design-icons-accountbooktwotone.md), [AimOutlined](../ant-design-ant-design-icons/ant-design-icons-aimoutlined.md), [AlertFilled](../ant-design-ant-design-icons/ant-design-icons-alertfilled.md), [AlertOutlined](../ant-design-ant-design-icons/ant-design-icons-alertoutlined.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/config-provider/index.tsx`
- Read on 2026-12-02
- Fingerprint `fd18df8456c3`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
