---
component: ant-design/x#es/folder/index.js:Folder
name: Folder
repository: ant-design/x
origin: installed
owner: null
ownerSource: null
version: 2.10.0
score: 57.83
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.75
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.5
  resilience: 0.6857
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - input-documentation
  - loading-state-handling
  - required-input-defaults
  - simple-functions
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/upload/UploadList/index.tsx:UploadList
  - react-component/progress#es/Circle/PtgCircle.js:PtgCircle
  - react-component/table#es/FixedHolder/index.js:FixedHolder
  - ant-design/ant-design#components/qr-code/index.tsx:QRCode
  - react-component/listy#es/RawList/index.js:RawListWithRef
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 098f967ecb61
---

# Folder

[← all components](../../README.md) · 57.8 · react · ant-design/x

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Folder
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Folder"]{1.000, 0.500, 0.143, 0.000, 0.500, 0.750, 1.000, 0.686, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 50%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 75% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 2 of 4 | 69% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 24 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 13 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, classNames, styles, style, treeData, directoryIcons, previewRender, directoryTitle, previewTitle, selectable, defaultSelectedFile, defaultExpandAll, selectedFile, onSelectedFileChange, directoryTreeWith, emptyRender, defaultExpandedPaths, expandedPaths, onExpandedPathsChange, onFileClick, onFolderClick, contextMenu, onRightClick. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 58 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, className, classNames, styles, style, treeData, directoryIcons, previewRender, directoryTitle, previewTitle, selectable, defaultSelectedFile, defaultExpandAll, selectedFile, onSelectedFileChange, directoryTreeWith, emptyRender, defaultExpandedPaths, expandedPaths, onExpandedPathsChange, onFileClick, onFolderClick, contextMenu, onRightClick. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing required inputs | Resilience & Error Handling | 43% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'prefixCls', 'className', 'style', 'directoryIcons', 'previewRender', 'directoryTitle', 'previewTitle', 'emptyRender', 'defaultExpandedPaths', 'expandedPaths', 'contextMenu', 'onRightClick', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 24% | The component delivers 324.3 KB of code from outside its repository, most of it from @ant-design/cssinjs, react-syntax-highlighter, @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/folder/index.js:149` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'isValidSelectedFile' |
| `es/folder/index.js:258` | `react/exhaustive-deps` | error | React Hook useEffect has missing dependencies: 'locale.noService', and 'locale.loadError' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

8 elements, nested 6 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ Flex
   └─ Splitter
      ├─ Splitter.Panel
      │  └─ div
      │     └─ DirectoryTree
      └─ Splitter.Panel
         └─ FilePreview
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| DirectoryTree | `./DirectoryTree` | _not audited_ |
| FilePreview | `./FilePreview` | _not audited_ |
| [Flex](../ant-design-ant-design/antd-flex.md) | `antd` | 73.5 |
| [Splitter](../ant-design-ant-design/antd-splitter.md) | `antd` | 73.8 |
| Splitter.Panel | `antd` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Folder
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Folder: [0.93, 0.50] radius: 8, color: #1a7f37
    UploadList: [0.82, 0.35]
    PtgCircle: [0.72, 0.62]
    FixedHolder: [0.59, 0.56]
    QRCode: [0.47, 0.90]
    RawListWithRef: [0.38, 0.61]
    ScrollBar: [0.26, 0.45]
    ThoughtChain: [0.22, 0.52]
    ImgCrop: [0.08, 0.45]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.36 | 1 | [UploadList](../ant-design-ant-design/antd-uploadlist.md) |
| 0.37 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.38 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.38 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.39 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.39 | 1 | [ScrollBar](../react-component-virtual-list/rc-component-virtual-list-scrollbar.md) |
| 0.39 | 1 | [ThoughtChain](ant-design-x-thoughtchain.md) |
| 0.40 | 1 | [ImgCrop](../nanxiaobei-antd-img-crop/antd-img-crop-imgcrop.md) |
| 0.40 | 1 | [Mermaid](ant-design-x-mermaid.md) |
| 0.40 | 1 | [ForwardBubbleList](ant-design-x-forwardbubblelist.md) |
| 0.40 | 1 | [Think](ant-design-x-think.md) |
| 0.41 | 1 | [ThoughtChain.Item](ant-design-x-thoughtchain-item.md) |
| 0.41 | 1 | [Filler](../react-component-virtual-list/rc-component-virtual-list-filler.md) |
| 0.41 | 1 | [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.41 | 1 | [List](../react-component-virtual-list/rc-component-virtual-list-list.md) |
| 0.42 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.42 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.42 | 1 | [Content · @rc-component/dialog](../react-component-dialog/rc-component-dialog-content.md) |
| 0.42 | 1 | [Tabs](../react-component-tabs/rc-component-tabs-tabs.md) |
| 0.42 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.42 | 1 | [SelectPositioner](../mui-base-ui/base-ui-react-selectpositioner.md) |
| 0.42 | 1 | [Prompts](ant-design-x-prompts.md) |
| 0.42 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.42 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.42 | 1 | [Sources](ant-design-x-sources.md) |
| 0.43 | 1 | [Marquee](../justin-chu-react-fast-marquee/react-fast-marquee-marquee.md) |
| 0.43 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2019-ui-removescroll.md) |
| 0.43 | 1 | [ComboboxPositioner](../mui-base-ui/base-ui-react-comboboxpositioner.md) |
| 0.43 | 2 | [Image · next](../vercel-next-js/next-image.md), [Image · next](../vercel-next-js/next-image.md) |
| 0.43 | 1 | [PopoverPositioner](../mui-base-ui/base-ui-react-popoverpositioner.md) |
| 0.43 | 1 | [NodeResizeControl](../xyflow-xyflow/xyflow-react-noderesizecontrol.md) |
| 0.43 | 1 | [MotionTreeNode](../react-component-tree/rc-component-tree-motiontreenode.md) |
| 0.43 | 1 | [Notifications](../react-component-notification/rc-component-notification-notifications.md) |
| 0.43 | 1 | [MenuPositioner](../mui-base-ui/base-ui-react-menupositioner.md) |
| 0.43 | 1 | [Menubar](../mui-base-ui/base-ui-react-menubar.md) |
| 0.43 | 1 | [Welcome](ant-design-x-welcome.md) |
| 0.43 | 1 | [Content · @rc-component/notification](../react-component-notification/rc-component-notification-content.md) |
| 0.44 | 1 | [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) |
| 0.44 | 1 | [NavigationMenuTrigger](../mui-base-ui/base-ui-react-navigationmenutrigger.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/folder/index.js`
- Read on 2026-12-02
- Fingerprint `098f967ecb61`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
