---
component: leboncoin/spark-web#packages/components/src/select/SelectValue.tsx:Select.Value
name: Select.Value
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 74.97
dimensions:
  accessibility: 0.6667
  api-design: 0.8333
  code-quality: 1
  composition: 1
  dependencies: 0.6354
  documentation: 0.625
  i18n: 0
  performance: 0.6747
  resilience: 0.25
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - peer-dependency-correctness
  - semantic-elements
  - small-dependency-tree
  - translatable-text
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/dropdown/DropdownValue.tsx:Dropdown.Value
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxItemIndicator.tsx:Combobox.ItemIndicator
  - leboncoin/spark-web#packages/components/src/dropdown/DropdownItemIndicator.tsx:Dropdown.ItemIndicator
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxItemText.tsx:Combobox.ItemText
  - leboncoin/spark-web#packages/components/src/select/SelectTrigger.tsx:Select.Trigger
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 7cdc6681c040
---

# Select.Value

[← all components](../../README.md) · 75.0 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Select.Value
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Select.Value"]{0.667, 1.000, 0.833, 0.625, 0.700, 0.675, 1.000, 0.635, 0.000, 0.250, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 3 | 67%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 5 of 7 | 63%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 67% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 25%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input documentation | Documentation | 25% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, className, ref. |
| Missing optional inputs | Resilience & Error Handling | 25% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
span     role="presentation"
└─ span  text from computed
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [SelectDemoCustomValue](../huntabyte-bits-ui/docs-selectdemocustomvalue.md) | 53.9 |
| [SelectDemo](../huntabyte-bits-ui/docs-selectdemo.md) | 53.9 |
| [SelectDemoAutoScrollDelay](../huntabyte-bits-ui/docs-selectdemoautoscrolldelay.md) | 53.9 |
| [SelectDemoMultiple](../huntabyte-bits-ui/docs-selectdemomultiple.md) | 53.9 |
| [SelectDemoTransition](../huntabyte-bits-ui/docs-selectdemotransition.md) | 53.9 |
| [SelectDemoCustom](../huntabyte-bits-ui/docs-selectdemocustom.md) | 54.4 |
| [A11ySelect](spark-a11yselect.md) | 54.5 |
| [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-select-page-page.md) | 57.6 |
| [SelectValueChildrenMultiTest](../sveltejs-kit/tests-selectvaluechildrenmultitest.md) | 70.7 |
| [SelectValueChildTest](../sveltejs-kit/tests-selectvaluechildtest.md) | 70.7 |
| [SelectValueLabelPersistSingleTest](../sveltejs-kit/tests-selectvaluelabelpersistsingletest.md) | 71.7 |
| [SelectValueLabelPersistTest](../sveltejs-kit/tests-selectvaluelabelpersisttest.md) | 71.7 |

## How it compares

```mermaid
quadrantChart
    title Select.Value
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Select.Value: [0.93, 0.50] radius: 8, color: #1a7f37
    Dropdown.Value: [0.82, 0.57]
    Combobox.ItemIndicator +1 tied: [0.61, 0.24]
    Combobox.ItemText: [0.27, 0.82]
    Select.Trigger: [0.25, 0.87]
    Breadcrumb.Separator: [0.22, 0.90]
    Combobox.Empty: [0.13, 0.82]
    Dropdown.ItemText: [0.09, 0.55]
    Combobox.Label +1 tied: [0.08, 0.78]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [Dropdown.Value](spark-ui-components-dropdown-value.md) |
| 0.25 | 2 | [Combobox.ItemIndicator](spark-ui-components-combobox-itemindicator.md), [Dropdown.ItemIndicator](spark-ui-components-dropdown-itemindicator.md) |
| 0.29 | 1 | [Combobox.ItemText](spark-ui-components-combobox-itemtext.md) |
| 0.29 | 1 | [Select.Trigger](spark-ui-components-select-trigger.md) |
| 0.30 | 1 | [Breadcrumb.Separator](spark-ui-components-breadcrumb-separator.md) |
| 0.31 | 1 | [Combobox.Empty](spark-ui-components-combobox-empty.md) |
| 0.31 | 1 | [Dropdown.ItemText](spark-ui-components-dropdown-itemtext.md) |
| 0.31 | 2 | [Combobox.Label](spark-ui-components-combobox-label.md), [Dropdown.Label](spark-ui-components-dropdown-label.md) |
| 0.31 | 3 | [Combobox.Group](spark-ui-components-combobox-group.md), [Dropdown.Group](spark-ui-components-dropdown-group.md), [Select.Group](spark-ui-components-select-group.md) |
| 0.32 | 1 | [FileUpload.Trigger](spark-ui-components-fileupload-trigger.md) |
| 0.32 | 1 | [Drawer.Body](spark-ui-components-drawer-body.md) |
| 0.32 | 1 | [FilterDropdownMenuWrapper](../ant-design-ant-design/antd-filterdropdownmenuwrapper.md) |
| 0.32 | 1 | [Label.RequiredIndicator](spark-ui-components-label-requiredindicator.md) |
| 0.33 | 1 | [IconWrapper](../ant-design-ant-design/antd-iconwrapper.md) |
| 0.33 | 1 | [SegmentedGauge.Label](spark-ui-components-segmentedgauge-label.md) |
| 0.33 | 1 | [RadioGroup.Radio](spark-ui-components-radiogroup-radio.md) |
| 0.33 | 1 | [FileUpload.PreviewImage](spark-ui-components-fileupload-previewimage.md) |
| 0.33 | 1 | [Table.BulkBarSelectedCount](spark-ui-components-table-bulkbarselectedcount.md) |
| 0.33 | 2 | [AlertDialog.Body](spark-ui-components-alertdialog-body.md), [Dialog.Body](spark-ui-components-dialog-body.md) |
| 0.33 | 1 | [Checkbox](spark-ui-components-checkbox.md) |
| 0.33 | 1 | [Divider.Content](spark-ui-components-divider-content.md) |
| 0.33 | 1 | [Dropdown.Items](spark-ui-components-dropdown-items.md) |
| 0.33 | 1 | [InternalBackdrop](../mui-base-ui/base-ui-react-internalbackdrop.md) |
| 0.33 | 5 | [AlertDialog.Footer](spark-ui-components-alertdialog-footer.md), [AlertDialog.Header](spark-ui-components-alertdialog-header.md), [Dialog.Footer](spark-ui-components-dialog-footer.md), [Dialog.Header](spark-ui-components-dialog-header.md), [Drawer.Header](spark-ui-components-drawer-header.md) |
| 0.33 | 1 | [FormFieldMessage](spark-ui-components-formfieldmessage.md) |
| 0.34 | 1 | [SectionHeadline](../leboncoin-spark-android/spark-sectionheadline.md) |
| 0.34 | 1 | [SegmentedControl.Indicator](spark-ui-components-segmentedcontrol-indicator.md) |
| 0.34 | 2 | [FormField.Label](spark-ui-components-formfield-label.md), [Slider.Label](spark-ui-components-slider-label.md) |
| 0.34 | 1 | [Popover.Header](spark-ui-components-popover-header.md) |
| 0.34 | 1 | [TextareaGroup.ClearButton](spark-ui-components-textareagroup-clearbutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/select/SelectValue.tsx`
- Read on 2026-12-02
- Fingerprint `7cdc6681c040`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
