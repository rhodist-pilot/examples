---
component: ant-design/ant-design#components/transfer/ListItem.tsx:ListItem
name: ListItem
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 78.02
dimensions:
  accessibility: null
  api-design: 0.5583
  code-quality: 0.9474
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 1
  performance: 0.5
  resilience: 0.6667
  security: 1
  testing: 0.9077
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - changelog
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - input-naming
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/float-button/BackTop.tsx:BackTop
  - ant-design/ant-design#components/form/FormItem/index.tsx:Form.Item
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/chips/Chip.kt:ChipSelectable
  - ant-design/ant-design#components/collapse/CollapsePanel.tsx:CollapsePanel
  - ant-design/ant-design#components/collapse/Collapse.tsx:Collapse
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 6fa8b23b4cfb
---

# ListItem

[← all components](../../README.md) · 78.0 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ListItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ListItem"]{1.000, 0.558, 0.143, 0.908, 0.500, 0.947, 1.000, 1.000, 0.667, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 7 | 56%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 91% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 67% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, classNames, styles, renderedText, renderedEl, disabled, checked, onClick, onRemove, item, showRemove, removeLabel. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input naming | API Design | 67% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: renderedEl (slot). |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
li           text from prop
└─ Checkbox
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Checkbox](antd-checkbox.md) | `../checkbox` | 72.0 |

## How it compares

```mermaid
quadrantChart
    title ListItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ListItem: [0.93, 0.50] radius: 8, color: #1a7f37
    BackTop: [0.82, 0.40]
    Form.Item: [0.51, 0.10]
    ChipSelectable: [0.33, 0.73]
    CollapsePanel: [0.22, 0.45]
    Collapse: [0.19, 0.47]
    OverrideProvider: [0.15, 0.38]
    Watermark: [0.12, 0.33]
    InternalBreadcrumbItem: [0.08, 0.43]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.39 | 1 | [BackTop](antd-components-float-button-backtop-backtop.md) |
| 0.40 | 1 | [Form.Item](antd-form-item.md) |
| 0.41 | 1 | [ChipSelectable](../leboncoin-spark-android/spark-chipselectable.md) |
| 0.41 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.41 | 1 | [Collapse](antd-collapse.md) |
| 0.41 | 1 | [OverrideProvider](antd-overrideprovider.md) |
| 0.41 | 1 | [Watermark](antd-watermark.md) |
| 0.42 | 1 | [InternalBreadcrumbItem](antd-internalbreadcrumbitem.md) |
| 0.42 | 1 | [Breadcrumb.Item](antd-breadcrumb-item.md) |
| 0.42 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.42 | 1 | [FileUploadSingleButton](../leboncoin-spark-android/spark-fileuploadsinglebutton.md) |
| 0.42 | 1 | [TreeSelect](antd-treeselect.md) |
| 0.43 | 1 | [AnimatedNullableVisibility](../leboncoin-spark-android/spark-catalog-animatednullablevisibility.md) |
| 0.43 | 1 | [Chip](../leboncoin-spark-android/spark-chip.md) |
| 0.43 | 1 | [FileUploadButton](../leboncoin-spark-android/spark-fileuploadbutton.md) |
| 0.43 | 1 | [Circle](antd-circle.md) |
| 0.43 | 1 | [ConfirmCancelBtn](antd-confirmcancelbtn.md) |
| 0.43 | 1 | [Anchor](antd-anchor.md) |
| 0.43 | 1 | [Drawer](antd-drawer.md) |
| 0.43 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.44 | 1 | [ColorTrigger](antd-colortrigger.md) |
| 0.44 | 1 | [Dropdown.Button](antd-dropdown-button.md) |
| 0.44 | 1 | [SwitcherIconCom](antd-switchericoncom.md) |
| 0.44 | 1 | [Indicator](antd-indicator.md) |
| 0.44 | 1 | [DefaultLoadingIcon](antd-defaultloadingicon.md) |
| 0.44 | 1 | [App](antd-app.md) |
| 0.44 | 1 | [Snackbar](../leboncoin-spark-android/spark-snackbar.md) |
| 0.44 | 1 | [Form.ErrorList](antd-form-errorlist.md) |
| 0.44 | 1 | [Button.Group](antd-button-group.md) |
| 0.44 | 1 | [ButtonGroup](../leboncoin-spark-android/spark-catalog-buttongroup.md) |
| 0.44 | 1 | [ConfirmOkBtn](antd-confirmokbtn.md) |
| 0.44 | 1 | [TooltipBox](../leboncoin-spark-android/spark-tooltipbox.md) |
| 0.45 | 1 | [Carousel](antd-carousel.md) |
| 0.45 | 1 | [ToastBar](../timolins-react-hot-toast/react-hot-toast-toastbar.md) |
| 0.45 | 1 | [Tree](antd-tree.md) |
| 0.45 | 1 | [SparkSelectionCard](../leboncoin-spark-android/spark-sparkselectioncard.md) |
| 0.45 | 1 | [NavigationDrawerItem](../leboncoin-spark-android/spark-navigationdraweritem.md) |
| 0.45 | 1 | [Tab](../leboncoin-spark-android/spark-tab.md) |
| 0.45 | 1 | [DrawerPanel](antd-drawerpanel.md) |
| 0.45 | 1 | [AccessibleAnimationModifier](../leboncoin-spark-ios/sparkcommon-accessibleanimationmodifier.md) |

## Where these numbers came from

- Source: `components/transfer/ListItem.tsx`
- Read on 2026-12-02
- Fingerprint `6fa8b23b4cfb`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
