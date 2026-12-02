---
component: leboncoin/spark-web#packages/components/src/file-upload/FileUpload.tsx:FileUpload
name: FileUpload
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 79.09
dimensions:
  accessibility: 0.8125
  api-design: 0.7606
  code-quality: 0.8026
  composition: 0.8
  dependencies: 0.6354
  documentation: 0.7708
  i18n: 0.5334
  performance: 0.697
  resilience: 0.4265
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: 1
findings: 17
failing:
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - empty-state-handling
  - few-inputs
  - few-runtime-dependencies
  - form-integration
  - import-hygiene
  - input-defaults
  - labels-from-page
  - null-tolerance
  - peer-dependency-correctness
  - pluralization
  - small-dependency-tree
  - small-files
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/slider/Slider.tsx:Slider
  - leboncoin/spark-web#packages/components/src/radio-group/RadioGroup.tsx:RadioGroup
  - leboncoin/spark-web#packages/components/src/input-otp/InputOTP.tsx:InputOTP
  - leboncoin/spark-web#packages/components/src/segmented-control/SegmentedControl.tsx:SegmentedControl
  - leboncoin/spark-web#packages/components/src/segmented-gauge/SegmentedGauge.tsx:SegmentedGauge
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 43280110f322
---

# FileUpload

[← all components](../../README.md) · 79.1 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title FileUpload
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["FileUpload"]{0.813, 1.000, 0.761, 0.771, 0.831, 0.697, 0.803, 0.635, 0.533, 0.426, 0.800, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 5 | 81% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 7 | 76% |
| Documentation | 0.10 | 70% | 6 of 7 | 77% |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 6 of 8 | 80% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 2 | 53% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 43%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 4 | 80% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put the attributes the page passes on the element that carries the component's role, or accept aria-label, aria-labelledby and aria-describedby as inputs and set them there. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1039 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input count | API Design | 20% | The component takes few enough inputs to be understood at a glance. | The component takes 18 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Missing optional inputs | Resilience & Error Handling | 35% | Every optional input can be left out without breaking the component. | Add defensive access for the 11 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Input defaults | API Design | 38% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 8 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 1 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
FileUploadContext  text from computed
└─ div             text from prop
   ├─ children     text from prop  ·  slot: default
   └─ input        aria-invalid="(dynamic)"  ·  aria-describedby="(dynamic)"  ·  aria-label="(dynamic)"
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| FileUploadContext | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [A11yFileUpload](spark-a11yfileupload.md) | 54.4 |

## How it compares

```mermaid
quadrantChart
    title FileUpload
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FileUpload: [0.93, 0.50] radius: 8, color: #1a7f37
    Slider: [0.82, 0.90]
    RadioGroup: [0.52, 0.84]
    InputOTP: [0.50, 0.56]
    SegmentedControl: [0.32, 0.75]
    SegmentedGauge: [0.30, 0.73]
    Accordion: [0.29, 0.66]
    CheckboxGroup: [0.13, 0.44]
    Progress: [0.08, 0.56]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.48 | 1 | [Slider](spark-ui-components-slider.md) |
| 0.51 | 1 | [RadioGroup](spark-ui-components-radiogroup.md) |
| 0.51 | 1 | [InputOTP](spark-ui-components-inputotp.md) |
| 0.53 | 1 | [SegmentedControl](spark-ui-components-segmentedcontrol.md) |
| 0.53 | 1 | [SegmentedGauge](spark-ui-components-segmentedgauge.md) |
| 0.53 | 1 | [Accordion](spark-ui-components-accordion.md) |
| 0.55 | 1 | [CheckboxGroup](spark-ui-components-checkboxgroup.md) |
| 0.55 | 1 | [Progress](spark-ui-components-progress.md) |
| 0.55 | 1 | [AlertDialog](spark-ui-components-alertdialog.md) |
| 0.55 | 1 | [Stepper](spark-ui-components-stepper.md) |
| 0.56 | 1 | [Chip](spark-ui-components-chip.md) |
| 0.56 | 1 | [Anchor](../ant-design-ant-design/antd-anchor.md) |
| 0.56 | 1 | [Dialog · @headlessui/vue](../tailwindlabs-headlessui/headlessui-vue-dialog.md) |
| 0.56 | 1 | [NzCheckList](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzchecklist.md) |
| 0.57 | 1 | [Dropdown](../ant-design-ant-design/antd-dropdown.md) |
| 0.57 | 2 | [Combobox.Item](spark-ui-components-combobox-item.md), [Dropdown.Item](spark-ui-components-dropdown-item.md) |
| 0.57 | 1 | [ToggleGroup](spark-ui-components-togglegroup.md) |
| 0.57 | 1 | [Divider](spark-ui-components-divider.md) |
| 0.58 | 1 | [SwitchInput](spark-ui-components-switchinput.md) |
| 0.58 | 1 | [Button](spark-ui-components-button.md) |
| 0.58 | 1 | [Listbox](../tailwindlabs-headlessui/headlessui-vue-listbox.md) |
| 0.58 | 1 | [Combobox](../tailwindlabs-headlessui/headlessui-vue-combobox.md) |
| 0.58 | 1 | [CheckboxInput](spark-ui-components-checkboxinput.md) |
| 0.58 | 1 | [NzUpload](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzupload.md) |
| 0.58 | 1 | [CircularMeter](spark-ui-components-circularmeter.md) |
| 0.58 | 1 | [RatingDisplay](spark-ui-components-ratingdisplay.md) |
| 0.58 | 1 | [Affix](../ant-design-ant-design/antd-affix.md) |
| 0.58 | 1 | [Dialog · @spark-ui/components](spark-ui-components-dialog.md) |
| 0.58 | 1 | [Drawer](spark-ui-components-drawer.md) |
| 0.58 | 1 | [ScrollingList](spark-ui-components-scrollinglist.md) |
| 0.58 | 1 | [Meter](spark-ui-components-meter.md) |
| 0.59 | 1 | [Tabs.Trigger](spark-ui-components-tabs-trigger.md) |
| 0.59 | 1 | [Input](spark-ui-components-input.md) |
| 0.59 | 1 | [Form.ErrorList](../ant-design-ant-design/antd-form-errorlist.md) |
| 0.59 | 1 | [Tabs](spark-ui-components-tabs.md) |
| 0.59 | 1 | [InputGroup](spark-ui-components-inputgroup.md) |
| 0.59 | 1 | [NgAntdColorPicker](../ng-zorro-ng-zorro-antd/ng-zorro-antd-ngantdcolorpicker.md) |
| 0.59 | 1 | [NzOptionItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzoptionitem.md) |
| 0.59 | 1 | [BackTop](../ant-design-ant-design/antd-components-float-button-backtop-backtop.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/file-upload/FileUpload.tsx`
- Read on 2026-12-02
- Fingerprint `43280110f322`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
