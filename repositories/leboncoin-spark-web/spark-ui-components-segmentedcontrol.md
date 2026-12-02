---
component: leboncoin/spark-web#packages/components/src/segmented-control/SegmentedControl.tsx:SegmentedControl
name: SegmentedControl
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 82.66
dimensions:
  accessibility: 0.75
  api-design: 0.8571
  code-quality: 0.9395
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.7708
  i18n: 1
  performance: 0.697
  resilience: 0.6667
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - peer-dependency-correctness
  - semantic-elements
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/slider/Slider.tsx:Slider
  - leboncoin/spark-web#packages/components/src/radio-group/RadioGroup.tsx:RadioGroup
  - leboncoin/spark-web#packages/components/src/toggle-group/ToggleGroup.tsx:ToggleGroup
  - leboncoin/spark-web#packages/components/src/alert-dialog/AlertDialog.tsx:AlertDialog
  - leboncoin/spark-web#e2e/components/form/fields/InputField.tsx:InputField
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e1ff1e4d1266
---

# SegmentedControl

[← all components](../../README.md) · 82.7 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SegmentedControl
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SegmentedControl"]{0.750, 1.000, 0.857, 0.771, 0.800, 0.697, 0.940, 0.635, 1.000, 0.667, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 4 | 75%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 86% |
| Documentation | 0.10 | 70% | 6 of 7 | 77% |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 7 of 8 | 94% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 67% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
SegmentedControlContext
└─ div                   text from prop  ·  onKeyDown  ·  role="radiogroup"  ·  aria-labelledby="(dynamic)"  ·  aria-describedby="(dynamic)"  ·  aria-required="(dynamic)"  ·  aria-invalid="(dynamic)"
   └─ children           text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| SegmentedControlContext | `./SegmentedControlContext` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title SegmentedControl
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SegmentedControl: [0.93, 0.50] radius: 8, color: #1a7f37
    Slider: [0.82, 0.53]
    RadioGroup · spark-ui/components: [0.47, 0.52]
    ToggleGroup: [0.36, 0.50]
    AlertDialog: [0.18, 0.48]
    InputField: [0.15, 0.10]
    CheckboxGroup: [0.13, 0.44]
    Stepper: [0.09, 0.51]
    InputGroup: [0.08, 0.39]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.31 | 1 | [Slider](spark-ui-components-slider.md) |
| 0.36 | 1 | [RadioGroup · @spark-ui/components](spark-ui-components-radiogroup.md) |
| 0.38 | 1 | [ToggleGroup](spark-ui-components-togglegroup.md) |
| 0.40 | 1 | [AlertDialog](spark-ui-components-alertdialog.md) |
| 0.41 | 1 | [InputField](spark-inputfield.md) |
| 0.41 | 1 | [CheckboxGroup](spark-ui-components-checkboxgroup.md) |
| 0.42 | 1 | [Stepper](spark-ui-components-stepper.md) |
| 0.42 | 1 | [InputGroup](spark-ui-components-inputgroup.md) |
| 0.42 | 1 | [Meter](spark-ui-components-meter.md) |
| 0.42 | 1 | [CircularMeter](spark-ui-components-circularmeter.md) |
| 0.42 | 1 | [Progress](spark-ui-components-progress.md) |
| 0.42 | 1 | [Combobox.Input](spark-ui-components-combobox-input.md) |
| 0.42 | 1 | [DropdownField](spark-dropdownfield.md) |
| 0.42 | 1 | [Popover.Content](spark-ui-components-popover-content.md) |
| 0.43 | 1 | [Label](spark-ui-components-label.md) |
| 0.43 | 1 | [Accordion](spark-ui-components-accordion.md) |
| 0.43 | 1 | [Popover.CloseButton](spark-ui-components-popover-closebutton.md) |
| 0.43 | 1 | [FormField.CharactersCount](spark-ui-components-formfield-characterscount.md) |
| 0.44 | 1 | [Pagination](spark-ui-components-pagination.md) |
| 0.44 | 2 | [Popover.Anchor](spark-ui-components-popover-anchor.md), [Popover.Trigger](spark-ui-components-popover-trigger.md) |
| 0.44 | 1 | [SegmentedGauge](spark-ui-components-segmentedgauge.md) |
| 0.44 | 1 | [Layout](../ant-design-ant-design/antd-layout.md) |
| 0.44 | 1 | [RatingDisplay](spark-ui-components-ratingdisplay.md) |
| 0.44 | 1 | [Popover](spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.44 | 1 | [Combobox.Popover](spark-ui-components-combobox-popover.md) |
| 0.44 | 1 | [Tabs](spark-ui-components-tabs.md) |
| 0.44 | 1 | [RadioGroup · @radix-ui/react-radio-group](../radix-ui-primitives/radix-ui-react-radio-group-radiogroup.md) |
| 0.44 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.44 | 1 | [Dialog](spark-ui-components-dialog.md) |
| 0.45 | 1 | [Drawer](spark-ui-components-drawer.md) |
| 0.45 | 1 | [Input](spark-ui-components-input.md) |
| 0.45 | 2 | [Combobox.Item](spark-ui-components-combobox-item.md), [Dropdown.Item](spark-ui-components-dropdown-item.md) |
| 0.45 | 1 | [Combobox.Disclosure](spark-ui-components-combobox-disclosure.md) |
| 0.45 | 1 | [Slot](spark-ui-components-slot.md) |
| 0.45 | 2 | [Badge](spark-ui-components-badge.md), [Kbd](spark-ui-components-kbd.md) |
| 0.45 | 1 | [NavigationMenuRoot](../mui-base-ui/base-ui-react-navigationmenuroot.md) |
| 0.45 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/segmented-control/SegmentedControl.tsx`
- Read on 2026-12-02
- Fingerprint `e1ff1e4d1266`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
