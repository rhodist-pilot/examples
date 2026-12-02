---
component: leboncoin/spark-web#packages/components/src/segmented-control/SegmentedControlItem.tsx:SegmentedControl.Item
name: SegmentedControl.Item
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 83.21
dimensions:
  accessibility: 0.9464
  api-design: 0.7857
  code-quality: 0.9526
  composition: 0.6
  dependencies: 0.6354
  documentation: 0.7292
  i18n: 1
  performance: 0.7385
  resilience: 0.5
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-runtime-dependencies
  - form-integration
  - input-defaults
  - input-documentation
  - keyboard-operability
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/radio-group/src/radio.tsx:RadioTrigger
  - leboncoin/spark-web#packages/components/src/icon-button/IconButton.tsx:IconButton
  - leboncoin/spark-web#packages/components/src/textarea/Textarea.tsx:Textarea
  - leboncoin/spark-web#packages/components/src/breadcrumb/BreadcrumbCurrentPage.tsx:Breadcrumb.CurrentPage
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/radio-group/radio-group.ts:RadioGroupOption
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 1e2a57ab84aa
---

# SegmentedControl.Item

[← all components](../../README.md) · 83.2 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SegmentedControl.Item
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SegmentedControl.Item"]{0.946, 1.000, 0.786, 0.729, 0.800, 0.739, 0.953, 0.635, 1.000, 0.500, 0.600, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 8 of 9 | 95% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 79% |
| Documentation | 0.10 | 70% | 5 of 7 | 73% |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 3 of 5 | 74% |
| Code Quality | 0.08 | 70% | 8 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 60% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Keyboard operability | Accessibility | 50% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Input documentation | Documentation | 67% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 2 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
button    text from prop  ·  role="radio"  ·  aria-checked="(dynamic)"
├─ input  when name is true and isChecked is true
└─ div    when showHorizontalSeparator is true and rowLength is true  ·  aria-hidden="true"  ·  1 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **input** — Interactive, with no accessible name.
- (~) **input** — Rhodist could not tell what kind of element \<input> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SegmentedControl.Item
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SegmentedControl.Item: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioTrigger: [0.82, 0.10]
    IconButton: [0.57, 0.20]
    Textarea: [0.42, 0.46]
    Breadcrumb.CurrentPage: [0.39, 0.38]
    RadioGroupOption: [0.24, 0.41]
    InputGroup.ClearButton: [0.16, 0.51]
    Combobox.ClearButton: [0.13, 0.40]
    Chip.ClearButton: [0.08, 0.22]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.34 | 1 | [RadioTrigger](../radix-ui-primitives/radix-ui-react-radio-group-radiotrigger.md) |
| 0.36 | 1 | [IconButton](spark-ui-components-iconbutton.md) |
| 0.37 | 1 | [Textarea](spark-ui-components-textarea.md) |
| 0.38 | 1 | [Breadcrumb.CurrentPage](spark-ui-components-breadcrumb-currentpage.md) |
| 0.39 | 1 | [RadioGroupOption](../tailwindlabs-headlessui/headlessui-vue-radiogroupoption.md) |
| 0.39 | 1 | [InputGroup.ClearButton](spark-ui-components-inputgroup-clearbutton.md) |
| 0.40 | 1 | [Combobox.ClearButton](spark-ui-components-combobox-clearbutton.md) |
| 0.40 | 1 | [Chip.ClearButton](spark-ui-components-chip-clearbutton.md) |
| 0.41 | 1 | [NgAntdColorBlock](../ng-zorro-ng-zorro-antd/ng-zorro-antd-ngantdcolorblock.md) |
| 0.41 | 2 | [FileUpload.ItemDeleteTrigger](spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.41 | 1 | [Pagination.Item](spark-ui-components-pagination-item.md) |
| 0.41 | 1 | [Button](../ant-design-ant-design/antd-button.md) |
| 0.41 | 1 | [Tabs.List](spark-ui-components-tabs-list.md) |
| 0.41 | 1 | [Popover.Content](spark-ui-components-popover-content.md) |
| 0.42 | 1 | [Radio](../tusen-ai-naive-ui/naive-ui-radio.md) |
| 0.42 | 1 | [Combobox.Disclosure](spark-ui-components-combobox-disclosure.md) |
| 0.42 | 2 | [ScrollingList.NextButton](spark-ui-components-scrollinglist-nextbutton.md), [ScrollingList.PrevButton](spark-ui-components-scrollinglist-prevbutton.md) |
| 0.42 | 2 | [Combobox.Item](spark-ui-components-combobox-item.md), [Dropdown.Item](spark-ui-components-dropdown-item.md) |
| 0.42 | 1 | [ScrollingList.SkipButton](spark-ui-components-scrollinglist-skipbutton.md) |
| 0.43 | 2 | [Popover.Anchor](spark-ui-components-popover-anchor.md), [Popover.Trigger](spark-ui-components-popover-trigger.md) |
| 0.43 | 3 | [CheckboxBubbleInput](../radix-ui-primitives/radix-ui-react-checkbox-checkboxbubbleinput.md), [RadioBubbleInput](../radix-ui-primitives/radix-ui-react-radio-group-radiobubbleinput.md), [SwitchBubbleInput](../radix-ui-primitives/radix-ui-react-switch-switchbubbleinput.md) |
| 0.43 | 1 | [RatingStar](spark-ui-components-ratingstar.md) |
| 0.43 | 1 | [SwitchTrigger](../radix-ui-primitives/radix-ui-react-switch-switchtrigger.md) |
| 0.43 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.43 | 1 | [Select.Items](spark-ui-components-select-items.md) |
| 0.43 | 1 | [Popover.CloseButton](spark-ui-components-popover-closebutton.md) |
| 0.43 | 1 | [RadioButton](../tusen-ai-naive-ui/naive-ui-radiobutton.md) |
| 0.43 | 1 | [CarouselArrow](../tusen-ai-naive-ui/naive-ui-carouselarrow.md) |
| 0.43 | 1 | [MenuRadioItem](../radix-ui-primitives/radix-ui-react-menu-menuradioitem.md) |
| 0.43 | 1 | [MenuCheckboxItem](../radix-ui-primitives/radix-ui-react-menu-menucheckboxitem.md) |
| 0.43 | 1 | [Combobox.Popover](spark-ui-components-combobox-popover.md) |
| 0.43 | 2 | [InputGroup.LeadingAddon](spark-ui-components-inputgroup-leadingaddon.md), [InputGroup.TrailingAddon](spark-ui-components-inputgroup-trailingaddon.md) |
| 0.43 | 1 | [TextArea](../ant-design-x/ant-design-x-textarea.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/segmented-control/SegmentedControlItem.tsx`
- Read on 2026-12-02
- Fingerprint `1e2a57ab84aa`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
