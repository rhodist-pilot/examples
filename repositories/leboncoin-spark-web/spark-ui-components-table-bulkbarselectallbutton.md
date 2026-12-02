---
component: leboncoin/spark-web#packages/components/src/table/TableBulkBar.tsx:Table.BulkBarSelectAllButton
name: Table.BulkBarSelectAllButton
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 76.82
dimensions:
  accessibility: 0.5
  api-design: 0.6667
  code-quality: 1
  composition: 1
  dependencies: 0.6354
  documentation: 0.875
  i18n: 1
  performance: 0.697
  resilience: 0
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - keyboard-operability
  - null-tolerance
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/table/TableBulkBar.tsx:Table.BulkBarClearButton
  - leboncoin/spark-web#packages/components/src/scrolling-list/ScrollingListSkipButton.tsx:ScrollingList.SkipButton
  - ant-design/ant-design#components/steps/index.tsx:Steps
  - ant-design/ant-design#components/button/ButtonGroup.tsx:Button.Group
  - ant-design/ant-design#components/modal/components/NormalCancelBtn.tsx:NormalCancelBtn
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 1dcf3161dcd3
---

# Table.BulkBarSelectAllButton

[← all components](../../README.md) · 76.8 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Table.BulkBarSelectAllButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Table.BulkBarSelectAllButton"]{0.500, 1.000, 0.667, 0.875, 0.831, 0.697, 1.000, 0.635, 1.000, 0.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 2 | 50%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 6 of 7 | 88% |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow. |
| Input documentation | Documentation | 50% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, className. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
Button       text from prop
└─ children  text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Button](spark-ui-components-button.md) | `../button` | 86.2 |

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [Table.BulkBarClearButton](spark-ui-components-table-bulkbarclearbutton.md) | identical |

## How it compares

```mermaid
quadrantChart
    title Table.BulkBarSelectAllButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Table.BulkBarSelectAllButton +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    ScrollingList.SkipButton: [0.82, 0.47]
    Steps: [0.31, 0.27]
    Button.Group: [0.25, 0.46]
    NormalCancelBtn +1 tied: [0.24, 0.10]
    LocaleProvider: [0.12, 0.38]
    Menu.Submenu: [0.12, 0.69]
    LinkBox.Raised: [0.09, 0.52]
    CircularMeter.Value +1 tied: [0.08, 0.42]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [Table.BulkBarClearButton](spark-ui-components-table-bulkbarclearbutton.md) |
| 0.13 | 1 | [ScrollingList.SkipButton](spark-ui-components-scrollinglist-skipbutton.md) |
| 0.21 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.22 | 1 | [Button.Group](../ant-design-ant-design/antd-button-group.md) |
| 0.22 | 2 | [NormalCancelBtn](../ant-design-ant-design/antd-normalcancelbtn.md), [NormalOkBtn](../ant-design-ant-design/antd-normalokbtn.md) |
| 0.24 | 1 | [LocaleProvider](../ant-design-ant-design/antd-localeprovider.md) |
| 0.24 | 1 | [Menu.Submenu](spark-ui-components-menu-submenu.md) |
| 0.24 | 1 | [LinkBox.Raised](spark-ui-components-linkbox-raised.md) |
| 0.24 | 2 | [CircularMeter.Value](spark-ui-components-circularmeter-value.md), [Progress.Value](spark-ui-components-progress-value.md) |
| 0.25 | 1 | [InputIcon](spark-ui-components-inputicon.md) |
| 0.25 | 1 | [PressResponder](../adobe-react-spectrum/react-aria-interactions-pressresponder.md) |
| 0.25 | 1 | [FocusableProvider](../adobe-react-spectrum/react-aria-interactions-focusableprovider.md) |
| 0.25 | 3 | [Combobox.Portal](spark-ui-components-combobox-portal.md), [Dropdown.Portal](spark-ui-components-dropdown-portal.md), [Popover.Portal](spark-ui-components-popover-portal.md) |
| 0.25 | 1 | [Input.Password](../ant-design-ant-design/antd-input-password.md) |
| 0.26 | 1 | [ToastProvider](spark-ui-components-toastprovider.md) |
| 0.26 | 2 | [DirectionProvider](../radix-ui-primitives/radix-ui-react-direction-directionprovider.md), [FocusScopeBranchProvider](../radix-ui-primitives/radix-ui-react-focus-scope-focusscopebranchprovider.md) |
| 0.26 | 1 | [SizeContextProvider](../ant-design-ant-design/antd-sizecontextprovider.md) |
| 0.26 | 1 | [Meter.Value](spark-ui-components-meter-value.md) |
| 0.26 | 3 | [ClearPressResponder](../adobe-react-spectrum/react-aria-interactions-clearpressresponder.md), [FormFieldProvider](spark-ui-components-formfieldprovider.md), [RadioGroupProvider](spark-ui-components-radiogroupprovider.md) |
| 0.26 | 1 | [ToastTrigger](spark-ui-components-toasttrigger.md) |
| 0.26 | 1 | [DisabledContextProvider](../ant-design-ant-design/antd-disabledcontextprovider.md) |
| 0.26 | 1 | [MotionWrapper](../ant-design-ant-design/antd-motionwrapper.md) |
| 0.27 | 1 | [Indicator](../ant-design-ant-design/antd-indicator.md) |
| 0.27 | 1 | [ActionButton](../ant-design-ant-design/antd-actionbutton.md) |
| 0.27 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.27 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.27 | 1 | [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) |
| 0.27 | 1 | [PurePanel](../ant-design-ant-design/antd-components-popover-purepanel-purepanel.md) |
| 0.27 | 2 | [FileUpload.ItemDeleteTrigger](spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.27 | 1 | [Icon](spark-ui-components-icon.md) |
| 0.28 | 2 | [IdProvider](../tailwindlabs-headlessui/headlessui-react-idprovider.md), [PopoverProvider](spark-ui-components-popoverprovider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/table/TableBulkBar.tsx`
- Read on 2026-12-02
- Fingerprint `1dcf3161dcd3`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
