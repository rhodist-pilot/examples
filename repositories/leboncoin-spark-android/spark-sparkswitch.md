---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/Switch.kt:SparkSwitch
name: SparkSwitch
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 83.07
dimensions:
  accessibility: 0.7895
  api-design: 0.9125
  code-quality: 0.942
  composition: 0.8
  dependencies: 1
  documentation: 0.4375
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - few-runtime-dependencies
  - form-field-name
  - input-documentation
  - small-files
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/toggles/SwitchExamples.kt:SwitchPair
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/AddonScope.kt:TextFieldIconToggleButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/Switch.kt:Standalone
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/Switch.kt:Switch
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/Switch.kt:SwitchLabelled
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: c2ec312e04f5
---

# SparkSwitch

[← all components](../../README.md) · 83.1 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title SparkSwitch
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SparkSwitch"]{0.789, 1.000, 0.912, 0.438, 0.892, 0.333, 0.942, 1.000, 1.000, 0.800, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 | 79%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 6 of 7 | 91% |
| Documentation | 0.10 | 70% | 3 of 7 | 44%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 94% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 4 | 80% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: checked, onCheckedChange, modifier, enabled, intent, icons, interactionSource. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| File size | Code Quality | 65% | The component is small enough to read in one sitting. | The component is 509 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Usage examples | Documentation | 67% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 2 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
MaterialSwitch  toggleableState="(dynamic)"  ·  disabled="(dynamic)"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **MaterialSwitch** — Interactive, with no accessible name.
- (!) **MaterialSwitch** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [SwitchLabelled](spark-switchlabelled.md) | 89.5 |
| [Standalone](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md) | 90.8 |
| [Switch](spark-switch.md) | 90.8 |

## How it compares

```mermaid
quadrantChart
    title SparkSwitch
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkSwitch: [0.93, 0.50] radius: 8, color: #1a7f37
    SwitchPair: [0.82, 0.10]
    TextFieldIconToggleButton: [0.74, 0.38]
    Standalone · spark +1 tied: [0.60, 0.68]
    SwitchLabelled: [0.58, 0.65]
    IconToggleButtonContrast +4 tied: [0.54, 0.68]
    IconToggleButton: [0.25, 0.57]
    FilledIconToggleButton +1 tied: [0.08, 0.57]
    OutlinedIconToggleButton: [0.08, 0.59]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [SwitchPair](spark-catalog-switchpair.md) |
| 0.24 | 1 | [TextFieldIconToggleButton](spark-textfieldicontogglebutton.md) |
| 0.26 | 2 | [Standalone · spark](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md), [Switch](spark-switch.md) |
| 0.26 | 1 | [SwitchLabelled](spark-switchlabelled.md) |
| 0.26 | 5 | [IconToggleButtonContrast](spark-icontogglebuttoncontrast.md), [IconToggleButtonFilled](spark-icontogglebuttonfilled.md), [IconToggleButtonGhost](spark-icontogglebuttonghost.md), [IconToggleButtonOutlined](spark-icontogglebuttonoutlined.md), [IconToggleButtonTinted](spark-icontogglebuttontinted.md) |
| 0.30 | 1 | [IconToggleButton](spark-icontogglebutton.md) |
| 0.33 | 2 | [FilledIconToggleButton](spark-filledicontogglebutton.md), [FilledTonalIconToggleButton](spark-filledtonalicontogglebutton.md) |
| 0.33 | 1 | [OutlinedIconToggleButton](spark-outlinedicontogglebutton.md) |
| 0.36 | 1 | [Card](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-card.md) |
| 0.37 | 1 | [NavigationRailItem](spark-navigationrailitem.md) |
| 0.38 | 2 | [Checkbox](spark-checkbox.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.38 | 2 | [RadioButton](spark-radiobutton.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) |
| 0.38 | 1 | [ConfiguredSwitch](spark-catalog-configuredswitch.md) |
| 0.39 | 1 | [ConfiguredChip](spark-catalog-configuredchip.md) |
| 0.39 | 1 | [SparkNavigationRailItem](spark-sparknavigationrailitem.md) |
| 0.40 | 1 | [IconButton](spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |
| 0.40 | 1 | [RangeSlider](spark-rangeslider.md) |
| 0.40 | 1 | [ColorClear](../ant-design-ant-design/antd-colorclear.md) |
| 0.40 | 1 | [SwitchTrigger](../radix-ui-primitives/radix-ui-react-switch-switchtrigger.md) |
| 0.40 | 2 | [ColorAlphaInput](../ant-design-ant-design/antd-coloralphainput.md), [ColorHexInput](../ant-design-ant-design/antd-colorhexinput.md) |
| 0.40 | 1 | [SparkRadioButton · SparkComponentSelectionControls](../leboncoin-spark-ios/sparkcomponentselectioncontrols-sparkradiobutton.md) |
| 0.40 | 1 | [SparkCheckbox · SparkComponentSelectionControls](../leboncoin-spark-ios/sparkcomponentselectioncontrols-sparkcheckbox.md) |
| 0.40 | 1 | [Nudger](spark-nudger.md) |
| 0.40 | 1 | [Tab](spark-tab.md) |
| 0.41 | 1 | [SparkRadioButton · spark](spark-sparkradiobutton.md) |
| 0.41 | 1 | [SparkCheckbox · spark](spark-sparkcheckbox.md) |
| 0.41 | 2 | [InputForm](spark-inputform.md), [NudgerForm](spark-nudgerform.md) |
| 0.41 | 1 | [Toggle](../acme-design-system/fixture-feature-angular-host-toggle.md) |
| 0.41 | 1 | [SparkToggle](../leboncoin-spark-ios/sparkcomponentselectioncontrols-sparktoggle.md) |
| 0.41 | 1 | [SparkButtonContrast](spark-sparkbuttoncontrast.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/toggles/Switch.kt`
- Read on 2026-12-02
- Fingerprint `c2ec312e04f5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
