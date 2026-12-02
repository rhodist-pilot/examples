---
component: leboncoin/spark-web#packages/components/src/slider/Slider.tsx:Slider
name: Slider
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 84.71
dimensions:
  accessibility: 1
  api-design: 0.8903
  code-quality: 0.7947
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.7898
  i18n: 1
  performance: 0.697
  resilience: 0.4545
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - no-debug-output
  - null-tolerance
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/segmented-control/SegmentedControl.tsx:SegmentedControl
  - leboncoin/spark-web#packages/components/src/radio-group/RadioGroup.tsx:RadioGroup
  - leboncoin/spark-web#packages/components/src/toggle-group/ToggleGroup.tsx:ToggleGroup
  - leboncoin/spark-web#packages/components/src/alert-dialog/AlertDialog.tsx:AlertDialog
  - leboncoin/spark-web#packages/components/src/accordion/Accordion.tsx:Accordion
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: b1d042cf328a
---

# Slider

[← all components](../../README.md) · 84.7 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Slider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Slider"]{1.000, 1.000, 0.890, 0.790, 0.800, 0.697, 0.795, 0.635, 1.000, 0.455, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 6 of 7 | 89% |
| Documentation | 0.10 | 70% | 6 of 7 | 79% |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 6 of 8 | 79% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 45%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Debug leftovers | Code Quality | 0% | The component ships no debugging output. | Remove the 1 debug artifact(s). They pollute the console, risk leaking information, and signal unfinished work. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Input defaults | API Design | 22% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Missing optional inputs | Resilience & Error Handling | 45% | Every optional input can be left out without breaking the component. | Add defensive access for the 6 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
SliderContext
└─ BaseSlider.Root  text from prop  ·  aria-describedby="(dynamic)"  ·  aria-invalid="(dynamic)"  ·  aria-disabled="(dynamic)"
   └─ children      text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| BaseSlider.Root | `@base-ui/react/slider` | _not audited_ |
| SliderContext | `./SliderContext` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Slider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Slider: [0.93, 0.50] radius: 8, color: #1a7f37
    SegmentedControl: [0.82, 0.36]
    RadioGroup · spark-ui/components: [0.55, 0.45]
    ToggleGroup · spark-ui/components: [0.49, 0.38]
    AlertDialog: [0.41, 0.27]
    Accordion: [0.20, 0.27]
    Progress: [0.15, 0.17]
    Drawer: [0.09, 0.19]
    Dialog: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.31 | 1 | [SegmentedControl](spark-ui-components-segmentedcontrol.md) |
| 0.35 | 1 | [RadioGroup · @spark-ui/components](spark-ui-components-radiogroup.md) |
| 0.36 | 1 | [ToggleGroup · @spark-ui/components](spark-ui-components-togglegroup.md) |
| 0.37 | 1 | [AlertDialog](spark-ui-components-alertdialog.md) |
| 0.40 | 1 | [Accordion](spark-ui-components-accordion.md) |
| 0.41 | 1 | [Progress](spark-ui-components-progress.md) |
| 0.41 | 1 | [Drawer](spark-ui-components-drawer.md) |
| 0.42 | 1 | [Dialog](spark-ui-components-dialog.md) |
| 0.42 | 1 | [Stepper](spark-ui-components-stepper.md) |
| 0.42 | 1 | [InputGroup](spark-ui-components-inputgroup.md) |
| 0.43 | 1 | [Combobox.Input](spark-ui-components-combobox-input.md) |
| 0.43 | 1 | [InputField](spark-inputfield.md) |
| 0.43 | 1 | [Chip](spark-ui-components-chip.md) |
| 0.43 | 1 | [NavigationMenuRoot](../mui-base-ui/base-ui-react-navigationmenuroot.md) |
| 0.44 | 1 | [CheckboxGroup · @spark-ui/components](spark-ui-components-checkboxgroup.md) |
| 0.44 | 1 | [CircularMeter](spark-ui-components-circularmeter.md) |
| 0.44 | 1 | [Meter](spark-ui-components-meter.md) |
| 0.44 | 1 | [DropdownField](spark-dropdownfield.md) |
| 0.45 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.45 | 1 | [ProgressTracker](spark-ui-components-progresstracker.md) |
| 0.45 | 1 | [Tabs](spark-ui-components-tabs.md) |
| 0.45 | 1 | [RatingDisplay](spark-ui-components-ratingdisplay.md) |
| 0.45 | 1 | [ToggleGroup · @base-ui/react](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.45 | 1 | [FormField](spark-ui-components-formfield.md) |
| 0.45 | 1 | [Input](../leboncoin-spark-android/spark-input.md) |
| 0.45 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |
| 0.45 | 1 | [RadioGroup · @base-ui/react](../mui-base-ui/base-ui-react-radiogroup.md) |
| 0.45 | 2 | [Combobox.Item](spark-ui-components-combobox-item.md), [Dropdown.Item](spark-ui-components-dropdown-item.md) |
| 0.46 | 1 | [RangeSlider](../leboncoin-spark-android/spark-rangeslider.md) |
| 0.46 | 1 | [SegmentedGauge](spark-ui-components-segmentedgauge.md) |
| 0.46 | 1 | [Nudger](../leboncoin-spark-android/spark-nudger.md) |
| 0.46 | 1 | [CustomStepper](../leboncoin-spark-android/spark-catalog-customstepper.md) |
| 0.46 | 1 | [Popover.Content](spark-ui-components-popover-content.md) |
| 0.46 | 1 | [Label](spark-ui-components-label.md) |
| 0.46 | 1 | [CheckboxInput](spark-ui-components-checkboxinput.md) |
| 0.46 | 1 | [CheckboxGroup · @base-ui/react](../mui-base-ui/base-ui-react-checkboxgroup.md) |
| 0.46 | 1 | [Combobox.Disclosure](spark-ui-components-combobox-disclosure.md) |
| 0.46 | 1 | [TabSingleItemDeprecated](../leboncoin-spark-ios/sparkcomponenttab-tabsingleitemdeprecated.md) |
| 0.46 | 1 | [InputForm](../leboncoin-spark-android/spark-inputform.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/slider/Slider.tsx`
- Read on 2026-12-02
- Fingerprint `b1d042cf328a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
