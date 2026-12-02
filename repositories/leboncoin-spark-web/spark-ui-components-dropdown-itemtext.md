---
component: leboncoin/spark-web#packages/components/src/dropdown/DropdownItemText.tsx:Dropdown.ItemText
name: Dropdown.ItemText
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 75.28
dimensions:
  accessibility: null
  api-design: 0.8333
  code-quality: 1
  composition: 0.625
  dependencies: 0.6354
  documentation: 0.5625
  i18n: 1
  performance: 0.363
  resilience: 0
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
  - small-bundle
  - small-dependency-tree
  - style-overrides
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxItemText.tsx:Combobox.ItemText
  - leboncoin/spark-web#packages/components/src/chip/ChipContent.tsx:Chip.Content
  - leboncoin/spark-web#packages/components/src/chip/ChipIcon.tsx:ChipIcon
  - leboncoin/spark-web#packages/components/src/segmented-gauge/SegmentedGaugeLabel.tsx:SegmentedGauge.Label
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxItemIndicator.tsx:Combobox.ItemIndicator
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 26ffaf6d414e
---

# Dropdown.ItemText

[← all components](../../README.md) · 75.3 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Dropdown.ItemText
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Dropdown.ItemText"]{1.000, 0.833, 0.563, 0.700, 0.363, 1.000, 0.635, 1.000, 0.000, 0.625, 1.000, 1.000}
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
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 36%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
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
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, ref. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 53065 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
span         text from prop
└─ children  text from prop  ·  slot: default
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [DropdownMultipleField](spark-dropdownmultiplefield.md) | 50.0 |

## How it compares

```mermaid
quadrantChart
    title Dropdown.ItemText
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Dropdown.ItemText: [0.93, 0.50] radius: 8, color: #1a7f37
    Combobox.ItemText: [0.82, 0.60]
    Chip.Content +1 tied: [0.58, 0.57]
    SegmentedGauge.Label: [0.40, 0.84]
    Combobox.ItemIndicator +1 tied: [0.23, 0.38]
    Divider.Content: [0.20, 0.89]
    FormFieldMessage: [0.13, 0.59]
    ProgressTracker.StepLabel: [0.09, 0.90]
    RadioGroup.Radio: [0.08, 0.64]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.12 | 1 | [Combobox.ItemText](spark-ui-components-combobox-itemtext.md) |
| 0.15 | 2 | [Chip.Content](spark-ui-components-chip-content.md), [ChipIcon](spark-ui-components-chipicon.md) |
| 0.18 | 1 | [SegmentedGauge.Label](spark-ui-components-segmentedgauge-label.md) |
| 0.21 | 2 | [Combobox.ItemIndicator](spark-ui-components-combobox-itemindicator.md), [Dropdown.ItemIndicator](spark-ui-components-dropdown-itemindicator.md) |
| 0.21 | 1 | [Divider.Content](spark-ui-components-divider-content.md) |
| 0.22 | 1 | [FormFieldMessage](spark-ui-components-formfieldmessage.md) |
| 0.23 | 1 | [ProgressTracker.StepLabel](spark-ui-components-progresstracker-steplabel.md) |
| 0.23 | 1 | [RadioGroup.Radio](spark-ui-components-radiogroup-radio.md) |
| 0.23 | 1 | [SegmentedControl.Indicator](spark-ui-components-segmentedcontrol-indicator.md) |
| 0.24 | 1 | [Checkbox](spark-ui-components-checkbox.md) |
| 0.24 | 1 | [Dropdown.Value](spark-ui-components-dropdown-value.md) |
| 0.25 | 1 | [CommandLabel](../huntabyte-bits-ui/bits-ui-commandlabel.md) |
| 0.25 | 1 | [Table.BulkBarSelectedCount](spark-ui-components-table-bulkbarselectedcount.md) |
| 0.26 | 2 | [Combobox.Label](spark-ui-components-combobox-label.md), [Dropdown.Label](spark-ui-components-dropdown-label.md) |
| 0.26 | 1 | [Select.Trigger](spark-ui-components-select-trigger.md) |
| 0.26 | 1 | [IconWrapper](../ant-design-ant-design/antd-iconwrapper.md) |
| 0.26 | 1 | [AlertDialogProvider](spark-ui-components-alertdialogprovider.md) |
| 0.27 | 1 | [Combobox.Empty](spark-ui-components-combobox-empty.md) |
| 0.27 | 2 | [Label](../radix-ui-primitives/radix-ui-react-label-label.md), [VisuallyHidden](../radix-ui-primitives/radix-ui-react-visually-hidden-visuallyhidden.md) |
| 0.27 | 1 | [A11YLabel](../leboncoin-spark-ios/spark-a11ylabel.md) |
| 0.27 | 1 | [DirectionProbe](../sveltejs-kit/tests-directionprobe.md) |
| 0.27 | 1 | [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) |
| 0.27 | 1 | [P](../tusen-ai-naive-ui/naive-ui-p.md) |
| 0.27 | 3 | [Combobox.Group](spark-ui-components-combobox-group.md), [Dropdown.Group](spark-ui-components-dropdown-group.md), [Select.Group](spark-ui-components-select-group.md) |
| 0.28 | 1 | [FileUpload.Trigger](spark-ui-components-fileupload-trigger.md) |
| 0.28 | 1 | [Blockquote](../tusen-ai-naive-ui/naive-ui-blockquote.md) |
| 0.28 | 1 | [Drawer.Body](spark-ui-components-drawer-body.md) |
| 0.28 | 1 | [FocusGuard](../mui-base-ui/base-ui-react-focusguard.md) |
| 0.28 | 1 | [Combobox.Popover](spark-ui-components-combobox-popover.md) |
| 0.28 | 2 | [FormField.Label](spark-ui-components-formfield-label.md), [Slider.Label](spark-ui-components-slider-label.md) |
| 0.28 | 1 | [Select.Placeholder](spark-ui-components-select-placeholder.md) |
| 0.28 | 1 | [NzHighlight](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzhighlight.md) |
| 0.28 | 1 | [WordCount](../tusen-ai-naive-ui/naive-ui-wordcount.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/dropdown/DropdownItemText.tsx`
- Read on 2026-12-02
- Fingerprint `26ffaf6d414e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
