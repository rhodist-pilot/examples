---
component: ant-design/ant-design#components/upload/UploadList/index.tsx:UploadList
name: UploadList
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 52.89
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.7304
  composition: 0.375
  dependencies: 1
  documentation: 0.1429
  i18n: 0
  performance: 0.5
  resilience: 0.4625
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 19
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - input-documentation
  - lint-compliance
  - loading-state-handling
  - required-input-defaults
  - simple-functions
  - ssr-compatibility
  - test-existence
  - translatable-text
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/qr-code/index.tsx:QRCode
  - react-component/listy#es/RawList/index.js:RawListWithRef
  - react-component/table#es/FixedHolder/index.js:FixedHolder
  - ant-design/x#es/thought-chain/index.js:ThoughtChain
  - ant-design/x#es/mermaid/Mermaid.js:Mermaid
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: aed98c08b2a0
---

# UploadList

[← all components](../../README.md) · 52.9 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title UploadList
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["UploadList"]{1.000, 0.500, 0.143, 0.000, 0.500, 0.730, 1.000, 0.000, 0.463, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 50%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 8 | 73% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 46%, below threshold |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 24 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: listType, previewFile, onPreview, onDownload, onRemove, locale, iconRender, isImageUrl, prefixCls, items, showPreviewIcon, showRemoveIcon, showDownloadIcon, removeIcon, previewIcon, downloadIcon, extra, progress, appendAction, appendActionVisible, itemRender, disabled, classNames, styles. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: listType, previewFile, onPreview, onDownload, onRemove, locale, iconRender, isImageUrl, prefixCls, items, showPreviewIcon, showRemoveIcon, showDownloadIcon, removeIcon, previewIcon, downloadIcon, extra, progress, appendAction, appendActionVisible, itemRender, disabled, classNames, styles. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Complexity | Code Quality | 30% | No function in the component is too complex to follow. | The most complex function scores 24 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Missing required inputs | Resilience & Error Handling | 31% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'onDownload', 'locale', 'prefixCls', 'removeIcon', 'previewIcon', 'downloadIcon', 'extra', 'appendAction', 'itemRender', 'disabled', 'classNames', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Lint violations | Code Quality | 55% | The component's code meets the organization's lint rules. | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/upload/UploadList/index.tsx:78` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'forceUpdate' |
| `components/upload/UploadList/index.tsx:84` | `react/set-state-in-effect` | error | Calling setState synchronously within an effect can trigger cascading renders |
| `components/upload/UploadList/index.tsx:182` | `unicorn/no-useless-spread` | error | Using a spread operator here creates a new array unnecessarily. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div               text from computed
├─ CSSMotionList  text from computed
└─ CSSMotion      text from computed  ·  when appendAction is true
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| CSSMotion | `@rc-component/motion` | _not audited_ |
| CSSMotionList | `@rc-component/motion` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title UploadList
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    UploadList: [0.93, 0.50] radius: 8, color: #1a7f37
    QRCode: [0.82, 0.90]
    RawListWithRef: [0.46, 0.73]
    FixedHolder: [0.40, 0.65]
    ThoughtChain: [0.31, 0.66]
    Mermaid: [0.28, 0.63]
    PtgCircle: [0.16, 0.73]
    ImgCrop: [0.16, 0.58]
    Attachments: [0.08, 0.73]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.33 | 1 | [QRCode](antd-qrcode.md) |
| 0.34 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.35 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.35 | 1 | [ThoughtChain](../ant-design-x/ant-design-x-thoughtchain.md) |
| 0.35 | 1 | [Mermaid](../ant-design-x/ant-design-x-mermaid.md) |
| 0.36 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.36 | 1 | [ImgCrop](../nanxiaobei-antd-img-crop/antd-img-crop-imgcrop.md) |
| 0.36 | 1 | [Attachments](../ant-design-x/ant-design-x-attachments.md) |
| 0.36 | 1 | [ThoughtChain.Item](../ant-design-x/ant-design-x-thoughtchain-item.md) |
| 0.36 | 1 | [Marquee](../justin-chu-react-fast-marquee/react-fast-marquee-marquee.md) |
| 0.36 | 1 | [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.36 | 1 | [Folder](../ant-design-x/ant-design-x-folder.md) |
| 0.37 | 1 | [ScrollBar](../react-component-virtual-list/rc-component-virtual-list-scrollbar.md) |
| 0.37 | 1 | [Think](../ant-design-x/ant-design-x-think.md) |
| 0.38 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.38 | 1 | [Sources](../ant-design-x/ant-design-x-sources.md) |
| 0.38 | 1 | [ForwardBubbleList](../ant-design-x/ant-design-x-forwardbubblelist.md) |
| 0.38 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.38 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.38 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.38 | 1 | [Bubble](../ant-design-x/ant-design-x-bubble.md) |
| 0.38 | 1 | [List](../react-component-virtual-list/rc-component-virtual-list-list.md) |
| 0.38 | 1 | [Content · @rc-component/dialog](../react-component-dialog/rc-component-dialog-content.md) |
| 0.38 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.38 | 1 | [MenuPositioner](../mui-base-ui/base-ui-react-menupositioner.md) |
| 0.38 | 1 | [NodeResizeControl](../xyflow-xyflow/xyflow-react-noderesizecontrol.md) |
| 0.39 | 1 | [PopoverPositioner](../mui-base-ui/base-ui-react-popoverpositioner.md) |
| 0.39 | 1 | [PreviewCardPositioner](../mui-base-ui/base-ui-react-previewcardpositioner.md) |
| 0.39 | 1 | [NavigationMenuPositioner](../mui-base-ui/base-ui-react-navigationmenupositioner.md) |
| 0.39 | 1 | [Welcome](../ant-design-x/ant-design-x-welcome.md) |
| 0.39 | 1 | [TooltipPositioner](../mui-base-ui/base-ui-react-tooltippositioner.md) |
| 0.39 | 1 | [SelectPositioner](../mui-base-ui/base-ui-react-selectpositioner.md) |
| 0.39 | 1 | [ComboboxPositioner](../mui-base-ui/base-ui-react-comboboxpositioner.md) |
| 0.39 | 1 | [Filler](../react-component-virtual-list/rc-component-virtual-list-filler.md) |
| 0.39 | 1 | [Upload](antd-upload.md) |
| 0.39 | 1 | [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) |
| 0.39 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.39 | 1 | [Tabs](../react-component-tabs/rc-component-tabs-tabs.md) |
| 0.39 | 1 | [Content · @rc-component/notification](../react-component-notification/rc-component-notification-content.md) |
| 0.40 | 1 | [Composite](../floating-ui-floating-ui/floating-ui-react-composite.md) |

## Where these numbers came from

- Source: `components/upload/UploadList/index.tsx`
- Read on 2026-12-02
- Fingerprint `aed98c08b2a0`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
