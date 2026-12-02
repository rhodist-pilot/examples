---
component: leboncoin/spark-web#packages/components/src/chip/ChipIcon.tsx:ChipIcon
name: ChipIcon
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 76.58
dimensions:
  accessibility: null
  api-design: 0.8333
  code-quality: 1
  composition: 0.375
  dependencies: 0.6354
  documentation: 0.5625
  i18n: 1
  performance: 0.7385
  resilience: 0
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - peer-dependency-correctness
  - small-dependency-tree
  - style-overrides
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/chip/ChipContent.tsx:Chip.Content
  - leboncoin/spark-web#packages/components/src/segmented-gauge/SegmentedGaugeLabel.tsx:SegmentedGauge.Label
  - leboncoin/spark-web#packages/components/src/dropdown/DropdownItemText.tsx:Dropdown.ItemText
  - leboncoin/spark-web#packages/components/src/radio-group/Radio.tsx:RadioGroup.Radio
  - leboncoin/spark-web#packages/components/src/checkbox/Checkbox.tsx:Checkbox
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 0422b33f002a
---

# ChipIcon

[← all components](../../README.md) · 76.6 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ChipIcon
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ChipIcon"]{1.000, 0.833, 0.563, 0.700, 0.739, 1.000, 0.635, 1.000, 0.000, 0.375, 1.000, 1.000}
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
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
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
span         text from prop
└─ children  text from prop  ·  slot: default
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Chip.LeadingIcon](spark-ui-components-chip-leadingicon.md) | 76.8 |
| [Chip.TrailingIcon](spark-ui-components-chip-trailingicon.md) | 76.8 |

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [Chip.Content](spark-ui-components-chip-content.md) | identical |

## How it compares

```mermaid
quadrantChart
    title ChipIcon
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ChipIcon +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    SegmentedGauge.Label: [0.82, 0.90]
    Dropdown.ItemText: [0.61, 0.39]
    RadioGroup.Radio: [0.48, 0.61]
    Checkbox: [0.37, 0.40]
    FormFieldMessage: [0.34, 0.52]
    SegmentedControl.Indicator: [0.20, 0.77]
    Combobox.ItemText: [0.15, 0.55]
    Label +1 tied: [0.08, 0.44]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [Chip.Content](spark-ui-components-chip-content.md) |
| 0.13 | 1 | [SegmentedGauge.Label](spark-ui-components-segmentedgauge-label.md) |
| 0.15 | 1 | [Dropdown.ItemText](spark-ui-components-dropdown-itemtext.md) |
| 0.17 | 1 | [RadioGroup.Radio](spark-ui-components-radiogroup-radio.md) |
| 0.18 | 1 | [Checkbox](spark-ui-components-checkbox.md) |
| 0.19 | 1 | [FormFieldMessage](spark-ui-components-formfieldmessage.md) |
| 0.20 | 1 | [SegmentedControl.Indicator](spark-ui-components-segmentedcontrol-indicator.md) |
| 0.21 | 1 | [Combobox.ItemText](spark-ui-components-combobox-itemtext.md) |
| 0.22 | 2 | [Label](../radix-ui-primitives/radix-ui-react-label-label.md), [VisuallyHidden](../radix-ui-primitives/radix-ui-react-visually-hidden-visuallyhidden.md) |
| 0.22 | 1 | [A11YLabel](../leboncoin-spark-ios/spark-a11ylabel.md) |
| 0.22 | 1 | [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) |
| 0.23 | 1 | [Divider.Content](spark-ui-components-divider-content.md) |
| 0.23 | 1 | [FocusGuard](../mui-base-ui/base-ui-react-focusguard.md) |
| 0.23 | 1 | [DirectionProbe](../sveltejs-kit/tests-directionprobe.md) |
| 0.24 | 1 | [CommandLabel](../huntabyte-bits-ui/bits-ui-commandlabel.md) |
| 0.24 | 2 | [Popover.Anchor](spark-ui-components-popover-anchor.md), [Popover.Trigger](spark-ui-components-popover-trigger.md) |
| 0.24 | 1 | [ProgressTracker.StepLabel](spark-ui-components-progresstracker-steplabel.md) |
| 0.24 | 1 | [Popover.Content](spark-ui-components-popover-content.md) |
| 0.25 | 1 | [SegmentedGauge.Track](spark-ui-components-segmentedgauge-track.md) |
| 0.25 | 1 | [NzSkeletonElementInput](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementinput.md) |
| 0.25 | 1 | [Accordion.ItemHeader](spark-ui-components-accordion-itemheader.md) |
| 0.25 | 1 | [NzHighlight](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzhighlight.md) |
| 0.25 | 2 | [Combobox.ItemIndicator](spark-ui-components-combobox-itemindicator.md), [Dropdown.ItemIndicator](spark-ui-components-dropdown-itemindicator.md) |
| 0.25 | 1 | [Combobox.Popover](spark-ui-components-combobox-popover.md) |
| 0.25 | 4 | [AlertDialog.Description](spark-ui-components-alertdialog-description.md), [CheckboxIndicator](spark-ui-components-checkboxindicator.md), [Dialog.Description](spark-ui-components-dialog-description.md), [Drawer.Description](spark-ui-components-drawer-description.md) |
| 0.25 | 1 | [LogLine](../tusen-ai-naive-ui/naive-ui-logline.md) |
| 0.26 | 1 | [Indent](../react-component-tree/rc-component-tree-indent.md) |
| 0.26 | 1 | [NzSkeletonElementImage](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementimage.md) |
| 0.26 | 1 | [TextareaGroup.ClearButton](spark-ui-components-textareagroup-clearbutton.md) |
| 0.26 | 2 | [NzSkeletonElementAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementavatar.md), [NzSkeletonElementButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementbutton.md) |
| 0.26 | 1 | [UIControlStateLabel](../leboncoin-spark-ios/spark-uicontrolstatelabel.md) |
| 0.26 | 2 | [MeterDemoCustom](../huntabyte-bits-ui/docs-meterdemocustom.md), [ProgressDemoCustom](../huntabyte-bits-ui/docs-progressdemocustom.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/chip/ChipIcon.tsx`
- Read on 2026-12-02
- Fingerprint `0422b33f002a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
