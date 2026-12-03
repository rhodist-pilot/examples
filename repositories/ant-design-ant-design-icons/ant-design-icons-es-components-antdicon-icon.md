---
component: ant-design/ant-design-icons#es/components/AntdIcon.js:Icon
name: Icon
repository: ant-design/ant-design-icons
origin: installed
owner: null
ownerSource: null
version: 6.3.4
score: 61.62
dimensions:
  accessibility: 0.76
  api-design: 0.6
  code-quality: 0.975
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.9286
  resilience: 0.1429
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - input-documentation
  - keyboard-operability
  - required-input-defaults
  - semantic-elements
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design-icons#es/components/AntdIconLight.js:Icon
  - ant-design/ant-design-icons#es/components/Icon.js:Icon
  - ant-design/x#es/sender/components/ActionButton.js:ActionButton
  - leboncoin/spark-web#packages/components/src/scrolling-list/ScrollingListNextButton.tsx:ScrollingList.NextButton
  - leboncoin/spark-web#packages/components/src/scrolling-list/ScrollingListPrevButton.tsx:ScrollingList.PrevButton
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 842f72447540
---

# Icon

[← all components](../../README.md) · 61.6 · react · ant-design/ant-design-icons

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Icon
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Icon"]{0.760, 1.000, 0.600, 0.000, 0.000, 0.929, 0.975, 1.000, 0.143, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 8 | 76%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 93% |
| Code Quality | 0.08 | 70% | 6 of 6 | 98% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 14%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, icon, spin, rotate, tabIndex, onClick, twoToneColor. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: className, icon, spin, rotate, tabIndex, onClick, twoToneColor. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing required inputs | Resilience & Error Handling | 14% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'className', 'icon', 'spin', 'tabIndex', 'onClick', 'twoToneColor', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/components/AntdIcon.js:3` | `no-func-assign` | error | '_extends' is a function. |
| `es/components/Icon.js:1` | `no-func-assign` | error | '_extends' is a function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
span          role="img"  ·  aria-label="(dynamic)"
└─ ReactIcon
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **span** — Responds to pointer input but not to the keyboard.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| ReactIcon | `./IconBaseTwoTone` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [Icon](ant-design-icons-es-components-antdiconlight-icon.md) | identical |

## How it compares

```mermaid
quadrantChart
    title Icon
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Icon · ant-design/icons +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    Icon · ant-design/icons: [0.82, 0.68]
    ActionButton: [0.64, 0.26]
    ScrollingList.NextButton +1 tied: [0.50, 0.90]
    ThoughtChain.Item: [0.22, 0.22]
    NMenuOption: [0.16, 0.74]
    Steps: [0.16, 0.68]
    AddButton: [0.09, 0.53]
    NzSelectClear: [0.08, 0.80]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [Icon · @ant-design/icons](ant-design-icons-es-components-antdiconlight-icon.md) |
| 0.21 | 1 | [Icon · @ant-design/icons](ant-design-icons-es-components-icon-icon.md) |
| 0.23 | 1 | [ActionButton](../ant-design-x/ant-design-x-actionbutton.md) |
| 0.25 | 2 | [ScrollingList.NextButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-nextbutton.md), [ScrollingList.PrevButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-prevbutton.md) |
| 0.28 | 1 | [ThoughtChain.Item](../ant-design-x/ant-design-x-thoughtchain-item.md) |
| 0.29 | 1 | [NMenuOption](../tusen-ai-naive-ui/naive-ui-nmenuoption.md) |
| 0.29 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.29 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.30 | 1 | [NzSelectClear](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzselectclear.md) |
| 0.30 | 1 | [Sparkline](../vendor-chart-kit/vendor-chart-kit-sparkline.md) |
| 0.30 | 1 | [Loading](../tusen-ai-naive-ui/naive-ui-loading.md) |
| 0.30 | 1 | [OneTimePasswordFieldHiddenInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.31 | 1 | [UpNavigationIcon](../leboncoin-spark-android/spark-upnavigationicon.md) |
| 0.31 | 1 | [ThemingIcon](../ng-zorro-ng-zorro-antd/ng-zorro-antd-themingicon.md) |
| 0.31 | 1 | [ToolbarRoot](../mui-base-ui/base-ui-react-toolbarroot.md) |
| 0.31 | 1 | [Input](../tailwindlabs-headlessui/playground-react-input.md) |
| 0.31 | 1 | [Img](../huntabyte-bits-ui/docs-img.md) |
| 0.31 | 1 | [ForwardSystemBubble](../ant-design-x/ant-design-x-forwardsystembubble.md) |
| 0.31 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.31 | 1 | [ToolbarButton](../mui-base-ui/base-ui-react-toolbarbutton.md) |
| 0.31 | 1 | [ForwardDividerBubble](../ant-design-x/ant-design-x-forwarddividerbubble.md) |
| 0.31 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.31 | 2 | [FileUpload.ItemDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.31 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.31 | 1 | [Button](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.31 | 1 | [QRCodeSVG](../react-component-qrcode/rc-component-qrcode-qrcodesvg.md) |
| 0.31 | 1 | [TabsList](../mui-base-ui/base-ui-react-tabslist.md) |
| 0.31 | 1 | [ComboboxGroup](../mui-base-ui/base-ui-react-comboboxgroup.md) |
| 0.31 | 1 | [ScrollAreaRoot](../mui-base-ui/base-ui-react-scrollarearoot.md) |
| 0.31 | 2 | [NavigationMenuLink](../mui-base-ui/base-ui-react-navigationmenulink.md), [ToolbarInput](../mui-base-ui/base-ui-react-toolbarinput.md) |
| 0.31 | 1 | [FieldItem](../mui-base-ui/base-ui-react-fielditem.md) |
| 0.31 | 1 | [ScrollAreaScrollbar](../mui-base-ui/base-ui-react-scrollareascrollbar.md) |
| 0.32 | 2 | [FieldsetRoot](../mui-base-ui/base-ui-react-fieldsetroot.md), [ToolbarGroup](../mui-base-ui/base-ui-react-toolbargroup.md) |
| 0.32 | 1 | [MiniMapNode](../xyflow-xyflow/xyflow-react-minimapnode.md) |
| 0.32 | 1 | [NavigationMenuList](../mui-base-ui/base-ui-react-navigationmenulist.md) |
| 0.32 | 1 | [ComboboxChips](../mui-base-ui/base-ui-react-comboboxchips.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/components/AntdIcon.js`
- Read on 2026-12-02
- Fingerprint `842f72447540`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
