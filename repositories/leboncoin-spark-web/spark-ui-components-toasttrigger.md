---
component: leboncoin/spark-web#packages/components/src/toast/index.tsx:ToastTrigger
name: ToastTrigger
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 74.85
dimensions:
  accessibility: 0.5
  api-design: 0.7778
  code-quality: 0.9474
  composition: 0.625
  dependencies: 0.6354
  documentation: 0.5625
  i18n: 1
  performance: 0.6463
  resilience: 0.6667
  security: 1
  testing: 0.7692
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - keyboard-operability
  - peer-dependency-correctness
  - small-dependency-tree
  - style-overrides
  - tree-shakability
  - visual-regression-baseline
similar:
  - ant-design/ant-design#components/modal/components/NormalCancelBtn.tsx:NormalCancelBtn
  - ant-design/ant-design#components/modal/components/NormalOkBtn.tsx:NormalOkBtn
  - leboncoin/spark-web#packages/components/src/scrolling-list/ScrollingListSkipButton.tsx:ScrollingList.SkipButton
  - leboncoin/spark-web#packages/components/src/table/TableBulkBar.tsx:Table.BulkBarClearButton
  - leboncoin/spark-web#packages/components/src/table/TableBulkBar.tsx:Table.BulkBarSelectAllButton
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: b77f4bbde543
---

# ToastTrigger

[← all components](../../README.md) · 74.8 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ToastTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["ToastTrigger"]{0.500, 1.000, 0.778, 0.563, 0.769, 0.646, 0.947, 0.635, 1.000, 0.667, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 2 | 50%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 78% |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 65% |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 67% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, asChild, title, description, timeout. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input defaults | API Design | 67% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
Component    text from prop
└─ children  text from prop  ·  slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **Component** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title ToastTrigger
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ToastTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    NormalCancelBtn +1 tied: [0.82, 0.10]
    ScrollingList.SkipButton: [0.58, 0.51]
    Table.BulkBarClearButton +1 tied: [0.38, 0.55]
    DisabledContextProvider: [0.20, 0.62]
    ClearPressResponder +2 tied: [0.13, 0.56]
    DirectionProvider +1 tied: [0.13, 0.37]
    SizeContextProvider: [0.11, 0.62]
    MotionWrapper: [0.08, 0.54]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.24 | 2 | [NormalCancelBtn](../ant-design-ant-design/antd-normalcancelbtn.md), [NormalOkBtn](../ant-design-ant-design/antd-normalokbtn.md) |
| 0.25 | 1 | [ScrollingList.SkipButton](spark-ui-components-scrollinglist-skipbutton.md) |
| 0.26 | 2 | [Table.BulkBarClearButton](spark-ui-components-table-bulkbarclearbutton.md), [Table.BulkBarSelectAllButton](spark-ui-components-table-bulkbarselectallbutton.md) |
| 0.27 | 1 | [DisabledContextProvider](../ant-design-ant-design/antd-disabledcontextprovider.md) |
| 0.28 | 3 | [ClearPressResponder](../adobe-react-spectrum/react-aria-interactions-clearpressresponder.md), [FormFieldProvider](spark-ui-components-formfieldprovider.md), [RadioGroupProvider](spark-ui-components-radiogroupprovider.md) |
| 0.28 | 2 | [DirectionProvider](../radix-ui-primitives/radix-ui-react-direction-directionprovider.md), [FocusScopeBranchProvider](../radix-ui-primitives/radix-ui-react-focus-scope-focusscopebranchprovider.md) |
| 0.28 | 1 | [SizeContextProvider](../ant-design-ant-design/antd-sizecontextprovider.md) |
| 0.28 | 1 | [MotionWrapper](../ant-design-ant-design/antd-motionwrapper.md) |
| 0.28 | 1 | [LocaleProvider](../ant-design-ant-design/antd-localeprovider.md) |
| 0.28 | 1 | [Input.Password](../ant-design-ant-design/antd-input-password.md) |
| 0.29 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.29 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.29 | 3 | [IdProvider](../tailwindlabs-headlessui/headlessui-react-idprovider.md), [PopoverProvider](spark-ui-components-popoverprovider.md), [PrimitiveNode](../rhodist-pilot-primitives/repo-ssr-testing-primitivenode.md) |
| 0.29 | 1 | [FloatingProvider](../tailwindlabs-headlessui/headlessui-react-floatingprovider.md) |
| 0.29 | 1 | [MainTreeProvider](../tailwindlabs-headlessui/headlessui-react-maintreeprovider.md) |
| 0.29 | 8 | [Combobox.LeadingIcon](spark-ui-components-combobox-leadingicon.md), [ComboboxGroupProvider](spark-ui-components-comboboxgroupprovider.md), [Dropdown.LeadingIcon](spark-ui-components-dropdown-leadingicon.md), [DropdownGroupProvider](spark-ui-components-dropdowngroupprovider.md), [Select.LeadingIcon](spark-ui-components-select-leadingicon.md), [SelectGroupProvider](spark-ui-components-selectgroupprovider.md) and 2 more |
| 0.29 | 1 | [PopoverGroup](../tailwindlabs-headlessui/headlessui-vue-popovergroup.md) |
| 0.29 | 1 | [ActionButton](../ant-design-ant-design/antd-actionbutton.md) |
| 0.29 | 1 | [SwitcherIconCom](../ant-design-ant-design/antd-switchericoncom.md) |
| 0.30 | 1 | [ForcePortalRoot](../tailwindlabs-headlessui/headlessui-react-forceportalroot.md) |
| 0.30 | 1 | [Menu.Submenu](spark-ui-components-menu-submenu.md) |
| 0.30 | 2 | [OpenClosedProvider](../tailwindlabs-headlessui/headlessui-react-openclosedprovider.md), [ResetOpenClosedProvider](../tailwindlabs-headlessui/headlessui-react-resetopenclosedprovider.md) |
| 0.31 | 1 | [EllipsisTooltip](../ant-design-ant-design/antd-ellipsistooltip.md) |
| 0.31 | 1 | [PressResponder](../adobe-react-spectrum/react-aria-interactions-pressresponder.md) |
| 0.31 | 1 | [Menu.Item](../ant-design-ant-design/antd-menu-item.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/toast/index.tsx`
- Read on 2026-12-02
- Fingerprint `b77f4bbde543`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
