---
component: leboncoin/spark-web#packages/components/src/input-otp/InputOTP.tsx:InputOTP
name: InputOTP
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 79.98
dimensions:
  accessibility: 0.8636
  api-design: 0.8453
  code-quality: 0.8779
  composition: 0.8
  dependencies: 0.6354
  documentation: 0.8125
  i18n: 0
  performance: 0.731
  resilience: 0.5441
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 17
failing:
  - component-description
  - edge-case-coverage
  - error-containment
  - few-inputs
  - few-runtime-dependencies
  - form-integration
  - import-hygiene
  - input-defaults
  - keyboard-operability
  - peer-dependency-correctness
  - pluralization
  - semantic-elements
  - small-dependency-tree
  - small-files
  - translatable-text
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/radio-group/RadioGroup.tsx:RadioGroup
  - leboncoin/spark-web#packages/components/src/accordion/Accordion.tsx:Accordion
  - leboncoin/spark-web#packages/components/src/segmented-control/SegmentedControl.tsx:SegmentedControl
  - leboncoin/spark-web#packages/components/src/slider/Slider.tsx:Slider
  - leboncoin/spark-web#packages/components/src/file-upload/FileUpload.tsx:FileUpload
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 117d0d51ec2f
---

# InputOTP

[← all components](../../README.md) · 80.0 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title InputOTP
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["InputOTP"]{0.864, 1.000, 0.845, 0.813, 0.800, 0.731, 0.878, 0.635, 0.000, 0.544, 0.800, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 7 | 86% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 7 | 85% |
| Documentation | 0.10 | 70% | 6 of 7 | 81% |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 3 of 5 | 73% |
| Code Quality | 0.08 | 70% | 6 of 8 | 88% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 2 of 3 | 54% |
| Composition & Integration | 0.05 | 50% | 3 of 4 | 80% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Input count | API Design | 20% | The component takes few enough inputs to be understood at a glance. | The component takes 18 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Keyboard operability | Accessibility | 33% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input defaults | API Design | 56% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| File size | Code Quality | 64% | The component is small enough to read in one sitting. | The component is 516 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Semantic elements | Accessibility | 67% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/components/src/input-otp/InputOTP.tsx:307` | `jsx-a11y/no-autofocus` | error | The `autoFocus` attribute is found here, which can cause usability issues for sighted and non-sighted users. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 3 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
InputOTPContext
└─ div           text from computed  ·  role="group"
   ├─ input      when name is true  ·  aria-required="(dynamic)"  ·  aria-invalid="(dynamic)"
   └─ input      onKeyDown onFocus onBlur  ·  aria-invalid="(dynamic)"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **div** — Responds to pointer input but not to the keyboard.
- (~) **input** — Rhodist could not tell what kind of element \<input> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| InputOTPContext | `./InputOTPContext` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [A11yInputOTP](spark-a11yinputotp.md) | 59.8 |

## How it compares

```mermaid
quadrantChart
    title InputOTP
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    InputOTP: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioGroup: [0.82, 0.83]
    Accordion: [0.57, 0.62]
    SegmentedControl: [0.42, 0.73]
    Slider: [0.41, 0.90]
    FileUpload: [0.36, 0.42]
    SegmentedGauge: [0.30, 0.70]
    Combobox.Input: [0.19, 0.49]
    Rating: [0.08, 0.26]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.45 | 1 | [RadioGroup](spark-ui-components-radiogroup.md) |
| 0.48 | 1 | [Accordion](spark-ui-components-accordion.md) |
| 0.50 | 1 | [SegmentedControl](spark-ui-components-segmentedcontrol.md) |
| 0.50 | 1 | [Slider](spark-ui-components-slider.md) |
| 0.51 | 1 | [FileUpload](spark-ui-components-fileupload.md) |
| 0.52 | 1 | [SegmentedGauge](spark-ui-components-segmentedgauge.md) |
| 0.53 | 1 | [Combobox.Input](spark-ui-components-combobox-input.md) |
| 0.55 | 1 | [Rating](spark-ui-components-rating.md) |
| 0.56 | 1 | [Input](spark-ui-components-input.md) |
| 0.57 | 1 | [CheckboxRoot](../mui-base-ui/base-ui-react-checkboxroot.md) |
| 0.57 | 1 | [Stepper](spark-ui-components-stepper.md) |
| 0.57 | 1 | [ProgressTrackerView](../leboncoin-spark-ios/sparkcomponentprogresstracker-progresstrackerview.md) |
| 0.57 | 1 | [DemoCodeTabs](../huntabyte-bits-ui/docs-democodetabs.md) |
| 0.57 | 1 | [ToggleGroup](spark-ui-components-togglegroup.md) |
| 0.57 | 1 | [CheckboxGroup](spark-ui-components-checkboxgroup.md) |
| 0.57 | 1 | [SwitchRoot](../mui-base-ui/base-ui-react-switchroot.md) |
| 0.58 | 1 | [AlertDialog](spark-ui-components-alertdialog.md) |
| 0.58 | 1 | [Divider](spark-ui-components-divider.md) |
| 0.58 | 1 | [CheckboxInput](spark-ui-components-checkboxinput.md) |
| 0.58 | 1 | [CheckboxView](../leboncoin-spark-ios/sparkcomponentcheckbox-checkboxview.md) |
| 0.58 | 1 | [Textarea](spark-ui-components-textarea.md) |
| 0.58 | 1 | [FloatButtonGroup](../ant-design-ant-design/antd-floatbuttongroup.md) |
| 0.59 | 1 | [NzSelectSearch](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzselectsearch.md) |
| 0.59 | 1 | [SparkTextField](../leboncoin-spark-android/spark-sparktextfield.md) |
| 0.59 | 1 | [InputField](spark-inputfield.md) |
| 0.59 | 1 | [Button](spark-ui-components-button.md) |
| 0.59 | 1 | [NzSubmenuNoneInlineChild](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsubmenunoneinlinechild.md) |
| 0.59 | 1 | [NumberFieldRoot](../mui-base-ui/base-ui-react-numberfieldroot.md) |
| 0.59 | 1 | [Dropdown](../ant-design-ant-design/antd-dropdown.md) |
| 0.59 | 1 | [OTPFieldRoot](../mui-base-ui/base-ui-react-otpfieldroot.md) |
| 0.59 | 1 | [Tab](../leboncoin-spark-android/spark-tab.md) |
| 0.59 | 1 | [SparkTab](../leboncoin-spark-android/spark-sparktab.md) |
| 0.59 | 1 | [TextFieldConfigurationItemView](../leboncoin-spark-ios/sparkdemo-textfieldconfigurationitemview.md) |
| 0.59 | 1 | [SwitchInput](spark-ui-components-switchinput.md) |
| 0.60 | 1 | [SparkNudger](../leboncoin-spark-android/spark-sparknudger.md) |
| 0.60 | 1 | [CircularMeter](spark-ui-components-circularmeter.md) |
| 0.60 | 1 | [NzCheckList](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzchecklist.md) |
| 0.60 | 1 | [NzInputOtp](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzinputotp.md) |
| 0.60 | 2 | [Combobox.Item](spark-ui-components-combobox-item.md), [Dropdown.Item](spark-ui-components-dropdown-item.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/input-otp/InputOTP.tsx`
- Read on 2026-12-02
- Fingerprint `117d0d51ec2f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
