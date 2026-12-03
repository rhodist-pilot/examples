---
component: react-component/switch#es/index.js:Switch
name: Switch
repository: react-component/switch
origin: installed
owner: null
ownerSource: null
version: 1.0.4
score: 73.66
dimensions:
  accessibility: 1
  api-design: 0.6714
  code-quality: 1
  composition: 0.6
  dependencies: 1
  documentation: 0.4375
  i18n: 1
  performance: 0.6667
  resilience: 0.8056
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
  - form-integration
  - input-documentation
  - required-input-defaults
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - react-component/checkbox#es/index.js:Checkbox
  - react-component/mentions#es/Mentions.js:Mentions
  - react-component/input#es/ResizableTextArea.js:ResizableTextArea
  - react-component/select#es/SelectInput/Input.js:Input
  - ant-design/ant-design#components/tag/CheckableTag.tsx:Tag.CheckableTag
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 078b7e7b6dbc
---

# Switch

[← all components](../../README.md) · 73.7 · react · react-component/switch

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Switch
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Switch"]{1.000, 1.000, 0.671, 0.438, 0.000, 0.667, 1.000, 1.000, 1.000, 0.806, 0.600, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 8 of 8 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 67%, below threshold |
| Documentation | 0.10 | 70% | 3 of 7 | 44%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 67% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 81% |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 60% |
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
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, checked, defaultChecked, disabled, loadingIcon, checkedChildren, unCheckedChildren, onClick, onChange, onKeyDown, styles, classNames. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, className, checked, defaultChecked, disabled, loadingIcon, checkedChildren, unCheckedChildren, onClick, onChange, onKeyDown, styles, classNames. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Missing required inputs | Resilience & Error Handling | 42% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'className', 'checked', 'disabled', 'loadingIcon', 'checkedChildren', 'unCheckedChildren', 'classNames', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Usage examples | Documentation | 67% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 2 of 3 found. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/index.js:1` | `no-func-assign` | error | '_extends' is a function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
button      text from prop  ·  onKeyDown  ·  role="switch"  ·  aria-checked="(dynamic)"
└─ span
   ├─ span  text from prop
   └─ span  text from prop
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Switch
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Switch: [0.93, 0.50] radius: 8, color: #1a7f37
    Checkbox: [0.82, 0.44]
    Mentions: [0.41, 0.12]
    ResizableTextArea: [0.30, 0.32]
    Input: [0.26, 0.10]
    Tag.CheckableTag: [0.18, 0.64]
    ColorPicker · rc-component/color-picker: [0.14, 0.24]
    SenderSwitch: [0.13, 0.11]
    ConfiguredSwitch: [0.08, 0.37]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.38 | 1 | [Checkbox](../react-component-checkbox/rc-component-checkbox-checkbox.md) |
| 0.42 | 1 | [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) |
| 0.43 | 1 | [ResizableTextArea](../react-component-input/rc-component-input-resizabletextarea.md) |
| 0.44 | 1 | [Input](../react-component-select/rc-component-select-input.md) |
| 0.44 | 1 | [Tag.CheckableTag](../ant-design-ant-design/antd-tag-checkabletag.md) |
| 0.45 | 1 | [ColorPicker · @rc-component/color-picker](../react-component-color-picker/rc-component-color-picker-colorpicker.md) |
| 0.45 | 1 | [SenderSwitch](../ant-design-x/ant-design-x-senderswitch.md) |
| 0.45 | 1 | [ConfiguredSwitch](../leboncoin-spark-android/spark-catalog-configuredswitch.md) |
| 0.46 | 1 | [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) |
| 0.46 | 2 | [Icon · @ant-design/icons](../ant-design-ant-design-icons/ant-design-icons-es-components-antdicon-icon.md), [Icon · @ant-design/icons](../ant-design-ant-design-icons/ant-design-icons-es-components-antdiconlight-icon.md) |
| 0.46 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |
| 0.46 | 1 | [SparkSwitch](../leboncoin-spark-android/spark-sparkswitch.md) |
| 0.46 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.46 | 1 | [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) |
| 0.46 | 1 | [ThoughtChain.Item](../ant-design-x/ant-design-x-thoughtchain-item.md) |
| 0.46 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.47 | 1 | [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) |
| 0.47 | 1 | [TextArea](../react-component-input/rc-component-input-textarea.md) |
| 0.47 | 1 | [ConfigedCheckbox](../leboncoin-spark-android/spark-catalog-configedcheckbox.md) |
| 0.47 | 1 | [CollapsibleRoot](../mui-base-ui/base-ui-react-collapsibleroot.md) |
| 0.47 | 1 | [FieldControl](../mui-base-ui/base-ui-react-fieldcontrol.md) |
| 0.47 | 1 | [ActionButton](../ant-design-x/ant-design-x-actionbutton.md) |
| 0.47 | 1 | [ConfiguredRadioButton](../leboncoin-spark-android/spark-catalog-configuredradiobutton.md) |
| 0.47 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.47 | 1 | [SwitchRoot](../mui-base-ui/base-ui-react-switchroot.md) |
| 0.48 | 1 | [SliderRoot](../mui-base-ui/base-ui-react-sliderroot.md) |
| 0.48 | 1 | [RadioGroup](../mui-base-ui/base-ui-react-radiogroup.md) |
| 0.48 | 1 | [Star](../react-component-rate/rc-component-rate-star.md) |
| 0.48 | 1 | [Rate](../react-component-rate/rc-component-rate-rate.md) |
| 0.48 | 1 | [ColorClear](../ant-design-ant-design/antd-colorclear.md) |
| 0.48 | 2 | [ScrollingList.NextButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-nextbutton.md), [ScrollingList.PrevButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-prevbutton.md) |
| 0.48 | 1 | [AccordionItem](../mui-base-ui/base-ui-react-accordionitem.md) |
| 0.48 | 1 | [Icon · @ant-design/icons](../ant-design-ant-design-icons/ant-design-icons-es-components-icon-icon.md) |
| 0.48 | 1 | [CheckboxRoot](../mui-base-ui/base-ui-react-checkboxroot.md) |
| 0.49 | 1 | [ColorPicker · antd](../ant-design-ant-design/antd-colorpicker.md) |
| 0.49 | 1 | [NavigationRailItem](../leboncoin-spark-android/spark-navigationrailitem.md) |
| 0.49 | 1 | [SwitchPair](../leboncoin-spark-android/spark-catalog-switchpair.md) |
| 0.49 | 1 | [MenuCheckboxItem](../mui-base-ui/base-ui-react-menucheckboxitem.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/index.js`
- Read on 2026-12-02
- Fingerprint `078b7e7b6dbc`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
