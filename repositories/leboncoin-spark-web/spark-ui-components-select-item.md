---
component: leboncoin/spark-web#packages/components/src/select/SelectItem.tsx:Select.Item
name: Select.Item
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 81.3
dimensions:
  accessibility: null
  api-design: 0.9167
  code-quality: 1
  composition: 0.625
  dependencies: 0.6354
  documentation: 0.5625
  i18n: 1
  performance: 0.7436
  resilience: 0.5
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 10
failing:
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - peer-dependency-correctness
  - small-dependency-tree
  - style-overrides
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/select/SelectPlaceholder.tsx:Select.Placeholder
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxItem.tsx:Combobox.Item
  - leboncoin/spark-web#packages/components/src/dropdown/DropdownItem.tsx:Dropdown.Item
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxLabel.tsx:Combobox.Label
  - leboncoin/spark-web#packages/components/src/dropdown/DropdownLabel.tsx:Dropdown.Label
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 49aee80e85df
---

# Select.Item

[← all components](../../README.md) · 81.3 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Select.Item
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Select.Item"]{1.000, 0.917, 0.563, 0.700, 0.744, 1.000, 0.635, 1.000, 0.500, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 92% |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 3 of 5 | 74% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: disabled, value, children, ref. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
option       text from prop
└─ children  text from prop  ·  slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **option** — Responds to pointer input but not to the keyboard.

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
| [SelectDemoCustom](../huntabyte-bits-ui/docs-selectdemocustom.md) | 54.4 |
| [A11ySelect](spark-a11yselect.md) | 54.5 |
| [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-select-page-page.md) | 57.6 |
| [HomeSelect](../huntabyte-bits-ui/docs-homeselect.md) | 60.6 |
| [SelectViewportTest](../sveltejs-kit/tests-selectviewporttest.md) | 67.4 |
| [SelectTest](../sveltejs-kit/tests-selecttest.md) | 68.7 |
| [SelectMultiTest](../sveltejs-kit/tests-selectmultitest.md) | 69.5 |
| [ContextMenuIntegrationTest](../sveltejs-kit/tests-contextmenuintegrationtest.md) | 70.6 |
| [SelectValueChildrenMultiTest](../sveltejs-kit/tests-selectvaluechildrenmultitest.md) | 70.7 |
| [SelectValueChildTest](../sveltejs-kit/tests-selectvaluechildtest.md) | 70.7 |
| [SelectFieldsetDisabledTest](../sveltejs-kit/tests-selectfieldsetdisabledtest.md) | 70.8 |
| [SelectValueLabelPersistSingleTest](../sveltejs-kit/tests-selectvaluelabelpersistsingletest.md) | 71.7 |
| [SelectValueLabelPersistTest](../sveltejs-kit/tests-selectvaluelabelpersisttest.md) | 71.7 |
| [SelectScrollJumpTest](../sveltejs-kit/tests-selectscrolljumptest.md) | 72.6 |
| [SelectSettlingContentTest](../sveltejs-kit/tests-selectsettlingcontenttest.md) | 72.6 |
| [SelectScrollButtonsTest](../sveltejs-kit/tests-selectscrollbuttonstest.md) | 73.0 |
| [ParentOutroTest](../sveltejs-kit/tests-parentoutrotest.md) | 75.3 |
| [SelectChildTriggerTest](../sveltejs-kit/tests-selectchildtriggertest.md) | 76.0 |

## How it compares

```mermaid
quadrantChart
    title Select.Item
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Select.Item: [0.93, 0.50] radius: 8, color: #1a7f37
    Select.Placeholder: [0.82, 0.45]
    Combobox.Item +1 tied: [0.32, 0.16]
    Combobox.Label +1 tied: [0.18, 0.20]
    Dropdown.ItemText: [0.12, 0.10]
    Combobox.Empty: [0.11, 0.22]
    FileUpload.Trigger: [0.10, 0.53]
    AlertDialogProvider: [0.08, 0.37]
    Combobox.Group +2 tied: [0.08, 0.25]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.14 | 1 | [Select.Placeholder](spark-ui-components-select-placeholder.md) |
| 0.26 | 2 | [Combobox.Item](spark-ui-components-combobox-item.md), [Dropdown.Item](spark-ui-components-dropdown-item.md) |
| 0.29 | 2 | [Combobox.Label](spark-ui-components-combobox-label.md), [Dropdown.Label](spark-ui-components-dropdown-label.md) |
| 0.31 | 1 | [Dropdown.ItemText](spark-ui-components-dropdown-itemtext.md) |
| 0.31 | 1 | [Combobox.Empty](spark-ui-components-combobox-empty.md) |
| 0.32 | 1 | [FileUpload.Trigger](spark-ui-components-fileupload-trigger.md) |
| 0.32 | 1 | [AlertDialogProvider](spark-ui-components-alertdialogprovider.md) |
| 0.32 | 3 | [Combobox.Group](spark-ui-components-combobox-group.md), [Dropdown.Group](spark-ui-components-dropdown-group.md), [Select.Group](spark-ui-components-select-group.md) |
| 0.32 | 1 | [Combobox.ItemText](spark-ui-components-combobox-itemtext.md) |
| 0.32 | 1 | [Drawer.Body](spark-ui-components-drawer-body.md) |
| 0.33 | 1 | [Tabs.Trigger](spark-ui-components-tabs-trigger.md) |
| 0.33 | 2 | [AlertDialog.Body](spark-ui-components-alertdialog-body.md), [Dialog.Body](spark-ui-components-dialog-body.md) |
| 0.33 | 2 | [CloseProvider](../tailwindlabs-headlessui/headlessui-react-closeprovider.md), [DisabledProvider](../tailwindlabs-headlessui/headlessui-react-disabledprovider.md) |
| 0.33 | 2 | [ComboboxItemProvider](spark-ui-components-comboboxitemprovider.md), [DropdownItemProvider](spark-ui-components-dropdownitemprovider.md) |
| 0.33 | 1 | [Combobox.Disclosure](spark-ui-components-combobox-disclosure.md) |
| 0.33 | 1 | [TextareaGroup.ClearButton](spark-ui-components-textareagroup-clearbutton.md) |
| 0.33 | 2 | [FormField.Label](spark-ui-components-formfield-label.md), [Slider.Label](spark-ui-components-slider-label.md) |
| 0.34 | 1 | [Dropdown.Divider](spark-ui-components-dropdown-divider.md) |
| 0.34 | 1 | [Dropdown.Items](spark-ui-components-dropdown-items.md) |
| 0.34 | 5 | [AlertDialog.Footer](spark-ui-components-alertdialog-footer.md), [AlertDialog.Header](spark-ui-components-alertdialog-header.md), [Dialog.Footer](spark-ui-components-dialog-footer.md), [Dialog.Header](spark-ui-components-dialog-header.md), [Drawer.Header](spark-ui-components-drawer-header.md) |
| 0.34 | 2 | [Meter.Label](spark-ui-components-meter-label.md), [Progress.Label](spark-ui-components-progress-label.md) |
| 0.34 | 1 | [Accordion.ItemHeader](spark-ui-components-accordion-itemheader.md) |
| 0.34 | 2 | [Popover.Anchor](spark-ui-components-popover-anchor.md), [Popover.Trigger](spark-ui-components-popover-trigger.md) |
| 0.34 | 2 | [OpenClosedProvider](../tailwindlabs-headlessui/headlessui-react-openclosedprovider.md), [ResetOpenClosedProvider](../tailwindlabs-headlessui/headlessui-react-resetopenclosedprovider.md) |
| 0.34 | 1 | [Popover.Content](spark-ui-components-popover-content.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/select/SelectItem.tsx`
- Read on 2026-12-02
- Fingerprint `49aee80e85df`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
