---
component: leboncoin/spark-web#packages/components/src/form-field/FormFieldLabel.tsx:FormField.Label
name: FormField.Label
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 82.03
dimensions:
  accessibility: null
  api-design: 0.75
  code-quality: 1
  composition: 1
  dependencies: 0.6354
  documentation: 0.6875
  i18n: 1
  performance: 0.7292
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
  - input-naming
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/slider/SliderLabel.tsx:Slider.Label
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxGroup.tsx:Combobox.Group
  - leboncoin/spark-web#packages/components/src/dropdown/DropdownGroup.tsx:Dropdown.Group
  - leboncoin/spark-web#packages/components/src/select/SelectGroup.tsx:Select.Group
  - leboncoin/spark-web#packages/components/src/file-upload/FileUploadTrigger.tsx:FileUpload.Trigger
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e4bf2f32616b
---

# FormField.Label

[← all components](../../README.md) · 82.0 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title FormField.Label
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["FormField.Label"]{1.000, 0.750, 0.688, 0.700, 0.729, 1.000, 0.635, 1.000, 0.500, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 75% |
| Documentation | 0.10 | 70% | 5 of 7 | 69%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 3 of 5 | 73% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Input documentation | Documentation | 50% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref. |
| Input naming | API Design | 50% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: requiredIndicator (slot). |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 4 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
Label
└─ Fragment
   └─ Slottable    text from prop
      └─ children  text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Label](spark-ui-components-label.md) | `../label` | 76.8 |
| Slottable | `../slot` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [DropdownField](spark-dropdownfield.md) | 50.0 |
| [DropdownMultipleField](spark-dropdownmultiplefield.md) | 50.0 |
| [InputField](spark-inputfield.md) | 50.7 |
| [A11yRadioGroup](spark-a11yradiogroup.md) | 54.3 |
| [A11yFormField](spark-a11yformfield.md) | 54.7 |
| [A11yDialog](spark-a11ydialog.md) | 55.0 |
| [A11yInputOTP](spark-a11yinputotp.md) | 59.8 |
| [ComboboxWithinDialog](spark-comboboxwithindialog.md) | 63.1 |
| [DropdownWithinDialog](spark-dropdownwithindialog.md) | 63.1 |
| [DropdownWithAdjacentButtons](spark-dropdownwithadjacentbuttons.md) | 63.8 |

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [Slider.Label](spark-ui-components-slider-label.md) | identical |

## How it compares

```mermaid
quadrantChart
    title FormField.Label
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FormField.Label +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    Combobox.Group +2 tied: [0.82, 0.35]
    FileUpload.Trigger: [0.63, 0.49]
    Popover.Anchor +1 tied: [0.25, 0.35]
    Popover.Content: [0.21, 0.42]
    Meter.Label +1 tied: [0.19, 0.29]
    Combobox.Popover: [0.14, 0.31]
    Slider.Thumb: [0.13, 0.38]
    FocusableProvider: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [Slider.Label](spark-ui-components-slider-label.md) |
| 0.09 | 3 | [Combobox.Group](spark-ui-components-combobox-group.md), [Dropdown.Group](spark-ui-components-dropdown-group.md), [Select.Group](spark-ui-components-select-group.md) |
| 0.12 | 1 | [FileUpload.Trigger](spark-ui-components-fileupload-trigger.md) |
| 0.16 | 2 | [Popover.Anchor](spark-ui-components-popover-anchor.md), [Popover.Trigger](spark-ui-components-popover-trigger.md) |
| 0.17 | 1 | [Popover.Content](spark-ui-components-popover-content.md) |
| 0.17 | 2 | [Meter.Label](spark-ui-components-meter-label.md), [Progress.Label](spark-ui-components-progress-label.md) |
| 0.18 | 1 | [Combobox.Popover](spark-ui-components-combobox-popover.md) |
| 0.18 | 1 | [Slider.Thumb](spark-ui-components-slider-thumb.md) |
| 0.18 | 1 | [FocusableProvider](../adobe-react-spectrum/react-aria-interactions-focusableprovider.md) |
| 0.18 | 1 | [PressResponder](../adobe-react-spectrum/react-aria-interactions-pressresponder.md) |
| 0.19 | 1 | [CircularMeter.Label](spark-ui-components-circularmeter-label.md) |
| 0.19 | 1 | [Menu.Submenu](spark-ui-components-menu-submenu.md) |
| 0.20 | 1 | [AlertDialogProvider](spark-ui-components-alertdialogprovider.md) |
| 0.20 | 1 | [ToastProvider](spark-ui-components-toastprovider.md) |
| 0.21 | 2 | [Dialog.CloseButton](spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](spark-ui-components-drawer-closebutton.md) |
| 0.21 | 1 | [Accordion.ItemTrigger](spark-ui-components-accordion-itemtrigger.md) |
| 0.21 | 1 | [Popover.CloseButton](spark-ui-components-popover-closebutton.md) |
| 0.21 | 1 | [Dropdown.Popover](spark-ui-components-dropdown-popover.md) |
| 0.21 | 1 | [Drawer.Body](spark-ui-components-drawer-body.md) |
| 0.21 | 1 | [InputAddon](spark-ui-components-inputaddon.md) |
| 0.22 | 15 | [AlertDialog.Overlay](spark-ui-components-alertdialog-overlay.md), [AlertDialog.Title](spark-ui-components-alertdialog-title.md), [Chip.LeadingIcon](spark-ui-components-chip-leadingicon.md), [Chip.TrailingIcon](spark-ui-components-chip-trailingicon.md), [Dialog.Overlay](spark-ui-components-dialog-overlay.md), [Dialog.Title](spark-ui-components-dialog-title.md) and 9 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 15. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/form-field/FormFieldLabel.tsx`
- Read on 2026-12-02
- Fingerprint `e4bf2f32616b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
