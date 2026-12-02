---
component: leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/toggles/SwitchConfigurator.kt:ConfiguredSwitch
name: ConfiguredSwitch
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 69.16
dimensions:
  accessibility: 0.75
  api-design: 0.875
  code-quality: 1
  composition: 0.6
  dependencies: 1
  documentation: 0.375
  i18n: 0.6667
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-runtime-dependencies
  - form-field-name
  - form-integration
  - input-documentation
  - test-existence
  - text-overflow-handling
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/toggles/RadioButtonConfigurator.kt:ConfiguredRadioButton
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/toggles/CheckboxConfigurator.kt:ConfigedCheckbox
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/navigation/NavigationRailItem.kt:SparkNavigationRailItem
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/navigation/NavigationRailItem.kt:NavigationRailItem
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/chips/ChipsConfigurator.kt:ConfiguredChip
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: bef8ca798887
---

# ConfiguredSwitch

[← all components](../../README.md) · 69.2 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title ConfiguredSwitch
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ConfiguredSwitch"]{0.750, 1.000, 0.875, 0.375, 0.000, 0.333, 1.000, 1.000, 0.667, 1.000, 0.600, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 5 · 1 could not be checked | 75%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 6 of 7 | 88% |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 67% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 60% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 19 runtime dependencies against a threshold of 3. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, label, onClick, checked, icons, isEnabled, verticalAlignment. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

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

3 elements, nested 2 deep: 1 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SwitchLabelled  when label.isNullOrBlank().not() is true  ·  disabled="(dynamic)"  ·  toggleableState="(dynamic)"  ·  1 styles
└─ Text         text from prop
Switch          when label.isNullOrBlank().not() is false  ·  disabled="(dynamic)"  ·  toggleableState="(dynamic)"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **Switch** — Interactive, with no accessible name.
- (!) **Switch** — Responds to pointer input but not to the keyboard.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SwitchLabelled](spark-switchlabelled.md) | — | 89.5 |

## How it compares

```mermaid
quadrantChart
    title ConfiguredSwitch
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ConfiguredSwitch: [0.93, 0.50] radius: 8, color: #1a7f37
    ConfiguredRadioButton: [0.82, 0.50]
    ConfigedCheckbox: [0.79, 0.52]
    SparkNavigationRailItem: [0.68, 0.80]
    NavigationRailItem: [0.32, 0.85]
    ConfiguredChip: [0.20, 0.45]
    SparkSwitch: [0.11, 0.74]
    IconToggleButtonContrast +4 tied: [0.10, 0.90]
    Standalone · spark +1 tied: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.34 | 1 | [ConfiguredRadioButton](spark-catalog-configuredradiobutton.md) |
| 0.34 | 1 | [ConfigedCheckbox](spark-catalog-configedcheckbox.md) |
| 0.35 | 1 | [SparkNavigationRailItem](spark-sparknavigationrailitem.md) |
| 0.37 | 1 | [NavigationRailItem](spark-navigationrailitem.md) |
| 0.37 | 1 | [ConfiguredChip](spark-catalog-configuredchip.md) |
| 0.38 | 1 | [SparkSwitch](spark-sparkswitch.md) |
| 0.38 | 5 | [IconToggleButtonContrast](spark-icontogglebuttoncontrast.md), [IconToggleButtonFilled](spark-icontogglebuttonfilled.md), [IconToggleButtonGhost](spark-icontogglebuttonghost.md), [IconToggleButtonOutlined](spark-icontogglebuttonoutlined.md), [IconToggleButtonTinted](spark-icontogglebuttontinted.md) |
| 0.38 | 2 | [Standalone · spark](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md), [Switch · spark](spark-switch.md) |
| 0.39 | 2 | [RadioButton](spark-radiobutton.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) |
| 0.39 | 2 | [Checkbox](spark-checkbox.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.40 | 1 | [TableSelectionCheckbox](../leboncoin-spark-web/spark-ui-components-tableselectioncheckbox.md) |
| 0.40 | 1 | [Tab](spark-tab.md) |
| 0.40 | 1 | [SwitchPair](spark-catalog-switchpair.md) |
| 0.40 | 1 | [Close](../tusen-ai-naive-ui/naive-ui-close.md) |
| 0.41 | 1 | [TextLinkButton](spark-textlinkbutton.md) |
| 0.41 | 1 | [RouteToRebrandedIconButton](spark-routetorebrandediconbutton.md) |
| 0.41 | 1 | [SparkButton](spark-sparkbutton.md) |
| 0.41 | 1 | [SparkRadioButton](spark-sparkradiobutton.md) |
| 0.41 | 3 | [IconButtonFilled](spark-iconbuttonfilled.md), [IconButtonOutlined](spark-iconbuttonoutlined.md), [IconButtonTinted](spark-iconbuttontinted.md) |
| 0.41 | 2 | [IconButtonContrast](spark-iconbuttoncontrast.md), [IconButtonGhost](spark-iconbuttonghost.md) |
| 0.41 | 1 | [IconButton](spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |
| 0.41 | 1 | [SparkTab](spark-sparktab.md) |
| 0.41 | 1 | [Switch · @acme/react](../acme-design-system/acme-react-switch.md) |
| 0.41 | 1 | [SparkIconToggleButton](spark-sparkicontogglebutton.md) |
| 0.41 | 2 | [ScrollingList.NextButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-nextbutton.md), [ScrollingList.PrevButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-prevbutton.md) |
| 0.41 | 1 | [IconToggleButton](spark-icontogglebutton.md) |
| 0.42 | 1 | [SparkNavigationDrawerItem](spark-sparknavigationdraweritem.md) |
| 0.42 | 1 | [StatisticNumber](../ant-design-ant-design/antd-statisticnumber.md) |
| 0.42 | 1 | [SparkUIIcon](../leboncoin-spark-ios/spark-sparkuiicon.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/toggles/SwitchConfigurator.kt`
- Read on 2026-12-02
- Fingerprint `bef8ca798887`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
