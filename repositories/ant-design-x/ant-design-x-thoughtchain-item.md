---
component: ant-design/x#es/thought-chain/Item.js:ThoughtChain.Item
name: ThoughtChain.Item
repository: ant-design/x
origin: installed
owner: null
ownerSource: null
version: 2.10.0
score: 56.47
dimensions:
  accessibility: 0.3333
  api-design: 0.5833
  code-quality: 0.9167
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: 0.5
  performance: 0.5
  resilience: 0.7857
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
  - react-component/progress#es/Circle/PtgCircle.js:PtgCircle
  - react-component/table#es/FixedHolder/index.js:FixedHolder
  - ant-design/ant-design-icons#es/components/AntdIcon.js:Icon
  - ant-design/ant-design-icons#es/components/AntdIconLight.js:Icon
  - ant-design/x#es/think/Think.js:Think
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 62d0e70fca05
---

# ThoughtChain.Item

[← all components](../../README.md) · 56.5 · react · ant-design/x

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ThoughtChain.Item
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ThoughtChain.Item"]{0.333, 1.000, 0.583, 0.143, 0.000, 0.500, 0.917, 1.000, 0.500, 0.786, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 3 | 33%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 58%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 50% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 79% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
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
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 13 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: key, blink, variant, prefixCls, rootClassName, className, classNames, style, styles, title, icon, status, onClick, description, disabled. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: key, blink, variant, prefixCls, rootClassName, className, classNames, style, styles, title, icon, status, onClick, description, disabled. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing required inputs | Resilience & Error Handling | 36% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'blink', 'prefixCls', 'rootClassName', 'className', 'style', 'title', 'icon', 'onClick', 'description', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 31% | The component delivers 221.6 KB of code from outside its repository, most of it from @ant-design/cssinjs, @rc-component/util, @ant-design/cssinjs-utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 3 deep: 1 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div        text from computed
├─ Status  when status is true or icon is true
└─ div     text from computed
   ├─ div  text from prop  ·  when title is true
   └─ div  text from prop  ·  when description is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **div** — \<div> is made interactive but has no role. A built-in element such as a button tells assistive technology what it is without one.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Status | `./Status` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title ThoughtChain.Item
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ThoughtChain.Item: [0.93, 0.50] radius: 8, color: #1a7f37
    PtgCircle: [0.82, 0.65]
    FixedHolder: [0.36, 0.59]
    Icon · ant-design/icons +1 tied: [0.23, 0.65]
    Think: [0.16, 0.53]
    ThoughtChain: [0.13, 0.56]
    QRCode: [0.11, 0.90]
    ComboboxInput: [0.10, 0.68]
    GroupHeaderWithRef: [0.08, 0.61]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.27 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.28 | 2 | [Icon · @ant-design/icons](../ant-design-ant-design-icons/ant-design-icons-es-components-antdicon-icon.md), [Icon · @ant-design/icons](../ant-design-ant-design-icons/ant-design-icons-es-components-antdiconlight-icon.md) |
| 0.28 | 1 | [Think](ant-design-x-think.md) |
| 0.28 | 1 | [ThoughtChain](ant-design-x-thoughtchain.md) |
| 0.28 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.29 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.29 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.29 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.29 | 1 | [Sources](ant-design-x-sources.md) |
| 0.29 | 1 | [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.30 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2019-ui-removescroll.md) |
| 0.30 | 1 | [PopoverPositioner](../mui-base-ui/base-ui-react-popoverpositioner.md) |
| 0.30 | 1 | [Content · @rc-component/notification](../react-component-notification/rc-component-notification-content.md) |
| 0.30 | 1 | [SelectPositioner](../mui-base-ui/base-ui-react-selectpositioner.md) |
| 0.30 | 1 | [Welcome](ant-design-x-welcome.md) |
| 0.30 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.30 | 1 | [ComboboxPositioner](../mui-base-ui/base-ui-react-comboboxpositioner.md) |
| 0.31 | 1 | [ForwardBubbleList](ant-design-x-forwardbubblelist.md) |
| 0.31 | 1 | [SelectPopup](../mui-base-ui/base-ui-react-selectpopup.md) |
| 0.31 | 1 | [Flex](../ant-design-ant-design/antd-flex.md) |
| 0.32 | 1 | [MenuPositioner](../mui-base-ui/base-ui-react-menupositioner.md) |
| 0.32 | 1 | [Prompts](ant-design-x-prompts.md) |
| 0.32 | 1 | [InternalPanel](../ant-design-ant-design/antd-internalpanel.md) |
| 0.32 | 1 | [Notification](../react-component-notification/rc-component-notification-notification.md) |
| 0.32 | 1 | [Tour](../ant-design-ant-design/antd-tour.md) |
| 0.32 | 1 | [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) |
| 0.32 | 1 | [Placeholder](ant-design-x-placeholder.md) |
| 0.32 | 1 | [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) |
| 0.33 | 1 | [Icon · @ant-design/icons](../ant-design-ant-design-icons/ant-design-icons-es-components-icon-icon.md) |
| 0.33 | 1 | [ForwardSystemBubble](ant-design-x-forwardsystembubble.md) |
| 0.33 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.33 | 1 | [Content · @rc-component/dialog](../react-component-dialog/rc-component-dialog-content.md) |
| 0.33 | 1 | [Filler](../react-component-virtual-list/rc-component-virtual-list-filler.md) |
| 0.33 | 1 | [PreviewCardPositioner](../mui-base-ui/base-ui-react-previewcardpositioner.md) |
| 0.33 | 1 | [ToggleButton](../tusen-ai-naive-ui/naive-ui-togglebutton.md) |
| 0.33 | 1 | [ActionButton](ant-design-x-actionbutton.md) |
| 0.33 | 1 | [Menubar](../mui-base-ui/base-ui-react-menubar.md) |
| 0.33 | 1 | [BackTop](../ant-design-ant-design/antd-components-back-top-index-backtop.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/thought-chain/Item.js`
- Read on 2026-12-02
- Fingerprint `62d0e70fca05`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
