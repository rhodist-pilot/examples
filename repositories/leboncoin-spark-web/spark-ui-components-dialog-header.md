---
component: leboncoin/spark-web#packages/components/src/dialog/DialogHeader.tsx:Dialog.Header
name: Dialog.Header
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 78.73
dimensions:
  accessibility: null
  api-design: 0.8333
  code-quality: 1
  composition: 1
  dependencies: 0.6354
  documentation: 0.5625
  i18n: 1
  performance: 0.7385
  resilience: 0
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
  - null-tolerance
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/alert-dialog/AlertDialogFooter.tsx:AlertDialog.Footer
  - leboncoin/spark-web#packages/components/src/alert-dialog/AlertDialogHeader.tsx:AlertDialog.Header
  - leboncoin/spark-web#packages/components/src/dialog/DialogFooter.tsx:Dialog.Footer
  - leboncoin/spark-web#packages/components/src/drawer/DrawerHeader.tsx:Drawer.Header
  - leboncoin/spark-web#packages/components/src/popover/PopoverHeader.tsx:Popover.Header
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 514b4446f05e
---

# Dialog.Header

[← all components](../../README.md) · 78.7 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Dialog.Header
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Dialog.Header"]{1.000, 0.833, 0.563, 0.700, 0.739, 1.000, 0.635, 1.000, 0.000, 1.000, 1.000, 1.000}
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
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 3 of 5 | 74% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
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
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, className, ref. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
header       text from prop
└─ children  text from prop  ·  slot: default
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [A11yDialog](spark-a11ydialog.md) | 55.0 |
| [DialogForm](spark-dialogform.md) | 62.7 |
| [ComboboxWithinDialog](spark-comboboxwithindialog.md) | 63.1 |
| [DropdownWithinDialog](spark-dropdownwithindialog.md) | 63.1 |

## Measures the same as

Rhodist measured this component as identical to 4 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [AlertDialog.Footer](spark-ui-components-alertdialog-footer.md) | identical |
| [AlertDialog.Header](spark-ui-components-alertdialog-header.md) | identical |
| [Dialog.Footer](spark-ui-components-dialog-footer.md) | identical |
| [Drawer.Header](spark-ui-components-drawer-header.md) | identical |

## How it compares

```mermaid
quadrantChart
    title Dialog.Header
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Dialog.Header +4 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    Popover.Header: [0.82, 0.50]
    Card.Type: [0.19, 0.90]
    Combobox.Group +2 tied: [0.18, 0.44]
    FileUpload.Trigger: [0.17, 0.64]
    Drawer.Body: [0.17, 0.47]
    Drawer.Footer: [0.15, 0.41]
    Combobox.Empty: [0.11, 0.43]
    AlertDialog.Body +1 tied: [0.08, 0.55]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 4 | [AlertDialog.Footer](spark-ui-components-alertdialog-footer.md), [AlertDialog.Header](spark-ui-components-alertdialog-header.md), [Dialog.Footer](spark-ui-components-dialog-footer.md), [Drawer.Header](spark-ui-components-drawer-header.md) |
| 0.07 | 1 | [Popover.Header](spark-ui-components-popover-header.md) |
| 0.21 | 1 | [Card.Type](spark-ui-components-card-type.md) |
| 0.21 | 3 | [Combobox.Group](spark-ui-components-combobox-group.md), [Dropdown.Group](spark-ui-components-dropdown-group.md), [Select.Group](spark-ui-components-select-group.md) |
| 0.21 | 1 | [FileUpload.Trigger](spark-ui-components-fileupload-trigger.md) |
| 0.21 | 1 | [Drawer.Body](spark-ui-components-drawer-body.md) |
| 0.22 | 1 | [Drawer.Footer](spark-ui-components-drawer-footer.md) |
| 0.23 | 1 | [Combobox.Empty](spark-ui-components-combobox-empty.md) |
| 0.23 | 2 | [AlertDialog.Body](spark-ui-components-alertdialog-body.md), [Dialog.Body](spark-ui-components-dialog-body.md) |
| 0.23 | 2 | [FormField.Label](spark-ui-components-formfield-label.md), [Slider.Label](spark-ui-components-slider-label.md) |
| 0.24 | 1 | [Dropdown.Items](spark-ui-components-dropdown-items.md) |
| 0.25 | 1 | [FileUpload.PreviewImage](spark-ui-components-fileupload-previewimage.md) |
| 0.25 | 2 | [Combobox.Label](spark-ui-components-combobox-label.md), [Dropdown.Label](spark-ui-components-dropdown-label.md) |
| 0.26 | 1 | [PageHeader](../huntabyte-bits-ui/docs-pageheader.md) |
| 0.27 | 1 | [CircularMeter.Label](spark-ui-components-circularmeter-label.md) |
| 0.27 | 1 | [Slider.Thumb](spark-ui-components-slider-thumb.md) |
| 0.27 | 2 | [Popover.Anchor](spark-ui-components-popover-anchor.md), [Popover.Trigger](spark-ui-components-popover-trigger.md) |
| 0.27 | 2 | [Meter.Label](spark-ui-components-meter-label.md), [Progress.Label](spark-ui-components-progress-label.md) |
| 0.27 | 1 | [Popover.Content](spark-ui-components-popover-content.md) |
| 0.28 | 1 | [SegmentedGauge.Track](spark-ui-components-segmentedgauge-track.md) |
| 0.28 | 1 | [Combobox.Popover](spark-ui-components-combobox-popover.md) |
| 0.28 | 1 | [Combobox.ItemText](spark-ui-components-combobox-itemtext.md) |
| 0.28 | 2 | [Combobox.Item](spark-ui-components-combobox-item.md), [Dropdown.Item](spark-ui-components-dropdown-item.md) |
| 0.28 | 1 | [Combobox.Trigger](spark-ui-components-combobox-trigger.md) |
| 0.28 | 1 | [Select.Trigger](spark-ui-components-select-trigger.md) |
| 0.28 | 1 | [PressResponder](../adobe-react-spectrum/react-aria-interactions-pressresponder.md) |
| 0.28 | 1 | [FocusableProvider](../adobe-react-spectrum/react-aria-interactions-focusableprovider.md) |
| 0.28 | 1 | [Dropdown.Divider](spark-ui-components-dropdown-divider.md) |
| 0.29 | 1 | [Divider.Content](spark-ui-components-divider-content.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/dialog/DialogHeader.tsx`
- Read on 2026-12-02
- Fingerprint `514b4446f05e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
