---
component: leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/textfields/TextFieldsExampleSourceUrl.kt:TextFieldWithDropdown
name: TextFieldWithDropdown
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 54.95
dimensions:
  accessibility: 0.6923
  api-design: 0.5
  code-quality: 1
  composition: 0.3
  dependencies: 1
  documentation: 0.1
  i18n: 0
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 15
failing:
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - form-field-name
  - form-integration
  - state-coverage
  - style-overrides
  - test-existence
  - text-overflow-handling
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/textfields/TextFieldsExampleSourceUrl.kt:TextFieldWithPrefixSuffixButton
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/textfields/TextFieldsExampleSourceUrl.kt:TextFieldWithIcon
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/textfields/TextFieldsExampleSourceUrl.kt:TextFieldMandatoryWithHelper
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/textfields/TextFieldsExampleSourceUrl.kt:TextFieldWithCounter
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/textfields/TextFieldsExampleSourceUrl.kt:TextFieldWithState
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 5ca59d70aa78
---

# TextFieldWithDropdown

[← all components](../../README.md) · 55.0 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title TextFieldWithDropdown
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["TextFieldWithDropdown"]{0.692, 1.000, 0.500, 0.100, 0.000, 0.333, 1.000, 1.000, 0.000, 0.300, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 4 · 1 could not be checked | 69%, below threshold |
| Design Token Compliance | 0.12 | 60% | 4 of 4 | 100% |
| API Design | 0.10 | 70% | 1 of 3 | 50%, below threshold |
| Documentation | 0.10 | 70% | 1 of 5 | 10%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 1 of 4 | 30%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 19 runtime dependencies against a threshold of 3. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 1 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 3 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
TextField                      1 styles
└─ Dropdown
   ├─ Canvas
   ├─ Text                     name "FR"  ·  1 styles
   └─ SparkSelectTrailingIcon
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **TextField** — Interactive, with no accessible name.
- (!) **TextField** — Responds to pointer input but not to the keyboard.
- (i) **Text** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Dropdown | — | _not audited_ |
| [SparkSelectTrailingIcon](spark-sparkselecttrailingicon.md) | — | 78.4 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title TextFieldWithDropdown
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TextFieldWithDropdown: [0.93, 0.50] radius: 8, color: #1a7f37
    TextFieldWithPrefixSuffixButton: [0.82, 0.74]
    TextFieldWithIcon: [0.75, 0.74]
    TextFieldMandatoryWithHelper +2 tied: [0.70, 0.74]
    TextFieldWithIconToggleButton: [0.52, 0.83]
    TextFieldWithIconButton: [0.48, 0.74]
    ShakeErrorExample: [0.37, 0.25]
    TextFieldWithButton: [0.35, 0.47]
    CounterComponentsExample: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [TextFieldWithPrefixSuffixButton](spark-catalog-textfieldwithprefixsuffixbutton.md) |
| 0.23 | 1 | [TextFieldWithIcon](spark-catalog-textfieldwithicon.md) |
| 0.24 | 3 | [TextFieldMandatoryWithHelper](spark-catalog-textfieldmandatorywithhelper.md), [TextFieldWithCounter](spark-catalog-textfieldwithcounter.md), [TextFieldWithState](spark-catalog-textfieldwithstate.md) |
| 0.26 | 1 | [TextFieldWithIconToggleButton](spark-catalog-textfieldwithicontogglebutton.md) |
| 0.27 | 1 | [TextFieldWithIconButton](spark-catalog-textfieldwithiconbutton.md) |
| 0.28 | 1 | [ShakeErrorExample](spark-catalog-shakeerrorexample.md) |
| 0.29 | 1 | [TextFieldWithButton](spark-catalog-textfieldwithbutton.md) |
| 0.32 | 1 | [CounterComponentsExample](spark-catalog-countercomponentsexample.md) |
| 0.32 | 1 | [CounterFormattedExample](spark-catalog-counterformattedexample.md) |
| 0.33 | 1 | [ShakeRetriggerExample](spark-catalog-shakeretriggerexample.md) |
| 0.34 | 1 | [CounterBasicExample](spark-catalog-counterbasicexample.md) |
| 0.34 | 1 | [PreviewFileTexts](spark-previewfiletexts.md) |
| 0.34 | 1 | [ChipInput](spark-catalog-chipinput.md) |
| 0.34 | 1 | [BasicPulseExample](spark-catalog-basicpulseexample.md) |
| 0.34 | 1 | [TextEditorUIView](../leboncoin-spark-ios/spark-texteditoruiview.md) |
| 0.34 | 3 | [PulseColorsExample](spark-catalog-pulsecolorsexample.md), [PulseShapesExample](spark-catalog-pulseshapesexample.md), [PulseTimingExample](spark-catalog-pulsetimingexample.md) |
| 0.34 | 1 | [ShakePresetsExample](spark-catalog-shakepresetsexample.md) |
| 0.34 | 1 | [CheckboxSample](spark-catalog-checkboxsample.md) |
| 0.35 | 2 | [FileUploadCustomButtonSamples](spark-fileuploadcustombuttonsamples.md), [FileUploadSamples](spark-fileuploadsamples.md) |
| 0.35 | 1 | [FileUploadWrapperSamples](spark-fileuploadwrappersamples.md) |
| 0.35 | 1 | [FileUploadMultipleSamples](spark-fileuploadmultiplesamples.md) |
| 0.36 | 1 | [DimItemView](../leboncoin-spark-ios/sparkdemo-dimitemview.md) |
| 0.36 | 1 | [LayoutSpacingItemView](../leboncoin-spark-ios/sparkdemo-layoutspacingitemview.md) |
| 0.36 | 1 | [FilePreviewStatesSamples](spark-filepreviewstatessamples.md) |
| 0.36 | 1 | [LabeledRadioButtonVerticalGroupExample](spark-catalog-labeledradiobuttonverticalgroupexample.md) |
| 0.36 | 1 | [Home](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-multiple-elements-home.md) |
| 0.36 | 1 | [UploadProgressErrorExample](spark-catalog-uploadprogresserrorexample.md) |
| 0.36 | 1 | [BorderItemView](../leboncoin-spark-ios/sparkdemo-borderitemview.md) |
| 0.36 | 1 | [ColorItemView](../leboncoin-spark-ios/sparkdemo-coloritemview.md) |
| 0.36 | 1 | [DialogDemo](../huntabyte-bits-ui/docs-dialogdemo.md) |
| 0.37 | 1 | [TextComposable · spark](spark-textcomposable.md) |
| 0.37 | 1 | [TypographyItemView](../leboncoin-spark-ios/sparkdemo-typographyitemview.md) |
| 0.37 | 1 | [TextComposable · spark-catalog](spark-catalog-textcomposable.md) |
| 0.37 | 2 | [ButtonCustomizationExample](spark-catalog-buttoncustomizationexample.md), [CustomButtonContentExample](spark-catalog-custombuttoncontentexample.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/textfields/TextFieldsExampleSourceUrl.kt`
- Read on 2026-12-02
- Fingerprint `5ca59d70aa78`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
