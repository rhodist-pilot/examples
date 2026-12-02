---
component: leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/toggles/SwitchExamples.kt:SwitchPair
name: SwitchPair
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 66.23
dimensions:
  accessibility: 0.75
  api-design: 0.6429
  code-quality: 1
  composition: 0.5
  dependencies: 1
  documentation: 0.375
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - form-field-name
  - input-defaults
  - input-documentation
  - style-overrides
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/Switch.kt:SparkSwitch
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/Switch.kt:SwitchLabelled
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/AddonScope.kt:TextFieldIconToggleButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/Switch.kt:Standalone
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/Switch.kt:Switch
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 8460e8dde913
---

# SwitchPair

[← all components](../../README.md) · 66.2 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title SwitchPair
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SwitchPair"]{0.750, 1.000, 0.643, 0.375, 0.000, 0.333, 1.000, 1.000, 1.000, 0.500, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 5 · 1 could not be checked | 75%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 6 | 64%, below threshold |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 50% |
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
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: checked, icons, onCheckedChange. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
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

2 elements, nested 1 deep: 2 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Switch  toggleableState="(dynamic)"  ·  disabled="false"
Switch  toggleableState="(dynamic)"  ·  disabled="true"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **Switch** — Interactive, with no accessible name.
- (!) **Switch** — Responds to pointer input but not to the keyboard.
- (!) **Switch** — Interactive, with no accessible name.
- (!) **Switch** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SwitchPair
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SwitchPair: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkSwitch: [0.82, 0.76]
    SwitchLabelled: [0.36, 0.88]
    TextFieldIconToggleButton: [0.31, 0.69]
    Standalone · spark +1 tied: [0.28, 0.90]
    IconToggleButtonContrast +4 tied: [0.21, 0.90]
    ColorAlphaInput +1 tied: [0.11, 0.42]
    ConfiguredSwitch: [0.08, 0.55]
    IconToggleButton: [0.08, 0.82]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [SparkSwitch](spark-sparkswitch.md) |
| 0.34 | 1 | [SwitchLabelled](spark-switchlabelled.md) |
| 0.35 | 1 | [TextFieldIconToggleButton](spark-textfieldicontogglebutton.md) |
| 0.35 | 2 | [Standalone · spark](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md), [Switch](spark-switch.md) |
| 0.37 | 5 | [IconToggleButtonContrast](spark-icontogglebuttoncontrast.md), [IconToggleButtonFilled](spark-icontogglebuttonfilled.md), [IconToggleButtonGhost](spark-icontogglebuttonghost.md), [IconToggleButtonOutlined](spark-icontogglebuttonoutlined.md), [IconToggleButtonTinted](spark-icontogglebuttontinted.md) |
| 0.39 | 2 | [ColorAlphaInput](../ant-design-ant-design/antd-coloralphainput.md), [ColorHexInput](../ant-design-ant-design/antd-colorhexinput.md) |
| 0.40 | 1 | [ConfiguredSwitch](spark-catalog-configuredswitch.md) |
| 0.40 | 1 | [IconToggleButton](spark-icontogglebutton.md) |
| 0.40 | 1 | [SwitchTrigger](../radix-ui-primitives/radix-ui-react-switch-switchtrigger.md) |
| 0.41 | 1 | [Transfer.Search](../ant-design-ant-design/antd-transfer-search.md) |
| 0.42 | 2 | [ScrollingList.NextButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-nextbutton.md), [ScrollingList.PrevButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-prevbutton.md) |
| 0.42 | 2 | [FilledIconToggleButton](spark-filledicontogglebutton.md), [FilledTonalIconToggleButton](spark-filledtonalicontogglebutton.md) |
| 0.42 | 1 | [HiddenInput](../huntabyte-bits-ui/bits-ui-hiddeninput.md) |
| 0.42 | 1 | [ColorClear](../ant-design-ant-design/antd-colorclear.md) |
| 0.42 | 1 | [Toggle](../acme-design-system/fixture-feature-angular-host-toggle.md) |
| 0.42 | 1 | [OutlinedIconToggleButton](spark-outlinedicontogglebutton.md) |
| 0.42 | 1 | [IconButtonBellShakeScenario](spark-catalog-iconbuttonbellshakescenario.md) |
| 0.43 | 1 | [ConfiguredRadioButton](spark-catalog-configuredradiobutton.md) |
| 0.43 | 1 | [SparkRadioButton](../leboncoin-spark-ios/sparkcomponentselectioncontrols-sparkradiobutton.md) |
| 0.43 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.43 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.43 | 1 | [SparkCheckbox](../leboncoin-spark-ios/sparkcomponentselectioncontrols-sparkcheckbox.md) |
| 0.43 | 2 | [FileUpload.ItemDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.43 | 2 | [ColorHsbInput](../ant-design-ant-design/antd-colorhsbinput.md), [ColorRgbInput](../ant-design-ant-design/antd-colorrgbinput.md) |
| 0.43 | 1 | [SparkToggle](../leboncoin-spark-ios/sparkcomponentselectioncontrols-sparktoggle.md) |
| 0.43 | 1 | [ConfigedCheckbox](spark-catalog-configedcheckbox.md) |
| 0.43 | 1 | [Card](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-card.md) |
| 0.43 | 2 | [RadioButton](spark-radiobutton.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) |
| 0.43 | 1 | [TextArea](../ant-design-x/ant-design-x-textarea.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/toggles/SwitchExamples.kt`
- Read on 2026-12-02
- Fingerprint `8460e8dde913`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
