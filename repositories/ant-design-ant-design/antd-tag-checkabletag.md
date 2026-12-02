---
component: ant-design/ant-design#components/tag/CheckableTag.tsx:Tag.CheckableTag
name: Tag.CheckableTag
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 78.56
dimensions:
  accessibility: 0.88
  api-design: 0.7875
  code-quality: 1
  composition: 0.8
  dependencies: 1
  documentation: 0.1714
  i18n: 1
  performance: 0.5
  resilience: 0.3333
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - changelog
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-runtime-dependencies
  - form-integration
  - input-defaults
  - input-documentation
  - null-tolerance
  - semantic-elements
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - react-component/switch#es/index.js:Switch
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/tab/Tab.kt:Tab
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/toggles/CheckboxConfigurator.kt:ConfigedCheckbox
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/Switch.kt:SwitchLabelled
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/CheckBox.kt:CheckboxLabelled
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 80e1e5e8972f
---

# Tag.CheckableTag

[← all components](../../README.md) · 78.6 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Tag.CheckableTag
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Tag.CheckableTag"]{0.880, 1.000, 0.787, 0.171, 0.800, 0.500, 1.000, 1.000, 1.000, 0.333, 0.800, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 7 of 8 | 88% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 7 | 79% |
| Documentation | 0.10 | 70% | 1 of 6 | 17%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 33%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 4 | 80% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input documentation | Documentation | 10% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, style, children, icon, onChange, onClick, onKeyDown, disabled. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Missing optional inputs | Resilience & Error Handling | 33% | Every optional input can be left out without breaking the component. | Add defensive access for the 6 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 1 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
span            text from prop  ·  onKeyDown  ·  role="checkbox"  ·  aria-checked="(dynamic)"  ·  aria-disabled="(dynamic)"
└─ span         text from prop
   └─ children  text from prop  ·  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Tag.CheckableTag
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Tag.CheckableTag: [0.93, 0.50] radius: 8, color: #1a7f37
    Switch · rc-component/switch: [0.82, 0.35]
    Tab: [0.58, 0.78]
    ConfigedCheckbox: [0.56, 0.26]
    SwitchLabelled: [0.49, 0.82]
    CheckboxLabelled: [0.44, 0.79]
    IconButton: [0.35, 0.73]
    ColorClear: [0.13, 0.10]
    Card · spark: [0.08, 0.85]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.44 | 1 | [Switch · @rc-component/switch](../react-component-switch/rc-component-switch-switch.md) |
| 0.45 | 1 | [Tab](../leboncoin-spark-android/spark-tab.md) |
| 0.45 | 1 | [ConfigedCheckbox](../leboncoin-spark-android/spark-catalog-configedcheckbox.md) |
| 0.46 | 1 | [SwitchLabelled](../leboncoin-spark-android/spark-switchlabelled.md) |
| 0.46 | 1 | [CheckboxLabelled](../leboncoin-spark-android/spark-checkboxlabelled.md) |
| 0.46 | 1 | [IconButton](../leboncoin-spark-android/spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |
| 0.47 | 1 | [ColorClear](antd-colorclear.md) |
| 0.47 | 1 | [Card · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-card.md) |
| 0.47 | 1 | [Switch · antd](antd-switch.md) |
| 0.48 | 1 | [ConfiguredRadioButton](../leboncoin-spark-android/spark-catalog-configuredradiobutton.md) |
| 0.48 | 2 | [FilledIconButton](../leboncoin-spark-android/spark-fillediconbutton.md), [FilledTonalIconButton](../leboncoin-spark-android/spark-filledtonaliconbutton.md) |
| 0.48 | 1 | [SparkNavigationDrawerItem](../leboncoin-spark-android/spark-sparknavigationdraweritem.md) |
| 0.48 | 1 | [OutlinedIconButton](../leboncoin-spark-android/spark-outlinediconbutton.md) |
| 0.48 | 1 | [Card · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-card.md) |
| 0.48 | 1 | [SegmentWrapper](../leboncoin-spark-android/spark-segmentwrapper.md) |
| 0.49 | 1 | [RadioButtonLabelled](../leboncoin-spark-android/spark-radiobuttonlabelled.md) |
| 0.49 | 1 | [SparkTab](../leboncoin-spark-android/spark-sparktab.md) |
| 0.49 | 1 | [FloatButtonGroup](antd-floatbuttongroup.md) |
| 0.49 | 1 | [DropdownMenuItem](../leboncoin-spark-android/spark-dropdownmenuitem.md) |
| 0.49 | 1 | [SparkCheckbox](../leboncoin-spark-android/spark-sparkcheckbox.md) |
| 0.49 | 1 | [ConfiguredSwitch](../leboncoin-spark-android/spark-catalog-configuredswitch.md) |
| 0.49 | 1 | [Chip](../acme-design-system/fixture-feature-npm-peers-chip.md) |
| 0.49 | 1 | [SparkChipSelectable](../leboncoin-spark-android/spark-sparkchipselectable.md) |
| 0.49 | 1 | [NavigationRailItem](../leboncoin-spark-android/spark-navigationrailitem.md) |
| 0.49 | 1 | [Affix](antd-affix.md) |
| 0.50 | 1 | [IconToggleButton](../leboncoin-spark-android/spark-icontogglebutton.md) |
| 0.50 | 1 | [SparkChip](../leboncoin-spark-android/spark-sparkchip.md) |
| 0.50 | 1 | [SparkButtonContrast](../leboncoin-spark-android/spark-sparkbuttoncontrast.md) |
| 0.50 | 1 | [NavigationDrawerItem](../leboncoin-spark-android/spark-navigationdraweritem.md) |
| 0.50 | 1 | [SparkNavigationRailItem](../leboncoin-spark-android/spark-sparknavigationrailitem.md) |
| 0.51 | 1 | [ButtonFilled](../leboncoin-spark-android/spark-buttonfilled.md) |
| 0.51 | 1 | [Checkbox](../acme-design-system/acme-react-checkbox.md) |
| 0.51 | 1 | [SwitchInput](../leboncoin-spark-web/spark-ui-components-switchinput.md) |
| 0.51 | 1 | [Card · spark](../leboncoin-spark-android/spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-card.md) |
| 0.51 | 2 | [SparkButtonPrimary](../leboncoin-spark-android/spark-sparkbuttonprimary.md), [SparkButtonSecondary](../leboncoin-spark-android/spark-sparkbuttonsecondary.md) |
| 0.51 | 2 | [FilledIconToggleButton](../leboncoin-spark-android/spark-filledicontogglebutton.md), [FilledTonalIconToggleButton](../leboncoin-spark-android/spark-filledtonalicontogglebutton.md) |
| 0.51 | 1 | [SparkButtonAi](../leboncoin-spark-android/spark-sparkbuttonai.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/tag/CheckableTag.tsx`
- Read on 2026-12-02
- Fingerprint `80e1e5e8972f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
