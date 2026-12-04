---
component: leboncoin/spark-web#packages/components/src/checkbox/CheckboxGroup.tsx:CheckboxGroup
name: CheckboxGroup
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 76.83
dimensions:
  accessibility: 0.75
  api-design: 0.7857
  code-quality: 0.75
  composition: 0.75
  dependencies: 0.8819
  documentation: 0.9167
  i18n: 0.8
  performance: 0.1667
  resilience: 0
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 16
failing:
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - no-debug-output
  - null-tolerance
  - pluralization
  - semantic-elements
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/popover/PopoverContent.tsx:Popover.Content
  - leboncoin/spark-web#packages/components/src/popover/PopoverAnchor.tsx:Popover.Anchor
  - leboncoin/spark-web#packages/components/src/popover/PopoverTrigger.tsx:Popover.Trigger
  - NG-ZORRO/ng-zorro-antd#components/color-picker/src/ng-antd-color-preset.component.ts:NgAntdColorPreset
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxPopover.tsx:Combobox.Popover
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 3b31e8b9f356
---

# CheckboxGroup

[← all components](../../README.md) · 76.8 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title CheckboxGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["CheckboxGroup"]{0.750, 1.000, 0.786, 0.917, 0.800, 0.167, 0.750, 0.882, 0.800, 0.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 4 | 75%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 79% |
| Documentation | 0.10 | 70% | 6 of 7 | 92% |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 75% |
| Dependencies | 0.07 | 70% | 2 of 3 | 88% |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Debug leftovers | Code Quality | 0% | The component ships no debugging output. | Remove the 1 debug artifact(s). They pollute the console, risk leaking information, and signal unfinished work. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input documentation | Documentation | 67% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Peer dependencies | Dependencies | 25% | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/components/src/checkbox/CheckboxGroup.stories.tsx:147` | `react/static-components` | error | Cannot create components during render |

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
CheckboxGroupContext
└─ div                text from prop  ·  role="group"  ·  aria-labelledby="(dynamic)"  ·  aria-describedby="(dynamic)"
   └─ children        text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| CheckboxGroupContext | `./CheckboxGroupContext` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title CheckboxGroup
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CheckboxGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    Popover.Content: [0.82, 0.60]
    Popover.Anchor +1 tied: [0.58, 0.49]
    NgAntdColorPreset: [0.57, 0.10]
    Combobox.Popover: [0.45, 0.51]
    Slot: [0.35, 0.47]
    Badge +1 tied: [0.31, 0.33]
    Popover.CloseButton: [0.18, 0.52]
    FormField.Label +1 tied: [0.08, 0.67]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.36 | 1 | [Popover.Content](spark-ui-components-popover-content.md) |
| 0.37 | 2 | [Popover.Anchor](spark-ui-components-popover-anchor.md), [Popover.Trigger](spark-ui-components-popover-trigger.md) |
| 0.37 | 1 | [NgAntdColorPreset](../ng-zorro-ng-zorro-antd/ng-zorro-antd-ngantdcolorpreset.md) |
| 0.37 | 1 | [Combobox.Popover](spark-ui-components-combobox-popover.md) |
| 0.38 | 1 | [Slot](spark-ui-components-slot.md) |
| 0.38 | 2 | [Badge](spark-ui-components-badge.md), [Kbd](spark-ui-components-kbd.md) |
| 0.39 | 1 | [Popover.CloseButton](spark-ui-components-popover-closebutton.md) |
| 0.39 | 2 | [FormField.Label](spark-ui-components-formfield-label.md), [Slider.Label](spark-ui-components-slider-label.md) |
| 0.39 | 1 | [Accordion.ItemTrigger](spark-ui-components-accordion-itemtrigger.md) |
| 0.39 | 1 | [FormField.StateMessage](spark-ui-components-formfield-statemessage.md) |
| 0.40 | 1 | [InputAddon](spark-ui-components-inputaddon.md) |
| 0.40 | 15 | [AlertDialog.Overlay](spark-ui-components-alertdialog-overlay.md), [AlertDialog.Title](spark-ui-components-alertdialog-title.md), [Chip.LeadingIcon](spark-ui-components-chip-leadingicon.md), [Chip.TrailingIcon](spark-ui-components-chip-trailingicon.md), [Dialog.Overlay](spark-ui-components-dialog-overlay.md), [Dialog.Title](spark-ui-components-dialog-title.md) and 9 more |
| 0.40 | 1 | [NzResizeHandles](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzresizehandles.md) |
| 0.40 | 1 | [Slider.Thumb](spark-ui-components-slider-thumb.md) |
| 0.40 | 3 | [Combobox.Group](spark-ui-components-combobox-group.md), [Dropdown.Group](spark-ui-components-dropdown-group.md), [Select.Group](spark-ui-components-select-group.md) |
| 0.40 | 1 | [Accordion.ItemHeader](spark-ui-components-accordion-itemheader.md) |
| 0.41 | 1 | [InputGroup](spark-ui-components-inputgroup.md) |
| 0.41 | 2 | [InputGroup.LeadingAddon](spark-ui-components-inputgroup-leadingaddon.md), [InputGroup.TrailingAddon](spark-ui-components-inputgroup-trailingaddon.md) |
| 0.41 | 1 | [NzTableSorters](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztablesorters.md) |
| 0.41 | 1 | [Typography.Paragraph](../ant-design-ant-design/antd-typography-paragraph.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 15. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/checkbox/CheckboxGroup.tsx`
- Read on 2026-12-04
- Fingerprint `3b31e8b9f356`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
