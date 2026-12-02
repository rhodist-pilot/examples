---
component: ant-design/ant-design#components/upload/Upload.tsx:Upload
name: Upload
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 75.64
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.7422
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 1
  performance: 0.5
  resilience: 0.6333
  security: 1
  testing: 0.9385
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - changelog
  - component-description
  - few-inputs
  - few-runtime-dependencies
  - input-documentation
  - loading-state-handling
  - required-input-defaults
  - simple-functions
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/upload/UploadList/index.tsx:UploadList
  - ant-design/x#es/attachments/index.js:Attachments
  - react-component/collapse#es/Collapse.js:Collapse
  - react-component/tooltip#es/Tooltip.js:Tooltip
  - react-component/cascader#es/Cascader.js:Cascader
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 52d90bddcdb5
---

# Upload

[← all components](../../README.md) · 75.6 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Upload
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Upload"]{1.000, 0.500, 0.143, 0.939, 0.500, 0.742, 1.000, 1.000, 0.633, 1.000, 1.000, 1.000}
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
| Testing | 0.12 | 60% | 5 of 5 | 94% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 74% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 2 of 4 | 63% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 32 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: fileList, defaultFileList, onRemove, showUploadList, listType, onPreview, onDownload, onChange, onDrop, onFocus, previewFile, disabled, locale, iconRender, isImageUrl, progress, prefixCls, className, type, children, style, itemRender, maxCount, data, multiple, hasControlInside, action, accept, supportServerRender, rootClassName, styles, classNames. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 44 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: fileList, defaultFileList, onRemove, showUploadList, listType, onPreview, onDownload, onChange, onDrop, onFocus, previewFile, disabled, locale, iconRender, isImageUrl, progress, prefixCls, className, type, children, style, itemRender, maxCount, data, multiple, hasControlInside, action, accept, supportServerRender, rootClassName, styles, classNames. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing required inputs | Resilience & Error Handling | 17% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'defaultFileList', 'onRemove', 'onPreview', 'onDownload', 'onFocus', 'previewFile', 'disabled', 'locale', 'iconRender', 'isImageUrl', 'progress', 'prefixCls', 'className', 'children', 'style', 'itemRender', 'accept', 'rootClassName', 'styles', 'classNames', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/upload/Upload.tsx:111` | `react/void-use-memo` | error | useMemo() callbacks must return a value |
| `components/upload/Upload.tsx:112` | `react/purity` | error | Cannot call impure function during render |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
span  text from prop  ·  onFocus
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) | 63.4 |
| [Upload.Dragger](antd-upload-dragger.md) | 77.3 |

## How it compares

```mermaid
quadrantChart
    title Upload
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Upload: [0.93, 0.50] radius: 8, color: #1a7f37
    UploadList: [0.82, 0.10]
    Attachments: [0.73, 0.28]
    Collapse: [0.54, 0.21]
    Tooltip: [0.23, 0.39]
    Cascader: [0.18, 0.35]
    Tabs: [0.13, 0.33]
    SliderThumb: [0.12, 0.26]
    Mermaid: [0.08, 0.20]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.39 | 1 | [UploadList](antd-uploadlist.md) |
| 0.40 | 1 | [Attachments](../ant-design-x/ant-design-x-attachments.md) |
| 0.42 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.45 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.46 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.46 | 1 | [Tabs](../react-component-tabs/rc-component-tabs-tabs.md) |
| 0.46 | 1 | [SliderThumb](../mui-base-ui/base-ui-react-sliderthumb.md) |
| 0.47 | 1 | [Mermaid](../ant-design-x/ant-design-x-mermaid.md) |
| 0.47 | 1 | [Actions](../ant-design-x/ant-design-x-actions.md) |
| 0.48 | 1 | [NzFilterTrigger](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzfiltertrigger.md) |
| 0.48 | 1 | [BaseInput](../react-component-input/rc-component-input-baseinput.md) |
| 0.48 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.48 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.48 | 1 | [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.48 | 1 | [Content](../react-component-dialog/rc-component-dialog-content.md) |
| 0.48 | 1 | [TypedSelect](../react-component-select/rc-component-select-typedselect.md) |
| 0.49 | 1 | [ThoughtChain](../ant-design-x/ant-design-x-thoughtchain.md) |
| 0.49 | 1 | [NavigationMenuPositioner](../mui-base-ui/base-ui-react-navigationmenupositioner.md) |
| 0.49 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.49 | 1 | [Marquee](../justin-chu-react-fast-marquee/react-fast-marquee-marquee.md) |
| 0.49 | 1 | [TooltipPositioner](../mui-base-ui/base-ui-react-tooltippositioner.md) |
| 0.49 | 1 | [PreviewCardPositioner](../mui-base-ui/base-ui-react-previewcardpositioner.md) |
| 0.49 | 1 | [FloatingLayerContent](../huntabyte-bits-ui/bits-ui-floatinglayercontent.md) |
| 0.49 | 1 | [AvatarImage](../mui-base-ui/base-ui-react-avatarimage.md) |
| 0.49 | 1 | [MenuPositioner](../mui-base-ui/base-ui-react-menupositioner.md) |
| 0.49 | 1 | [ImgCrop](../nanxiaobei-antd-img-crop/antd-img-crop-imgcrop.md) |
| 0.49 | 1 | [ComboboxPositioner](../mui-base-ui/base-ui-react-comboboxpositioner.md) |
| 0.49 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.49 | 1 | [PopoverPositioner](../mui-base-ui/base-ui-react-popoverpositioner.md) |
| 0.50 | 1 | [NodeResizeControl](../xyflow-xyflow/xyflow-react-noderesizecontrol.md) |
| 0.50 | 1 | [SelectPositioner](../mui-base-ui/base-ui-react-selectpositioner.md) |
| 0.50 | 1 | [MotionTreeNode](../react-component-tree/rc-component-tree-motiontreenode.md) |
| 0.50 | 1 | [Sources](../ant-design-x/ant-design-x-sources.md) |
| 0.50 | 1 | [GradientText](../tusen-ai-naive-ui/naive-ui-gradienttext.md) |
| 0.50 | 1 | [Toggle](../mui-base-ui/base-ui-react-toggle.md) |
| 0.50 | 1 | [CdkStep](../angular-components/angular-cdk-cdkstep.md) |
| 0.50 | 1 | [Composite](../floating-ui-floating-ui/floating-ui-react-composite.md) |
| 0.50 | 1 | [PopperLayerForceMount](../huntabyte-bits-ui/bits-ui-popperlayerforcemount.md) |
| 0.50 | 1 | [Cell](../react-component-table/rc-component-table-cell.md) |
| 0.50 | 1 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md) |

## Where these numbers came from

- Source: `components/upload/Upload.tsx`
- Read on 2026-12-02
- Fingerprint `52d90bddcdb5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
