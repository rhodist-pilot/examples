---
component: leboncoin/spark-ios#Modules/Components/TextInput/Sources/Core/TextEditor/View/UIKit/TextEditorUIView.swift:TextEditorUIView
name: TextEditorUIView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 75.62
dimensions:
  accessibility: 0.75
  api-design: 0.6667
  code-quality: 1
  composition: 0.8
  dependencies: 1
  documentation: 0.5714
  i18n: 1
  performance: 1
  resilience: 0
  security: 1
  testing: 0.4154
  token-compliance: 1
  versioning: 1
findings: 10
failing:
  - accessibility-tests
  - boolean-input-hygiene
  - component-description
  - edge-case-coverage
  - form-field-name
  - form-integration
  - input-defaults
  - interaction-tests
  - null-tolerance
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/TextInput/Sources/Core/TextField/View/UIKit/TextFieldUIView.swift:TextFieldUIView
  - tailwindlabs/headlessui#playgrounds/react/components/input.tsx:Input
  - leboncoin/spark-ios#Modules/Components/Checkbox/Sources/Core/View/UIKit/CheckboxUIView.swift:CheckboxUIView
  - leboncoin/spark-ios#Modules/Components/SelectionControls/Sources/Core/Components/RadioButton/View/UIKit/SparkUIRadioButton.swift:SparkUIRadioButton
  - umijs/dumi#theme-default/slots/SearchBar/Input.js:Input
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 6d87bc05c54d
---

# TextEditorUIView

[← all components](../../README.md) · 75.6 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TextEditorUIView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["TextEditorUIView"]{0.750, 1.000, 0.667, 0.571, 0.415, 1.000, 1.000, 1.000, 1.000, 0.000, 0.800, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 5 | 75%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 4 of 6 | 57%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 42%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 4 | 80% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Boolean inputs | API Design | 0% | Booleans that describe one choice between states are a single input listing the states. | Replace mutually exclusive boolean inputs with a single enum: isEnabled / isEditable. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UITextView  identifier="(dynamic)"
└─ UILabel
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **UITextView** — Interactive, with no accessible name.
- (!) **UITextView** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title TextEditorUIView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TextEditorUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    TextFieldUIView: [0.82, 0.49]
    Input · playground-react: [0.26, 0.10]
    CheckboxUIView: [0.16, 0.42]
    SparkUIRadioButton: [0.15, 0.58]
    Input · dumi: [0.14, 0.35]
    CheckboxGroupUIView: [0.09, 0.57]
    SparkUIBadge: [0.08, 0.70]
    SparkUICard: [0.08, 0.40]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.15 | 1 | [TextFieldUIView](spark-textfielduiview.md) |
| 0.30 | 1 | [Input · playground-react](../tailwindlabs-headlessui/playground-react-input.md) |
| 0.33 | 1 | [CheckboxUIView](spark-checkboxuiview.md) |
| 0.33 | 1 | [SparkUIRadioButton](spark-sparkuiradiobutton.md) |
| 0.34 | 1 | [Input · dumi](../umijs-dumi/dumi-input.md) |
| 0.35 | 1 | [CheckboxGroupUIView](spark-checkboxgroupuiview.md) |
| 0.35 | 1 | [SparkUIBadge](spark-sparkuibadge.md) |
| 0.35 | 1 | [SparkUICard](spark-sparkuicard.md) |
| 0.35 | 1 | [SparkUICheckbox](spark-sparkuicheckbox.md) |
| 0.35 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.35 | 1 | [ButtonUIView](spark-buttonuiview.md) |
| 0.36 | 2 | [CodeMirror · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-codemirror.md), [CodeMirror · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-codemirror.md) |
| 0.36 | 1 | [SparkUISnackbar](spark-sparkuisnackbar.md) |
| 0.36 | 1 | [SparkUISwitch](spark-sparkuiswitch.md) |
| 0.36 | 1 | [ColorPreview](../tusen-ai-naive-ui/naive-ui-colorpreview.md) |
| 0.36 | 1 | [ProgressTrackerUIControl](spark-progresstrackeruicontrol.md) |
| 0.36 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.37 | 2 | [Table.BulkBarClearButton](../leboncoin-spark-web/spark-ui-components-table-bulkbarclearbutton.md), [Table.BulkBarSelectAllButton](../leboncoin-spark-web/spark-ui-components-table-bulkbarselectallbutton.md) |
| 0.37 | 1 | [HiddenInput](../huntabyte-bits-ui/bits-ui-hiddeninput.md) |
| 0.37 | 1 | [Callout](../huntabyte-bits-ui/docs-callout.md) |
| 0.37 | 1 | [SparkUIChip](spark-sparkuichip.md) |
| 0.37 | 1 | [FormItemLabel](../ant-design-ant-design/antd-formitemlabel.md) |
| 0.37 | 1 | [Surface](../leboncoin-spark-android/spark-core-surface.md) |
| 0.37 | 1 | [SparkUISegmentedGauge](spark-sparkuisegmentedgauge.md) |
| 0.38 | 1 | [TextLinkUIView](spark-textlinkuiview.md) |
| 0.38 | 1 | [UIControlStateLabel](spark-uicontrolstatelabel.md) |
| 0.38 | 1 | [SparkUITag](spark-sparkuitag.md) |
| 0.38 | 1 | [SteppedSlider](spark-steppedslider.md) |
| 0.38 | 1 | [NzCronExpressionLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionlabel.md) |
| 0.38 | 1 | [ScrollingList.SkipButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-skipbutton.md) |
| 0.38 | 1 | [ButtonMainUIView](spark-buttonmainuiview.md) |
| 0.38 | 1 | [SwitchUIView](spark-switchuiview.md) |
| 0.38 | 1 | [NzTreeNodeTitle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodetitle.md) |
| 0.38 | 1 | [MobileLink](../huntabyte-bits-ui/docs-mobilelink.md) |
| 0.38 | 1 | [Blockquote](../tusen-ai-naive-ui/naive-ui-blockquote.md) |
| 0.38 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.38 | 1 | [A](../huntabyte-bits-ui/docs-a.md) |
| 0.38 | 1 | [ProgressTrackerAccessibilityUIControl](spark-progresstrackeraccessibilityuicontrol.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/TextInput/Sources/Core/TextEditor/View/UIKit/TextEditorUIView.swift`
- Read on 2026-12-04
- Fingerprint `6d87bc05c54d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
