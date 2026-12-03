---
component: react-component/input#es/Input.js:Input
name: Input
repository: react-component/input
origin: installed
owner: null
ownerSource: null
version: 1.4.2
score: 67.22
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.875
  composition: 0.75
  dependencies: 1
  documentation: 0.5
  i18n: 1
  performance: 0.6667
  resilience: 0.807
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-inputs
  - input-documentation
  - required-input-defaults
  - simple-functions
  - test-existence
  - tree-shakability
  - typed-inputs
similar:
  - react-component/input#es/TextArea.js:TextArea
  - react-component/select#es/SelectInput/Input.js:Input
  - mui/base-ui#slider/thumb/SliderThumb.mjs:SliderThumb
  - ant-design/x#es/prompts/index.js:Prompts
  - react-component/listy#es/VirtualList/index.js:VirtualListWithRef
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 2483965c1405
---

# Input

[← all components](../../README.md) · 67.2 · react · react-component/input

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Input
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Input"]{1.000, 0.500, 0.500, 0.000, 0.667, 0.875, 1.000, 1.000, 0.807, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 50%, below threshold |
| Documentation | 0.10 | 70% | 4 of 7 | 50%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 67% |
| Code Quality | 0.08 | 70% | 5 of 6 | 88% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 81% |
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
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 21 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: autoComplete, onChange, onFocus, onBlur, onPressEnter, onKeyDown, onKeyUp, prefixCls, disabled, htmlSize, className, maxLength, suffix, showCount, count, type, classes, classNames, styles, onCompositionStart, onCompositionEnd. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: autoComplete, onChange, onFocus, onBlur, onPressEnter, onKeyDown, onKeyUp, prefixCls, disabled, htmlSize, className, maxLength, suffix, showCount, count, type, classes, classNames, styles, onCompositionStart, onCompositionEnd. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Missing required inputs | Resilience & Error Handling | 42% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'autoComplete', 'onChange', 'onPressEnter', 'disabled', 'htmlSize', 'className', 'maxLength', 'suffix', 'showCount', 'count', 'classes', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Complexity | Code Quality | 50% | No function in the component is too complex to follow. | The most complex function scores 20 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/Input.js:1` | `no-func-assign` | error | '_extends' is a function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
BaseInput  text from i18n
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [BaseInput](rc-component-input-baseinput.md) | `./BaseInput` | 58.0 |

## How it compares

```mermaid
quadrantChart
    title Input
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Input · rc-component/input: [0.93, 0.50] radius: 8, color: #1a7f37
    TextArea: [0.82, 0.61]
    Input · rc-component/select: [0.76, 0.27]
    SliderThumb: [0.49, 0.32]
    Prompts: [0.32, 0.20]
    VirtualListWithRef: [0.21, 0.10]
    MotionTreeNode: [0.21, 0.25]
    Content: [0.19, 0.13]
    Tabs: [0.08, 0.46]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.35 | 1 | [TextArea](rc-component-input-textarea.md) |
| 0.35 | 1 | [Input · @rc-component/select](../react-component-select/rc-component-select-input.md) |
| 0.38 | 1 | [SliderThumb](../mui-base-ui/base-ui-react-sliderthumb.md) |
| 0.39 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.40 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.40 | 1 | [MotionTreeNode](../react-component-tree/rc-component-tree-motiontreenode.md) |
| 0.40 | 1 | [Content](../react-component-dialog/rc-component-dialog-content.md) |
| 0.41 | 1 | [Tabs](../react-component-tabs/rc-component-tabs-tabs.md) |
| 0.41 | 1 | [Attachments](../ant-design-x/ant-design-x-attachments.md) |
| 0.41 | 1 | [Toggle](../mui-base-ui/base-ui-react-toggle.md) |
| 0.41 | 1 | [ComboboxPositioner](../mui-base-ui/base-ui-react-comboboxpositioner.md) |
| 0.41 | 1 | [MenuPopupPlain](../mui-base-ui/base-ui-react-menupopupplain.md) |
| 0.41 | 1 | [PopoverPositioner](../mui-base-ui/base-ui-react-popoverpositioner.md) |
| 0.42 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.42 | 1 | [SelectPositioner](../mui-base-ui/base-ui-react-selectpositioner.md) |
| 0.42 | 2 | [DialogPopup](../mui-base-ui/base-ui-react-dialogpopup.md), [DrawerPopup](../mui-base-ui/base-ui-react-drawerpopup.md) |
| 0.42 | 1 | [PopoverPopup](../mui-base-ui/base-ui-react-popoverpopup.md) |
| 0.42 | 1 | [ForwardSystemBubble](../ant-design-x/ant-design-x-forwardsystembubble.md) |
| 0.42 | 1 | [Tour](../ant-design-ant-design/antd-tour.md) |
| 0.42 | 1 | [Form](../mui-base-ui/base-ui-react-form.md) |
| 0.42 | 1 | [NavigationMenuPositioner](../mui-base-ui/base-ui-react-navigationmenupositioner.md) |
| 0.43 | 1 | [ForwardDividerBubble](../ant-design-x/ant-design-x-forwarddividerbubble.md) |
| 0.43 | 1 | [TooltipPositioner](../mui-base-ui/base-ui-react-tooltippositioner.md) |
| 0.43 | 1 | [PreviewCardPositioner](../mui-base-ui/base-ui-react-previewcardpositioner.md) |
| 0.43 | 1 | [MenuPositioner](../mui-base-ui/base-ui-react-menupositioner.md) |
| 0.43 | 1 | [ToolbarButton](../mui-base-ui/base-ui-react-toolbarbutton.md) |
| 0.43 | 1 | [ToolbarRoot](../mui-base-ui/base-ui-react-toolbarroot.md) |
| 0.43 | 1 | [Welcome](../ant-design-x/ant-design-x-welcome.md) |
| 0.44 | 1 | [AvatarImage](../mui-base-ui/base-ui-react-avatarimage.md) |
| 0.44 | 1 | [Menubar](../mui-base-ui/base-ui-react-menubar.md) |
| 0.44 | 1 | [Cascader.Panel](../ant-design-ant-design/antd-cascader-panel.md) |
| 0.44 | 1 | [ScrollAreaScrollbar](../mui-base-ui/base-ui-react-scrollareascrollbar.md) |
| 0.44 | 2 | [NavigationMenuLink](../mui-base-ui/base-ui-react-navigationmenulink.md), [ToolbarInput](../mui-base-ui/base-ui-react-toolbarinput.md) |
| 0.44 | 1 | [TabsList](../mui-base-ui/base-ui-react-tabslist.md) |
| 0.44 | 1 | [Actions](../ant-design-x/ant-design-x-actions.md) |
| 0.44 | 1 | [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) |
| 0.44 | 1 | [ComboboxGroup](../mui-base-ui/base-ui-react-comboboxgroup.md) |
| 0.44 | 1 | [ScrollAreaRoot](../mui-base-ui/base-ui-react-scrollarearoot.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/Input.js`
- Read on 2026-12-02
- Fingerprint `2483965c1405`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
