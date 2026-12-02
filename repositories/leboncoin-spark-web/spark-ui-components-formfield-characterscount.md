---
component: leboncoin/spark-web#packages/components/src/form-field/FormFieldCharactersCount.tsx:FormField.CharactersCount
name: FormField.CharactersCount
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 81.87
dimensions:
  accessibility: 1
  api-design: 0.875
  code-quality: 1
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.7625
  i18n: 0.5
  performance: 0.7385
  resilience: 0.25
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 10
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - null-tolerance
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/segmented-control/SegmentedControlIndicator.tsx:SegmentedControl.Indicator
  - leboncoin/spark-web#packages/components/src/segmented-gauge/SegmentedGaugeLabel.tsx:SegmentedGauge.Label
  - leboncoin/spark-web#packages/components/src/form-field/FormFieldMessage.tsx:FormFieldMessage
  - leboncoin/spark-web#packages/components/src/radio-group/Radio.tsx:RadioGroup.Radio
  - leboncoin/spark-web#packages/components/src/checkbox/Checkbox.tsx:Checkbox
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 938ab09b0860
---

# FormField.CharactersCount

[← all components](../../README.md) · 81.9 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title FormField.CharactersCount
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["FormField.CharactersCount"]{1.000, 1.000, 0.875, 0.762, 0.700, 0.739, 1.000, 0.635, 0.500, 0.250, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 2 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 88% |
| Documentation | 0.10 | 70% | 6 of 7 | 76% |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 3 of 5 | 74% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 50% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 25%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 25% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 25% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 2 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
span                 text from computed
├─ FormFieldMessage  text from prop  ·  when description is true
├─ span              text from computed  ·  aria-hidden="true"
└─ span              text from i18n  ·  when liveAnnouncement is true  ·  aria-live="polite"
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [FormFieldMessage](spark-ui-components-formfieldmessage.md) | `./FormFieldMessage` | 76.8 |

## How it compares

```mermaid
quadrantChart
    title FormField.CharactersCount
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FormField.CharactersCount: [0.93, 0.50] radius: 8, color: #1a7f37
    SegmentedControl.Indicator: [0.82, 0.45]
    SegmentedGauge.Label: [0.60, 0.49]
    FormFieldMessage: [0.51, 0.37]
    RadioGroup.Radio: [0.47, 0.40]
    Checkbox: [0.44, 0.34]
    SlotMachineNumber: [0.40, 0.10]
    PriceTag: [0.39, 0.26]
    Combobox.ItemText: [0.08, 0.38]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 1 | [SegmentedControl.Indicator](spark-ui-components-segmentedcontrol-indicator.md) |
| 0.27 | 1 | [SegmentedGauge.Label](spark-ui-components-segmentedgauge-label.md) |
| 0.27 | 1 | [FormFieldMessage](spark-ui-components-formfieldmessage.md) |
| 0.28 | 1 | [RadioGroup.Radio](spark-ui-components-radiogroup-radio.md) |
| 0.28 | 1 | [Checkbox](spark-ui-components-checkbox.md) |
| 0.28 | 1 | [SlotMachineNumber](../tusen-ai-naive-ui/naive-ui-slotmachinenumber.md) |
| 0.28 | 1 | [PriceTag](../acme-storefront/fixture-installed-storefront-pricetag.md) |
| 0.30 | 1 | [Combobox.ItemText](spark-ui-components-combobox-itemtext.md) |
| 0.30 | 1 | [SingleNumber](../ant-design-ant-design/antd-singlenumber.md) |
| 0.31 | 2 | [Combobox.ItemIndicator](spark-ui-components-combobox-itemindicator.md), [Dropdown.ItemIndicator](spark-ui-components-dropdown-itemindicator.md) |
| 0.31 | 1 | [Popover.CloseButton](spark-ui-components-popover-closebutton.md) |
| 0.31 | 1 | [Dropdown.ItemText](spark-ui-components-dropdown-itemtext.md) |
| 0.31 | 2 | [Chip.Content](spark-ui-components-chip-content.md), [ChipIcon](spark-ui-components-chipicon.md) |
| 0.31 | 1 | [SlotMachine](../tusen-ai-naive-ui/naive-ui-slotmachine.md) |
| 0.32 | 1 | [NzHighlight](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzhighlight.md) |
| 0.32 | 1 | [Dropdown.Value](spark-ui-components-dropdown-value.md) |
| 0.32 | 1 | [Tabs.Content](spark-ui-components-tabs-content.md) |
| 0.32 | 1 | [LogLine](../tusen-ai-naive-ui/naive-ui-logline.md) |
| 0.32 | 1 | [FileUpload.AcceptedFile](spark-ui-components-fileupload-acceptedfile.md) |
| 0.32 | 1 | [NzSkeletonElementImage](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementimage.md) |
| 0.32 | 1 | [Menu.SubmenuTrigger](spark-ui-components-menu-submenutrigger.md) |
| 0.32 | 1 | [TreeNodeCheckbox](../tusen-ai-naive-ui/naive-ui-treenodecheckbox.md) |
| 0.33 | 1 | [InputAddon](spark-ui-components-inputaddon.md) |
| 0.33 | 1 | [Popover.Content](spark-ui-components-popover-content.md) |
| 0.33 | 1 | [Combobox.Disclosure](spark-ui-components-combobox-disclosure.md) |
| 0.33 | 1 | [Combobox.Popover](spark-ui-components-combobox-popover.md) |
| 0.33 | 1 | [WordCount](../tusen-ai-naive-ui/naive-ui-wordcount.md) |
| 0.33 | 1 | [CommandLabel](../huntabyte-bits-ui/bits-ui-commandlabel.md) |
| 0.33 | 1 | [RadioInput](spark-ui-components-radioinput.md) |
| 0.33 | 1 | [StatisticNumber](../ant-design-ant-design/antd-statisticnumber.md) |
| 0.33 | 8 | [AlertDialog.Overlay](spark-ui-components-alertdialog-overlay.md), [AlertDialog.Title](spark-ui-components-alertdialog-title.md), [Chip.LeadingIcon](spark-ui-components-chip-leadingicon.md), [Chip.TrailingIcon](spark-ui-components-chip-trailingicon.md), [Dialog.Overlay](spark-ui-components-dialog-overlay.md), [Dialog.Title](spark-ui-components-dialog-title.md) and 2 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/form-field/FormFieldCharactersCount.tsx`
- Read on 2026-12-02
- Fingerprint `938ab09b0860`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
