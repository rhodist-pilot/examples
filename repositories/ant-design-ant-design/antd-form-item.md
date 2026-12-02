---
component: ant-design/ant-design#components/form/FormItem/index.tsx:Form.Item
name: Form.Item
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 58.03
dimensions:
  accessibility: null
  api-design: 0.6571
  code-quality: 0.8284
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 0
  performance: 0.5
  resilience: 0.0714
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - few-inputs
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - simple-functions
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/input-number/index.tsx:InputNumber
  - ant-design/ant-design#components/collapse/CollapsePanel.tsx:CollapsePanel
  - ant-design/ant-design#components/button/DefaultLoadingIcon.tsx:DefaultLoadingIcon
  - ant-design/ant-design#components/typography/Base/index.tsx:Base
  - ant-design/ant-design#components/badge/ScrollNumber.tsx:ScrollNumber
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 67acb06c72d7
---

# Form.Item

[← all components](../../README.md) · 58.0 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Form.Item
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Form.Item"]{1.000, 0.657, 0.143, 0.000, 0.500, 0.828, 1.000, 0.000, 0.071, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 6 | 66%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 83% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 7%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, noStyle, style, className, rootClassName, children, id, hasFeedback, validateStatus, required, hidden, initialValue, messageVariables, layout. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 61 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing optional inputs | Resilience & Error Handling | 7% | Every optional input can be left out without breaking the component. | Add defensive access for the 13 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Input count | API Design | 60% | The component takes few enough inputs to be understood at a glance. | The component takes 14 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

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
Field  text from computed
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Field | `@rc-component/form` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Form.Item
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Form.Item: [0.93, 0.50] radius: 8, color: #1a7f37
    InputNumber: [0.82, 0.87]
    CollapsePanel: [0.81, 0.89]
    DefaultLoadingIcon: [0.49, 0.80]
    Base: [0.45, 0.47]
    ScrollNumber: [0.15, 0.90]
    Indicator: [0.10, 0.59]
    SwitcherIconCom: [0.09, 0.58]
    Menu.Divider: [0.08, 0.85]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.26 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.28 | 1 | [DefaultLoadingIcon](antd-defaultloadingicon.md) |
| 0.28 | 1 | [Base](antd-base.md) |
| 0.30 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.30 | 1 | [Indicator](antd-indicator.md) |
| 0.30 | 1 | [SwitcherIconCom](antd-switchericoncom.md) |
| 0.30 | 1 | [Menu.Divider](antd-menu-divider.md) |
| 0.30 | 1 | [Segmented](antd-segmented.md) |
| 0.31 | 1 | [Listy](antd-listy.md) |
| 0.31 | 1 | [Button.Group](antd-button-group.md) |
| 0.31 | 1 | [App](antd-app.md) |
| 0.31 | 1 | [FormItemLabel](antd-formitemlabel.md) |
| 0.32 | 1 | [NoCompactStyle](antd-nocompactstyle.md) |
| 0.32 | 1 | [BorderBeamEffect](antd-borderbeameffect.md) |
| 0.32 | 1 | [PurePanel · antd](antd-components-popconfirm-purepanel-purepanel.md) |
| 0.32 | 1 | [Table.Header](../leboncoin-spark-web/spark-ui-components-table-header.md) |
| 0.32 | 1 | [Carousel](antd-carousel.md) |
| 0.32 | 1 | [UserAvatar](../leboncoin-spark-android/spark-useravatar.md) |
| 0.32 | 1 | [Table.Cell](../leboncoin-spark-web/spark-ui-components-table-cell.md) |
| 0.32 | 1 | [SparkUserAvatar](../leboncoin-spark-android/spark-sparkuseravatar.md) |
| 0.33 | 1 | [ToastBar](../timolins-react-hot-toast/react-hot-toast-toastbar.md) |
| 0.33 | 1 | [Form](antd-form.md) |
| 0.33 | 1 | [Circle](antd-circle.md) |
| 0.33 | 1 | [Rect](../tusen-ai-naive-ui/naive-ui-rect.md) |
| 0.33 | 1 | [ConfirmDialogWrapper](antd-confirmdialogwrapper.md) |
| 0.33 | 1 | [Collapse](antd-collapse.md) |
| 0.34 | 1 | [LinkBox.Raised](../leboncoin-spark-web/spark-ui-components-linkbox-raised.md) |
| 0.34 | 1 | [Input.TextArea](antd-input-textarea.md) |
| 0.34 | 1 | [Table.Body](../leboncoin-spark-web/spark-ui-components-table-body.md) |
| 0.34 | 1 | [FormItemInput](antd-formiteminput.md) |
| 0.34 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.34 | 1 | [Drawer](antd-drawer.md) |
| 0.34 | 1 | [NzTreeNodeSwitcher](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodeswitcher.md) |
| 0.34 | 1 | [CollapseItemContent](../tusen-ai-naive-ui/naive-ui-collapseitemcontent.md) |
| 0.34 | 1 | [PurePanel · antd](antd-components-modal-purepanel-purepanel.md) |
| 0.34 | 1 | [NavigationMenuViewport](../mui-base-ui/base-ui-react-navigationmenuviewport.md) |
| 0.34 | 1 | [TooltipBox](../leboncoin-spark-android/spark-tooltipbox.md) |
| 0.34 | 1 | [Tree](antd-tree.md) |
| 0.34 | 1 | [ComboboxList](../mui-base-ui/base-ui-react-comboboxlist.md) |

## Where these numbers came from

- Source: `components/form/FormItem/index.tsx`
- Read on 2026-12-02
- Fingerprint `67acb06c72d7`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
