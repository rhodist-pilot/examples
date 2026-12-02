---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/text/TextLink.kt:TextLink
name: TextLink
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 70.35
dimensions:
  accessibility: 1
  api-design: 0.6786
  code-quality: 0.9889
  composition: 0.75
  dependencies: 1
  documentation: 0.5
  i18n: 0
  performance: 0.3334
  resilience: 0.75
  security: 1
  testing: 0.8923
  token-compliance: 0.2222
  versioning: null
findings: 13
failing:
  - color-tokens
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - error-containment
  - few-inputs
  - few-runtime-dependencies
  - input-documentation
  - locale-aware-formatting
  - typography-tokens
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark-core/src/commonMain/kotlin/com/adevinta/spark/components/text/Text.kt:Text
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/text/TextLink.kt:TextLinkButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/IconButtonFilled.kt:IconButtonFilled
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/IconButtonOutlined.kt:IconButtonOutlined
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/IconButtonTinted.kt:IconButtonTinted
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 307e35d6c86a
---

# TextLink

[← all components](../../README.md) · 70.3 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title TextLink
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["TextLink"]{1.000, 0.222, 0.679, 0.500, 0.892, 0.333, 0.989, 1.000, 0.000, 0.750, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 3 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 3 | 22%, below threshold |
| API Design | 0.10 | 70% | 4 of 6 | 68%, below threshold |
| Documentation | 0.10 | 70% | 3 of 7 | 50%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 99% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 2 of 3 | 75% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 20 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Typography tokens | Design Token Compliance | 0% | Every typography value that a design token could carry comes from one. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Input documentation | Documentation | 50% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: color, fontSize, fontStyle, fontWeight, fontFamily, letterSpacing, textDecoration, textAlign, lineHeight, inlineContent. |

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

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SparkText  clickable onClick  ·  onClick="(dynamic)"  ·  12 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **SparkText** — Interactive, with no accessible name.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SparkText](spark-core-sparktext.md) | — | 54.0 |

## How it compares

```mermaid
quadrantChart
    title TextLink
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TextLink: [0.93, 0.50] radius: 8, color: #1a7f37
    Text: [0.82, 0.17]
    TextLinkButton: [0.78, 0.61]
    IconButtonFilled +2 tied: [0.47, 0.89]
    IconButtonContrast +1 tied: [0.46, 0.90]
    ConfiguredChip: [0.25, 0.43]
    NavigationRailItem: [0.15, 0.83]
    SparkButtonBoost: [0.10, 0.83]
    RouteToRebrandedIconButton: [0.08, 0.74]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.35 | 1 | [Text](spark-core-text.md) |
| 0.36 | 1 | [TextLinkButton](spark-textlinkbutton.md) |
| 0.39 | 3 | [IconButtonFilled](spark-iconbuttonfilled.md), [IconButtonOutlined](spark-iconbuttonoutlined.md), [IconButtonTinted](spark-iconbuttontinted.md) |
| 0.39 | 2 | [IconButtonContrast](spark-iconbuttoncontrast.md), [IconButtonGhost](spark-iconbuttonghost.md) |
| 0.41 | 1 | [ConfiguredChip](spark-catalog-configuredchip.md) |
| 0.42 | 1 | [NavigationRailItem](spark-navigationrailitem.md) |
| 0.42 | 1 | [SparkButtonBoost](spark-sparkbuttonboost.md) |
| 0.42 | 1 | [RouteToRebrandedIconButton](spark-routetorebrandediconbutton.md) |
| 0.42 | 1 | [SparkNavigationRailItem](spark-sparknavigationrailitem.md) |
| 0.42 | 1 | [Tab](spark-tab.md) |
| 0.42 | 1 | [LargeFloatingActionButton](spark-largefloatingactionbutton.md) |
| 0.43 | 1 | [SparkButtonContrast](spark-sparkbuttoncontrast.md) |
| 0.43 | 1 | [ButtonTinted](spark-buttontinted.md) |
| 0.43 | 1 | [SparkNavigationDrawerItem](spark-sparknavigationdraweritem.md) |
| 0.43 | 1 | [NavigationDrawerItem](spark-navigationdraweritem.md) |
| 0.43 | 2 | [FloatingActionButton](spark-floatingactionbutton.md), [SmallFloatingActionButton](spark-smallfloatingactionbutton.md) |
| 0.43 | 1 | [SparkText](spark-core-sparktext.md) |
| 0.44 | 1 | [SparkButtonAi](spark-sparkbuttonai.md) |
| 0.44 | 1 | [SparkButton](spark-sparkbutton.md) |
| 0.44 | 2 | [SparkButtonPrimary](spark-sparkbuttonprimary.md), [SparkButtonSecondary](spark-sparkbuttonsecondary.md) |
| 0.44 | 2 | [Checkbox](spark-checkbox.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.44 | 1 | [ButtonFilled](spark-buttonfilled.md) |
| 0.44 | 2 | [ButtonContrast](spark-buttoncontrast.md), [ButtonGhost](spark-buttonghost.md) |
| 0.45 | 1 | [SparkButtonSuccess](spark-sparkbuttonsuccess.md) |
| 0.45 | 1 | [SparkButtonTertiary](spark-sparkbuttontertiary.md) |
| 0.45 | 1 | [ChipSelectable](spark-chipselectable.md) |
| 0.45 | 1 | [SparkButtonGhost](spark-sparkbuttonghost.md) |
| 0.45 | 2 | [RadioButton](spark-radiobutton.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) |
| 0.45 | 1 | [ColorSteppers](../ant-design-ant-design/antd-colorsteppers.md) |
| 0.46 | 1 | [ButtonOutlined](spark-buttonoutlined.md) |
| 0.46 | 1 | [Card](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-card.md) |
| 0.46 | 1 | [IconButton](spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/text/TextLink.kt`
- Read on 2026-12-02
- Fingerprint `307e35d6c86a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
