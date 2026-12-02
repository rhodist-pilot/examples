---
component: leboncoin/spark-web#packages/components/src/combobox/ComboboxItem.tsx:Combobox.Item
name: Combobox.Item
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 76.52
dimensions:
  accessibility: null
  api-design: 0.8333
  code-quality: 0.9474
  composition: 1
  dependencies: 0.6354
  documentation: 0.5625
  i18n: 1
  performance: 0.3418
  resilience: 0
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - peer-dependency-correctness
  - small-bundle
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/dropdown/DropdownItem.tsx:Dropdown.Item
  - leboncoin/spark-web#packages/components/src/file-upload/FileUploadTrigger.tsx:FileUpload.Trigger
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxGroup.tsx:Combobox.Group
  - leboncoin/spark-web#packages/components/src/dropdown/DropdownGroup.tsx:Dropdown.Group
  - leboncoin/spark-web#packages/components/src/select/SelectGroup.tsx:Select.Group
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e427c1ed0441
---

# Combobox.Item

[← all components](../../README.md) · 76.5 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Combobox.Item
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Combobox.Item"]{1.000, 0.833, 0.563, 0.740, 0.342, 0.947, 0.635, 1.000, 0.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 34%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: disabled, value, children, className, ref. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 56378 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
ComboboxItemProvider
└─ ItemContent        text from prop
   └─ children        text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [ComboboxItemProvider](spark-ui-components-comboboxitemprovider.md) | `./ComboboxItemContext` | 75.8 |
| ItemContent | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Combobox](../huntabyte-bits-ui/docs-combobox.md) | 52.9 |
| [ComboboxDemo](../huntabyte-bits-ui/docs-comboboxdemo.md) | 53.9 |
| [ComboboxDemoAutoScrollDelay](../huntabyte-bits-ui/docs-comboboxdemoautoscrolldelay.md) | 53.9 |
| [A11yCombobox](spark-a11ycombobox.md) | 56.6 |
| [ComboboxWithinDialog](spark-comboboxwithindialog.md) | 63.1 |
| [ComboboxPageScrollTest](../sveltejs-kit/tests-comboboxpagescrolltest.md) | 66.0 |
| [ComboboxMultiTest](../sveltejs-kit/tests-comboboxmultitest.md) | 68.0 |
| [ComboboxTest](../sveltejs-kit/tests-comboboxtest.md) | 68.7 |
| [ComboboxFieldsetDisabledTest](../sveltejs-kit/tests-comboboxfieldsetdisabledtest.md) | 70.8 |
| [ComboboxTriggerInputTest](../sveltejs-kit/tests-comboboxtriggerinputtest.md) | 76.0 |

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [Dropdown.Item](spark-ui-components-dropdown-item.md) | identical |

## How it compares

```mermaid
quadrantChart
    title Combobox.Item
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Combobox.Item +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    FileUpload.Trigger: [0.82, 0.90]
    Combobox.Group +2 tied: [0.81, 0.57]
    FormField.Label +1 tied: [0.45, 0.90]
    Combobox.Disclosure: [0.32, 0.56]
    Select.Item: [0.12, 0.86]
    Slider.Thumb: [0.09, 0.64]
    Drawer.Body: [0.08, 0.61]
    CircularMeter.Label: [0.08, 0.41]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [Dropdown.Item](spark-ui-components-dropdown-item.md) |
| 0.19 | 1 | [FileUpload.Trigger](spark-ui-components-fileupload-trigger.md) |
| 0.19 | 3 | [Combobox.Group](spark-ui-components-combobox-group.md), [Dropdown.Group](spark-ui-components-dropdown-group.md), [Select.Group](spark-ui-components-select-group.md) |
| 0.23 | 2 | [FormField.Label](spark-ui-components-formfield-label.md), [Slider.Label](spark-ui-components-slider-label.md) |
| 0.24 | 1 | [Combobox.Disclosure](spark-ui-components-combobox-disclosure.md) |
| 0.26 | 1 | [Select.Item](spark-ui-components-select-item.md) |
| 0.26 | 1 | [Slider.Thumb](spark-ui-components-slider-thumb.md) |
| 0.26 | 1 | [Drawer.Body](spark-ui-components-drawer-body.md) |
| 0.26 | 1 | [CircularMeter.Label](spark-ui-components-circularmeter-label.md) |
| 0.27 | 2 | [Meter.Label](spark-ui-components-meter-label.md), [Progress.Label](spark-ui-components-progress-label.md) |
| 0.27 | 2 | [Popover.Anchor](spark-ui-components-popover-anchor.md), [Popover.Trigger](spark-ui-components-popover-trigger.md) |
| 0.27 | 2 | [AlertDialog.Body](spark-ui-components-alertdialog-body.md), [Dialog.Body](spark-ui-components-dialog-body.md) |
| 0.27 | 1 | [Popover.Content](spark-ui-components-popover-content.md) |
| 0.28 | 1 | [Combobox.Empty](spark-ui-components-combobox-empty.md) |
| 0.28 | 1 | [Combobox.Popover](spark-ui-components-combobox-popover.md) |
| 0.28 | 2 | [Dialog.CloseButton](spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](spark-ui-components-drawer-closebutton.md) |
| 0.28 | 1 | [Dropdown.Popover](spark-ui-components-dropdown-popover.md) |
| 0.28 | 1 | [Tabs.Trigger](spark-ui-components-tabs-trigger.md) |
| 0.28 | 1 | [Dropdown.Items](spark-ui-components-dropdown-items.md) |
| 0.28 | 1 | [Tabs.Content](spark-ui-components-tabs-content.md) |
| 0.28 | 5 | [AlertDialog.Footer](spark-ui-components-alertdialog-footer.md), [AlertDialog.Header](spark-ui-components-alertdialog-header.md), [Dialog.Footer](spark-ui-components-dialog-footer.md), [Dialog.Header](spark-ui-components-dialog-header.md), [Drawer.Header](spark-ui-components-drawer-header.md) |
| 0.28 | 2 | [Combobox.Label](spark-ui-components-combobox-label.md), [Dropdown.Label](spark-ui-components-dropdown-label.md) |
| 0.28 | 1 | [Select.Trigger](spark-ui-components-select-trigger.md) |
| 0.28 | 1 | [PressResponder](../adobe-react-spectrum/react-aria-interactions-pressresponder.md) |
| 0.28 | 1 | [Popover.CloseButton](spark-ui-components-popover-closebutton.md) |
| 0.28 | 1 | [FocusableProvider](../adobe-react-spectrum/react-aria-interactions-focusableprovider.md) |
| 0.29 | 1 | [NzSubmenuInlineChild](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsubmenuinlinechild.md) |
| 0.29 | 1 | [RadioInput](spark-ui-components-radioinput.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/combobox/ComboboxItem.tsx`
- Read on 2026-12-02
- Fingerprint `e427c1ed0441`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
