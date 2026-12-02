---
component: leboncoin/spark-web#packages/components/src/checkbox/CheckboxInput.tsx:CheckboxInput
name: CheckboxInput
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 77.78
dimensions:
  accessibility: null
  api-design: 0.8125
  code-quality: 0.9474
  composition: 1
  dependencies: 0.6354
  documentation: 0.7875
  i18n: 0
  performance: 0.697
  resilience: 0.2
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-naming
  - null-tolerance
  - peer-dependency-correctness
  - small-dependency-tree
  - translatable-text
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/switch/SwitchInput.tsx:SwitchInput
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxItem.tsx:Combobox.Item
  - leboncoin/spark-web#packages/components/src/dropdown/DropdownItem.tsx:Dropdown.Item
  - mui/base-ui#menu/checkbox-item/MenuCheckboxItem.mjs:MenuCheckboxItem
  - leboncoin/spark-web#packages/components/src/file-upload/FileUploadTrigger.tsx:FileUpload.Trigger
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 786a2227a6f5
---

# CheckboxInput

[← all components](../../README.md) · 77.8 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title CheckboxInput
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["CheckboxInput"]{1.000, 0.813, 0.787, 0.800, 0.697, 0.947, 0.635, 0.000, 0.200, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 7 | 81% |
| Documentation | 0.10 | 70% | 6 of 7 | 79% |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 20%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Missing optional inputs | Resilience & Error Handling | 20% | Every optional input can be left out without breaking the component. | Add defensive access for the 8 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input naming | API Design | 50% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: icon (slot), indeterminateIcon (slot). |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
CheckboxPrimitive
└─ CheckboxIndicator
   └─ Icon            text from computed
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [CheckboxIndicator](spark-ui-components-checkboxindicator.md) | `./CheckboxIndicator` | 75.8 |
| CheckboxPrimitive | — | _not audited_ |
| [Icon](spark-ui-components-icon.md) | `../icon` | 79.0 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title CheckboxInput
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CheckboxInput: [0.93, 0.50] radius: 8, color: #1a7f37
    SwitchInput: [0.82, 0.68]
    Combobox.Item +1 tied: [0.47, 0.45]
    MenuCheckboxItem: [0.45, 0.10]
    FileUpload.Trigger: [0.36, 0.62]
    Combobox.Group +2 tied: [0.23, 0.49]
    Dropdown.Button: [0.09, 0.42]
    FormField.Label +1 tied: [0.08, 0.62]
    RadioInput: [0.08, 0.54]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 1 | [SwitchInput](spark-ui-components-switchinput.md) |
| 0.35 | 2 | [Combobox.Item](spark-ui-components-combobox-item.md), [Dropdown.Item](spark-ui-components-dropdown-item.md) |
| 0.35 | 1 | [MenuCheckboxItem](../mui-base-ui/base-ui-react-menucheckboxitem.md) |
| 0.35 | 1 | [FileUpload.Trigger](spark-ui-components-fileupload-trigger.md) |
| 0.36 | 3 | [Combobox.Group](spark-ui-components-combobox-group.md), [Dropdown.Group](spark-ui-components-dropdown-group.md), [Select.Group](spark-ui-components-select-group.md) |
| 0.37 | 1 | [Dropdown.Button](../ant-design-ant-design/antd-dropdown-button.md) |
| 0.37 | 2 | [FormField.Label](spark-ui-components-formfield-label.md), [Slider.Label](spark-ui-components-slider-label.md) |
| 0.37 | 1 | [RadioInput](spark-ui-components-radioinput.md) |
| 0.38 | 1 | [Tabs.Trigger](spark-ui-components-tabs-trigger.md) |
| 0.38 | 1 | [Tabs.Content](spark-ui-components-tabs-content.md) |
| 0.38 | 1 | [OverrideProvider](../ant-design-ant-design/antd-overrideprovider.md) |
| 0.39 | 1 | [Breadcrumb.Item](../ant-design-ant-design/antd-breadcrumb-item.md) |
| 0.39 | 1 | [AlertDialog](spark-ui-components-alertdialog.md) |
| 0.39 | 1 | [NzSubmenuInlineChild](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsubmenuinlinechild.md) |
| 0.39 | 1 | [InputField](spark-inputfield.md) |
| 0.39 | 1 | [Card](../leboncoin-spark-android/spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-card.md) |
| 0.40 | 1 | [Tabs](../ant-design-ant-design/antd-tabs.md) |
| 0.40 | 1 | [Popover.CloseButton](spark-ui-components-popover-closebutton.md) |
| 0.40 | 1 | [ToggleGroup](spark-ui-components-togglegroup.md) |
| 0.40 | 1 | [IconToggleButton](../leboncoin-spark-android/spark-icontogglebutton.md) |
| 0.40 | 1 | [LinkBox.Raised](spark-ui-components-linkbox-raised.md) |
| 0.40 | 1 | [FormItemInput](../ant-design-ant-design/antd-formiteminput.md) |
| 0.40 | 2 | [AlertDialog.Body](spark-ui-components-alertdialog-body.md), [Dialog.Body](spark-ui-components-dialog-body.md) |
| 0.40 | 1 | [CollapsePanel](../ant-design-ant-design/antd-collapsepanel.md) |
| 0.40 | 1 | [SparkTextField](../leboncoin-spark-ios/sparkcomponenttextinput-sparktextfield.md) |
| 0.40 | 1 | [Menu.Item](../ant-design-ant-design/antd-menu-item.md) |
| 0.40 | 1 | [Popover](spark-ui-components-packages-components-src-tabs-tabspopoverabstraction-popover.md) |
| 0.40 | 1 | [RadioIndicator](spark-ui-components-radioindicator.md) |
| 0.40 | 1 | [Drawer.Body](spark-ui-components-drawer-body.md) |
| 0.41 | 1 | [Breadcrumb.Link](spark-ui-components-breadcrumb-link.md) |
| 0.41 | 1 | [PurePanel](../ant-design-ant-design/antd-components-popover-purepanel-purepanel.md) |
| 0.41 | 2 | [Stepper.DecrementButton](spark-ui-components-stepper-decrementbutton.md), [Stepper.IncrementButton](spark-ui-components-stepper-incrementbutton.md) |
| 0.41 | 1 | [DropdownField](spark-dropdownfield.md) |
| 0.41 | 1 | [BackTop](../ant-design-ant-design/antd-components-float-button-backtop-backtop.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/checkbox/CheckboxInput.tsx`
- Read on 2026-12-02
- Fingerprint `786a2227a6f5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
