---
component: leboncoin/spark-web#packages/components/src/switch/SwitchInput.tsx:SwitchInput
name: SwitchInput
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 83.87
dimensions:
  accessibility: 1
  api-design: 0.6698
  code-quality: 0.9474
  composition: 1
  dependencies: 0.6354
  documentation: 0.8125
  i18n: 0.6667
  performance: 0.697
  resilience: 0.4545
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-naming
  - null-tolerance
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/checkbox/CheckboxInput.tsx:CheckboxInput
  - mui/base-ui#menu/checkbox-item/MenuCheckboxItem.mjs:MenuCheckboxItem
  - ant-design/ant-design#components/form/FormItemLabel.tsx:FormItemLabel
  - leboncoin/spark-web#e2e/components/form/fields/DropdownField.tsx:DropdownField
  - leboncoin/spark-web#e2e/components/form/fields/InputField.tsx:InputField
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 48ec9c8b8aab
---

# SwitchInput

[← all components](../../README.md) · 83.9 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SwitchInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SwitchInput"]{1.000, 1.000, 0.670, 0.813, 0.800, 0.697, 0.947, 0.635, 0.667, 0.455, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 7 | 67%, below threshold |
| Documentation | 0.10 | 70% | 6 of 7 | 81% |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 67% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 45%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 13% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Input naming | API Design | 33% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: checkedIcon (slot), uncheckedIcon (slot). |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Missing optional inputs | Resilience & Error Handling | 45% | Every optional input can be left out without breaking the component. | Add defensive access for the 6 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 4 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
BaseSwitch.Root         aria-required="(dynamic)"  ·  aria-invalid="(dynamic)"  ·  aria-describedby="(dynamic)"
└─ span
   └─ BaseSwitch.Thumb  text from computed
      ├─ Slot           text from prop  ·  when isChecked is true and checkedIcon is true
      └─ Slot           text from prop  ·  when isChecked is false and uncheckedIcon is true
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| BaseSwitch.Root | `@base-ui/react/switch` | _not audited_ |
| BaseSwitch.Thumb | `@base-ui/react/switch` | _not audited_ |
| [Slot](spark-ui-components-slot.md) | `../slot` | 77.4 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title SwitchInput
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SwitchInput: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxInput: [0.82, 0.43]
    MenuCheckboxItem: [0.23, 0.27]
    FormItemLabel: [0.20, 0.39]
    DropdownField: [0.18, 0.10]
    InputField: [0.14, 0.11]
    OverrideProvider: [0.10, 0.36]
    Card: [0.08, 0.59]
    Drawer · spark-ui/components: [0.08, 0.46]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 1 | [CheckboxInput](spark-ui-components-checkboxinput.md) |
| 0.42 | 1 | [MenuCheckboxItem](../mui-base-ui/base-ui-react-menucheckboxitem.md) |
| 0.42 | 1 | [FormItemLabel](../ant-design-ant-design/antd-formitemlabel.md) |
| 0.43 | 1 | [DropdownField](spark-dropdownfield.md) |
| 0.43 | 1 | [InputField](spark-inputfield.md) |
| 0.44 | 1 | [OverrideProvider](../ant-design-ant-design/antd-overrideprovider.md) |
| 0.44 | 1 | [Card](../leboncoin-spark-android/spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-card.md) |
| 0.44 | 1 | [Drawer · @spark-ui/components](spark-ui-components-drawer.md) |
| 0.44 | 1 | [ScrollNumber](../ant-design-ant-design/antd-scrollnumber.md) |
| 0.45 | 1 | [IconToggleButton](../leboncoin-spark-android/spark-icontogglebutton.md) |
| 0.45 | 1 | [Dialog](spark-ui-components-dialog.md) |
| 0.45 | 1 | [LinkBox.Raised](spark-ui-components-linkbox-raised.md) |
| 0.45 | 1 | [Menu.Item](../ant-design-ant-design/antd-menu-item.md) |
| 0.45 | 1 | [NzSubmenuInlineChild](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsubmenuinlinechild.md) |
| 0.45 | 1 | [FormItemInput](../ant-design-ant-design/antd-formiteminput.md) |
| 0.45 | 1 | [Menu.Submenu](spark-ui-components-menu-submenu.md) |
| 0.45 | 1 | [Cell](../ant-design-ant-design/antd-cell.md) |
| 0.45 | 2 | [RadioLabel](spark-ui-components-radiolabel.md), [SwitchLabel](spark-ui-components-switchlabel.md) |
| 0.45 | 1 | [Drawer · antd](../ant-design-ant-design/antd-drawer.md) |
| 0.45 | 1 | [PurePanel](../ant-design-ant-design/antd-components-popover-purepanel-purepanel.md) |
| 0.45 | 1 | [ForcePortalRoot](../tailwindlabs-headlessui/headlessui-react-forceportalroot.md) |
| 0.45 | 2 | [OpenClosedProvider](../tailwindlabs-headlessui/headlessui-react-openclosedprovider.md), [ResetOpenClosedProvider](../tailwindlabs-headlessui/headlessui-react-resetopenclosedprovider.md) |
| 0.46 | 1 | [Text](../tusen-ai-naive-ui/naive-ui-text.md) |
| 0.46 | 1 | [Menu.SubMenu](../ant-design-ant-design/antd-menu-submenu.md) |
| 0.46 | 1 | [LocaleProvider](../ant-design-ant-design/antd-localeprovider.md) |
| 0.46 | 1 | [ToastProvider](spark-ui-components-toastprovider.md) |
| 0.46 | 1 | [DisabledContextProvider](../ant-design-ant-design/antd-disabledcontextprovider.md) |
| 0.46 | 1 | [Tabs.Trigger](spark-ui-components-tabs-trigger.md) |
| 0.46 | 1 | [NzTreeNodeBuiltinCheckbox](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodebuiltincheckbox.md) |
| 0.46 | 1 | [Tabs](../ant-design-ant-design/antd-tabs.md) |
| 0.46 | 1 | [SelectProvider](spark-ui-components-selectprovider.md) |
| 0.46 | 1 | [Button.Group](../ant-design-ant-design/antd-button-group.md) |
| 0.46 | 1 | [Avatar.Action](spark-ui-components-avatar-action.md) |
| 0.46 | 2 | [FilledIconToggleButton](../leboncoin-spark-android/spark-filledicontogglebutton.md), [FilledTonalIconToggleButton](../leboncoin-spark-android/spark-filledtonalicontogglebutton.md) |
| 0.46 | 1 | [CollapsePanel](../ant-design-ant-design/antd-collapsepanel.md) |
| 0.46 | 1 | [FocusableProvider](../adobe-react-spectrum/react-aria-interactions-focusableprovider.md) |
| 0.46 | 1 | [PressResponder](../adobe-react-spectrum/react-aria-interactions-pressresponder.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/switch/SwitchInput.tsx`
- Read on 2026-12-02
- Fingerprint `48ec9c8b8aab`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
