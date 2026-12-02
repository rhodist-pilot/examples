---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/AddonScope.kt:Button
name: Button
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 82.54
dimensions:
  accessibility: 0.8
  api-design: 0.85
  code-quality: 0.9511
  composition: 0.75
  dependencies: 1
  documentation: 0.6875
  i18n: 0.6667
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 0.8571
  versioning: null
findings: 9
failing:
  - button-name
  - color-tokens
  - composed-content
  - controlled-uncontrolled-support
  - few-runtime-dependencies
  - input-documentation
  - text-overflow-handling
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/buttons/Button.kt:BaseSparkButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/AddonScope.kt:TextFieldIconButton
  - acme/storefront#src/components/AppButton.vue:AppButton
  - acme/design-system#src/Button/Button.tsx:Button
  - acme/ios#Sources/AcmeUI/AcmeButton.swift:AcmeButton
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 93bbb898f0cf
---

# Button

[← all components](../../README.md) · 82.5 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Button"]{0.800, 0.857, 0.850, 0.688, 0.892, 0.333, 0.951, 1.000, 0.667, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 · 1 could not be checked | 80% |
| Design Token Compliance | 0.12 | 60% | 5 of 6 | 86% |
| API Design | 0.10 | 70% | 6 of 7 | 85% |
| Documentation | 0.10 | 70% | 5 of 7 | 69%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 95% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 67% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Button names | Accessibility | 0% | Every button has a name assistive technology can announce. | Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: text, onClick, modifier, enabled, icon, isLoading, interactionSource. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Color tokens | Design Token Compliance | 50% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |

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

9 elements, nested 5 deep: 1 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
MaterialButton                         clickable  ·  disabled="(dynamic)"  ·  2 styles
├─ Text                                text from prop  ·  1 styles
├─ Spacer                              when icon is provided
├─ Icon                                when icon is provided  ·  1 styles
└─ AnimatedVisibility
   └─ Row
      ├─ Spacer
      └─ Box
         └─ CircularProgressIndicator  1 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **MaterialButton** — Interactive, with no accessible name.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| AnimatedVisibility | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Button · spark: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseSparkButton: [0.82, 0.30]
    TextFieldIconButton: [0.79, 0.40]
    AppButton: [0.61, 0.10]
    Button · acme/react: [0.45, 0.74]
    AcmeButton: [0.35, 0.32]
    Button · AcmeButtonUIKit: [0.33, 0.57]
    Button · fixture/calibration-vue: [0.33, 0.86]
    Button · fixture/scoring-button-good: [0.08, 0.89]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.35 | 1 | [BaseSparkButton](spark-basesparkbutton.md) |
| 0.35 | 1 | [TextFieldIconButton](spark-textfieldiconbutton.md) |
| 0.37 | 1 | [AppButton](../acme-storefront/acme-storefront-appbutton.md) |
| 0.38 | 1 | [Button · @acme/react](../acme-design-system/acme-react-button.md) |
| 0.39 | 1 | [AcmeButton](../acme-ios/acmeui-acmebutton.md) |
| 0.39 | 1 | [Button · AcmeButtonUIKit](../acme-design-system/acmebuttonuikit-button.md) |
| 0.39 | 1 | [Button · @fixture/calibration-vue](../acme-design-system/fixture-calibration-vue-button.md) |
| 0.42 | 1 | [Button · @fixture/scoring-button-good](../acme-ui-components/fixture-scoring-button-good-button.md) |
| 0.42 | 1 | [IconButton](spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) |
| 0.42 | 1 | [TextLinkButton](spark-textlinkbutton.md) |
| 0.42 | 1 | [Button · @fixture/calibration-react](../acme-design-system/fixture-calibration-react-button.md) |
| 0.42 | 1 | [SparkIconButton](spark-sparkiconbutton.md) |
| 0.42 | 1 | [ProgressTrackerIndicatorUIControl](../leboncoin-spark-ios/spark-progresstrackerindicatoruicontrol.md) |
| 0.43 | 1 | [SparkButton](spark-sparkbutton.md) |
| 0.43 | 1 | [Button · @fixture/calibration-svelte4](../acme-design-system/fixture-calibration-svelte4-button.md) |
| 0.43 | 1 | [Button · acme-button](../acme-design-system/acme-button-button.md) |
| 0.43 | 2 | [Button · @fixture/calibration-lit](../acme-design-system/fixture-calibration-lit-button.md), [Button · @fixture/calibration-webcomponents](../acme-design-system/fixture-calibration-webcomponents-button.md) |
| 0.44 | 1 | [SparkNavigationDrawerItem](spark-sparknavigationdraweritem.md) |
| 0.44 | 1 | [UpNavigationIcon](spark-upnavigationicon.md) |
| 0.44 | 1 | [Button · @fixture/calibration-angular](../acme-design-system/fixture-calibration-angular-button.md) |
| 0.45 | 1 | [ChipUIView](../leboncoin-spark-ios/spark-chipuiview.md) |
| 0.45 | 1 | [SparkUIChip](../leboncoin-spark-ios/spark-sparkuichip.md) |
| 0.45 | 1 | [TextLinkUIView](../leboncoin-spark-ios/spark-textlinkuiview.md) |
| 0.45 | 1 | [SparkUIButton](../leboncoin-spark-ios/spark-sparkuibutton.md) |
| 0.45 | 1 | [DismissIcon](spark-dismissicon.md) |
| 0.45 | 1 | [Button · acme-button-views](../acme-design-system/acme-button-views-button.md) |
| 0.45 | 1 | [LargeFloatingActionButton](spark-largefloatingactionbutton.md) |
| 0.45 | 1 | [SparkSelectTrailingIcon](spark-sparkselecttrailingicon.md) |
| 0.45 | 1 | [SparkChip](spark-sparkchip.md) |
| 0.46 | 1 | [SparkNavigationRailItem](spark-sparknavigationrailitem.md) |
| 0.46 | 1 | [IconPickerItem](spark-catalog-iconpickeritem.md) |
| 0.46 | 2 | [FloatingActionButton](spark-floatingactionbutton.md), [SmallFloatingActionButton](spark-smallfloatingactionbutton.md) |
| 0.46 | 1 | [ClearButton](../leboncoin-spark-ios/sparkcomponentformfield-clearbutton.md) |
| 0.46 | 1 | [TabItemUIView](../leboncoin-spark-ios/spark-tabitemuiview.md) |
| 0.46 | 1 | [ConfigedCheckbox](spark-catalog-configedcheckbox.md) |
| 0.46 | 1 | [SparkChipSelectable](spark-sparkchipselectable.md) |
| 0.46 | 2 | [IconButtonContrast](spark-iconbuttoncontrast.md), [IconButtonGhost](spark-iconbuttonghost.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/textfields/AddonScope.kt`
- Read on 2026-12-02
- Fingerprint `93bbb898f0cf`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
