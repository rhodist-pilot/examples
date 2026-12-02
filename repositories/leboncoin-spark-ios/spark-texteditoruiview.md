---
component: leboncoin/spark-ios#Modules/Components/TextInput/Sources/Core/TextEditor/View/UIKit/TextEditorUIView.swift:TextEditorUIView
name: TextEditorUIView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 80.61
dimensions:
  accessibility: 0.6923
  api-design: 1
  code-quality: 1
  composition: 0.5
  dependencies: 1
  documentation: 0.5714
  i18n: 1
  performance: 1
  resilience: null
  security: 1
  testing: 0.4154
  token-compliance: 1
  versioning: 1
findings: 8
failing:
  - accessibility-tests
  - component-description
  - edge-case-coverage
  - form-field-name
  - form-integration
  - interaction-tests
  - style-overrides
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/TextInput/Sources/Core/TextField/View/UIKit/TextFieldUIView.swift:TextFieldUIView
  - umijs/dumi#theme-default/slots/SearchBar/Input.js:Input
  - tailwindlabs/headlessui#playgrounds/react/components/input.tsx:Input
  - codesandbox/sandpack#dist/index.mjs:CodeMirror
  - codesandbox/sandpack#dist/unstyled/index.mjs:CodeMirror
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: ef9047d3463a
---

# TextEditorUIView

[← all components](../../README.md) · 80.6 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TextEditorUIView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["TextEditorUIView"]{0.692, 1.000, 1.000, 0.571, 0.415, 1.000, 1.000, 1.000, 1.000, 0.500, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 4 · 1 could not be checked | 69%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 3 | 100% |
| Documentation | 0.10 | 70% | 4 of 6 | 57%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 42%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 50% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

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
    TextFieldUIView: [0.82, 0.36]
    Input · dumi: [0.53, 0.30]
    Input · playground-react: [0.52, 0.15]
    CodeMirror · codesandbox/sandpack-react +1 tied: [0.29, 0.10]
    SteppedSlider: [0.12, 0.46]
    ProgressTrackerAccessibilityUIControl: [0.10, 0.41]
    PanelPresets: [0.08, 0.11]
    PickerButton: [0.08, 0.31]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 1 | [TextFieldUIView](spark-textfielduiview.md) |
| 0.23 | 1 | [Input · dumi](../umijs-dumi/dumi-input.md) |
| 0.23 | 1 | [Input · playground-react](../tailwindlabs-headlessui/playground-react-input.md) |
| 0.26 | 2 | [CodeMirror · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-codemirror.md), [CodeMirror · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-codemirror.md) |
| 0.29 | 1 | [SteppedSlider](spark-steppedslider.md) |
| 0.29 | 1 | [ProgressTrackerAccessibilityUIControl](spark-progresstrackeraccessibilityuicontrol.md) |
| 0.30 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.30 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.30 | 1 | [HiddenInput](../huntabyte-bits-ui/bits-ui-hiddeninput.md) |
| 0.30 | 1 | [IconButtonBellShakeScenario](../leboncoin-spark-android/spark-catalog-iconbuttonbellshakescenario.md) |
| 0.30 | 1 | [CheckboxUIView](spark-checkboxuiview.md) |
| 0.31 | 2 | [NormalCancelBtn](../ant-design-ant-design/antd-normalcancelbtn.md), [NormalOkBtn](../ant-design-ant-design/antd-normalokbtn.md) |
| 0.31 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |
| 0.31 | 1 | [CloseButton](../tailwindlabs-headlessui/headlessui-react-closebutton.md) |
| 0.31 | 1 | [SparkUIProgressBarIndeterminate](spark-sparkuiprogressbarindeterminate.md) |
| 0.31 | 1 | [ProgressTrackerUIControl](spark-progresstrackeruicontrol.md) |
| 0.31 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.31 | 1 | [SparkUIDivider](spark-sparkuidivider.md) |
| 0.31 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.31 | 1 | [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) |
| 0.32 | 1 | [Callout](../huntabyte-bits-ui/docs-callout.md) |
| 0.32 | 1 | [ButtonUIView](spark-buttonuiview.md) |
| 0.32 | 1 | [ColorPreview](../tusen-ai-naive-ui/naive-ui-colorpreview.md) |
| 0.32 | 1 | [LabelTest](../sveltejs-kit/tests-labeltest.md) |
| 0.32 | 1 | [A11YLabel](spark-a11ylabel.md) |
| 0.32 | 2 | [Label](../radix-ui-primitives/radix-ui-react-label-label.md), [VisuallyHidden](../radix-ui-primitives/radix-ui-react-visually-hidden-visuallyhidden.md) |
| 0.32 | 1 | [SparkUIRadioButton](spark-sparkuiradiobutton.md) |
| 0.32 | 1 | [ComponentItemWidthPreview](../leboncoin-spark-android/spark-catalog-componentitemwidthpreview.md) |
| 0.32 | 1 | [TextFieldWithIcon](../leboncoin-spark-android/spark-catalog-textfieldwithicon.md) |
| 0.32 | 1 | [DirectionProbe](../sveltejs-kit/tests-directionprobe.md) |
| 0.32 | 3 | [TextFieldMandatoryWithHelper](../leboncoin-spark-android/spark-catalog-textfieldmandatorywithhelper.md), [TextFieldWithCounter](../leboncoin-spark-android/spark-catalog-textfieldwithcounter.md), [TextFieldWithState](../leboncoin-spark-android/spark-catalog-textfieldwithstate.md) |
| 0.32 | 1 | [ContentView](spark-contentview.md) |
| 0.32 | 1 | [Blockquote](../tusen-ai-naive-ui/naive-ui-blockquote.md) |
| 0.32 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.32 | 1 | [TextFieldWithPrefixSuffixButton](../leboncoin-spark-android/spark-catalog-textfieldwithprefixsuffixbutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/TextInput/Sources/Core/TextEditor/View/UIKit/TextEditorUIView.swift`
- Read on 2026-12-02
- Fingerprint `ef9047d3463a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
