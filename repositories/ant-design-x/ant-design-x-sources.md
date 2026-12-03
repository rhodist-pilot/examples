---
component: ant-design/x#es/sources/Sources.js:Sources
name: Sources
repository: ant-design/x
origin: installed
owner: null
ownerSource: null
version: 2.10.0
score: 57.44
dimensions:
  accessibility: 0.3333
  api-design: 0.5667
  code-quality: 0.9167
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 0.5
  performance: 0.5
  resilience: 0.7576
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - input-documentation
  - keyboard-operability
  - required-input-defaults
  - semantic-elements
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - ant-design/x#es/think/Think.js:Think
  - react-component/collapse#es/Panel.js:CollapsePanel
  - react-component/table#es/FixedHolder/index.js:FixedHolder
  - ant-design/x#es/thought-chain/index.js:ThoughtChain
  - ant-design/x#es/thought-chain/Item.js:ThoughtChain.Item
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: ae7d03cf2c8c
---

# Sources

[← all components](../../README.md) · 57.4 · react · ant-design/x

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Sources
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Sources"]{0.333, 1.000, 0.567, 0.143, 0.000, 0.500, 0.917, 1.000, 0.500, 0.758, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 3 | 33%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 57%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 50% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 76% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 13 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, style, styles, className, rootClassName, classNames, title, expandIconPosition, children, inline, expanded, defaultExpanded, onExpand, activeKey, items, popoverOverlayWidth. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, style, styles, className, rootClassName, classNames, title, expandIconPosition, children, inline, expanded, defaultExpanded, onExpand, activeKey, items, popoverOverlayWidth. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing required inputs | Resilience & Error Handling | 27% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'prefixCls', 'style', 'className', 'rootClassName', 'title', 'children', 'expanded', 'activeKey', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Input count | API Design | 40% | The component takes few enough inputs to be understood at a glance. | The component takes 16 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 31% | The component delivers 224.0 KB of code from outside its repository, most of it from @ant-design/cssinjs, @rc-component/util, @rc-component/motion. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

9 elements, nested 4 deep: 1 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div                     text from computed
├─ Popover              when inline is true
│  └─ div
│     └─ span           text from prop
└─ Fragment             when inline is false
   ├─ div
   │  ├─ RightOutlined
   │  └─ span           text from prop
   └─ CSSMotion         text from computed
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **div** — \<div> is made interactive but has no role. A built-in element such as a button tells assistive technology what it is without one.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| CSSMotion | `@rc-component/motion` | _not audited_ |
| [Popover](../ant-design-ant-design/antd-popover.md) | `antd` | 73.9 |
| [RightOutlined](../ant-design-ant-design-icons/ant-design-icons-rightoutlined.md) | `@ant-design/icons` | 66.8 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Sources
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Sources: [0.93, 0.50] radius: 8, color: #1a7f37
    Think: [0.82, 0.50]
    CollapsePanel: [0.80, 0.64]
    FixedHolder: [0.35, 0.56]
    ThoughtChain: [0.26, 0.53]
    ThoughtChain.Item: [0.17, 0.47]
    RemoveScroll: [0.17, 0.90]
    PtgCircle: [0.11, 0.63]
    PanelContent: [0.08, 0.52]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 1 | [Think](ant-design-x-think.md) |
| 0.20 | 1 | [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.26 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.28 | 1 | [ThoughtChain](ant-design-x-thoughtchain.md) |
| 0.29 | 1 | [ThoughtChain.Item](ant-design-x-thoughtchain-item.md) |
| 0.29 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2019-ui-removescroll.md) |
| 0.30 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.30 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.30 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.32 | 1 | [Flex](../ant-design-ant-design/antd-flex.md) |
| 0.32 | 1 | [Filler](../react-component-virtual-list/rc-component-virtual-list-filler.md) |
| 0.32 | 1 | [FloatingPortal](../mui-base-ui/base-ui-react-floatingportal.md) |
| 0.32 | 1 | [InternalPanel](../ant-design-ant-design/antd-internalpanel.md) |
| 0.33 | 1 | [ForwardBubbleList](ant-design-x-forwardbubblelist.md) |
| 0.33 | 1 | [ConfirmContent](../ant-design-ant-design/antd-confirmcontent.md) |
| 0.33 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.34 | 1 | [MenuPositioner](../mui-base-ui/base-ui-react-menupositioner.md) |
| 0.34 | 1 | [Welcome](ant-design-x-welcome.md) |
| 0.34 | 1 | [PopoverPositioner](../mui-base-ui/base-ui-react-popoverpositioner.md) |
| 0.34 | 1 | [SelectPositioner](../mui-base-ui/base-ui-react-selectpositioner.md) |
| 0.34 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.34 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.34 | 1 | [List](../react-component-virtual-list/rc-component-virtual-list-list.md) |
| 0.34 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.34 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.34 | 2 | [Dialog.CloseButton](../leboncoin-spark-web/spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](../leboncoin-spark-web/spark-ui-components-drawer-closebutton.md) |
| 0.34 | 1 | [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) |
| 0.35 | 2 | [NextScript · next](../vercel-next-js/next-nextscript.md), [NextScript · next](../vercel-next-js/next-nextscript.md) |
| 0.35 | 1 | [ComboboxPositioner](../mui-base-ui/base-ui-react-comboboxpositioner.md) |
| 0.35 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.35 | 1 | [Content](../react-component-notification/rc-component-notification-content.md) |
| 0.35 | 1 | [NavigationMenuTrigger](../mui-base-ui/base-ui-react-navigationmenutrigger.md) |
| 0.35 | 1 | [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) |
| 0.35 | 1 | [ImgCrop](../nanxiaobei-antd-img-crop/antd-img-crop-imgcrop.md) |
| 0.35 | 1 | [TabsIndicator](../mui-base-ui/base-ui-react-tabsindicator.md) |
| 0.35 | 1 | [SilentUploader](ant-design-x-silentuploader.md) |
| 0.35 | 1 | [PreviewCardPositioner](../mui-base-ui/base-ui-react-previewcardpositioner.md) |
| 0.35 | 1 | [Mermaid](ant-design-x-mermaid.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/sources/Sources.js`
- Read on 2026-12-02
- Fingerprint `ae7d03cf2c8c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
