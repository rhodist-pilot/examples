---
component: leboncoin/spark-ios#Modules/Components/SegmentedGauge/Sources/Core/View/SwiftUI/SparkSegmentedGauge.swift:SparkSegmentedGauge
name: SparkSegmentedGauge
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 70.73
dimensions:
  accessibility: null
  api-design: 0.6911
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.7597
  i18n: null
  performance: 1
  resilience: 0.5556
  security: 1
  testing: 0.8
  token-compliance: 0.2308
  versioning: 1
findings: 9
failing:
  - color-tokens
  - composed-content
  - edge-case-coverage
  - element-access
  - input-defaults
  - spacing-tokens
  - style-overrides
  - typography-tokens
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Tag/Sources/Core/View/SwiftUI/SparkTag.swift:SparkTag
  - leboncoin/spark-ios#Modules/Components/Divider/Sources/Core/View/SwiftUI/SparkDivider.swift:SparkDivider
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Main/ConfigurationItemView.swift:ConfigurationItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Main/ItemConfigurationView.swift:ItemConfigurationView
  - leboncoin/spark-ios#Modules/Components/Tab/Sources/Core/View/SwiftUI/Internal/SparkTabItemRenderer.swift:SparkTabItemRenderer
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 9ff5c687fcb2
---

# SparkSegmentedGauge

[← all components](../../README.md) · 70.7 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkSegmentedGauge
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["SparkSegmentedGauge"]{0.231, 0.691, 0.760, 0.800, 1.000, 1.000, 1.000, 0.556, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 2 of 5 | 23%, below threshold |
| API Design | 0.10 | 70% | 2 of 4 | 69%, below threshold |
| Documentation | 0.10 | 70% | 5 of 6 | 76% |
| Testing | 0.12 | 60% | 3 of 4 | 80% |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 56% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Typography tokens | Design Token Compliance | 0% | Every typography value that a design token could carry comes from one. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Input defaults | API Design | 56% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SparkVStack  accessibilityIdentifier="(dynamic)"  ·  accessibilityElement="combine"  ·  2 styles
├─ self      2 styles
└─ self
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SparkVStack](sparkcommon-sparkvstack.md) | — | 69.5 |

## How it compares

```mermaid
quadrantChart
    title SparkSegmentedGauge
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkSegmentedGauge: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkTag: [0.82, 0.36]
    SparkDivider: [0.65, 0.71]
    ConfigurationItemView +1 tied: [0.46, 0.80]
    SparkTabItemRenderer: [0.30, 0.58]
    Snackbar: [0.30, 0.49]
    DividerView: [0.12, 0.68]
    RatingDisplayView: [0.11, 0.90]
    SparkAwarenessCard: [0.08, 0.42]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [SparkTag](sparkcomponenttag-sparktag.md) |
| 0.25 | 1 | [SparkDivider](sparkcomponentdivider-sparkdivider.md) |
| 0.28 | 2 | [ConfigurationItemView](sparkdemo-configurationitemview.md), [ItemConfigurationView](sparkdemo-itemconfigurationview.md) |
| 0.31 | 1 | [SparkTabItemRenderer](sparkcomponenttab-sparktabitemrenderer.md) |
| 0.31 | 1 | [Snackbar](sparkcomponentsnackbar-snackbar.md) |
| 0.34 | 1 | [DividerView](sparkcomponentdivider-dividerview.md) |
| 0.34 | 1 | [RatingDisplayView](sparkcomponentrating-ratingdisplayview.md) |
| 0.34 | 1 | [SparkAwarenessCard](sparkcomponentcard-sparkawarenesscard.md) |
| 0.35 | 1 | [TagView](sparkcomponenttag-tagview.md) |
| 0.35 | 1 | [IconView](sparkcomponenticon-iconview.md) |
| 0.35 | 1 | [Avatar](../acme-design-system/acme-react-avatar.md) |
| 0.35 | 1 | [SparkProgressBar](sparkcomponentprogressbar-sparkprogressbar.md) |
| 0.36 | 1 | [SparkBadge](sparkcomponentbadge-sparkbadge.md) |
| 0.36 | 1 | [SparkSpinner](sparkcomponentspinner-sparkspinner.md) |
| 0.36 | 1 | [SpinnerView](sparkcomponentspinner-spinnerview.md) |
| 0.36 | 3 | [Layout.Content](../ant-design-ant-design/antd-layout-content.md), [Layout.Footer](../ant-design-ant-design/antd-layout-footer.md), [Layout.Header](../ant-design-ant-design/antd-layout-header.md) |
| 0.37 | 1 | [WaFormatDate](../shoelace-style-webawesome/awesome-me-webawesome-waformatdate.md) |
| 0.37 | 1 | [RadioButtonView](sparkcomponentradiobutton-radiobuttonview.md) |
| 0.38 | 1 | [Tag](../acme-design-system/acmetag-tag.md) |
| 0.38 | 3 | [CheckboxProvider](../radix-ui-primitives/radix-ui-react-checkbox-checkboxprovider.md), [RadioProvider](../radix-ui-primitives/radix-ui-react-radio-group-radioprovider.md), [SwitchProvider](../radix-ui-primitives/radix-ui-react-switch-switchprovider.md) |
| 0.39 | 1 | [WaRelativeTime](../shoelace-style-webawesome/awesome-me-webawesome-warelativetime.md) |
| 0.39 | 1 | [ButtonView](sparkcomponentbutton-buttonview.md) |
| 0.39 | 1 | [SnackbarView](sparkcomponentsnackbar-snackbarview.md) |
| 0.39 | 1 | [WaFormatNumber](../shoelace-style-webawesome/awesome-me-webawesome-waformatnumber.md) |
| 0.39 | 1 | [SliderThumbProvider](../radix-ui-primitives/radix-ui-react-slider-sliderthumbprovider.md) |
| 0.40 | 1 | [CalendarSpreadPropsTest](../sveltejs-kit/tests-calendarspreadpropstest.md) |
| 0.40 | 1 | [BadgeView](sparkcomponentbadge-badgeview.md) |
| 0.40 | 1 | [WaQrCode](../shoelace-style-webawesome/awesome-me-webawesome-waqrcode.md) |
| 0.40 | 1 | [DemoContainer](../huntabyte-bits-ui/docs-democontainer.md) |
| 0.40 | 1 | [SparkProgressBarIndeterminate](sparkcomponentprogressbar-sparkprogressbarindeterminate.md) |
| 0.40 | 1 | [TextLinkView](sparkcomponenttextlink-textlinkview.md) |
| 0.40 | 1 | [ChipView](sparkcomponentchip-chipview.md) |
| 0.40 | 1 | [Time](../tusen-ai-naive-ui/naive-ui-time.md) |
| 0.40 | 1 | [ComboboxOptions](../tailwindlabs-headlessui/headlessui-react-comboboxoptions.md) |
| 0.40 | 1 | [Table.Header](../leboncoin-spark-web/spark-ui-components-table-header.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/SegmentedGauge/Sources/Core/View/SwiftUI/SparkSegmentedGauge.swift`
- Read on 2026-12-02
- Fingerprint `9ff5c687fcb2`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
