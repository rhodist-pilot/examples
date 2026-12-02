---
component: leboncoin/spark-ios#Modules/Components/SegmentedControl/Sources/Core/View/Internal/SparkSegmentedControlItemAccessibilityRenderer.swift:SparkSegmentedControlItemAccessibilityRenderer
name: SparkSegmentedControlItemAccessibilityRenderer
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 70.78
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.4
  i18n: null
  performance: 1
  resilience: null
  security: 1
  testing: 0.84
  token-compliance: 0.5
  versioning: 1
findings: 7
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - spacing-tokens
  - style-overrides
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Tab/Sources/Core/View/SwiftUI/Internal/SparkTabItemAccessibilityRenderer.swift:SparkTabItemAccessibilityRenderer
  - leboncoin/spark-ios#Modules/Components/Popover/Sources/Core/View/SwiftUI/Deprecated/PopoverViewDeprecated.swift:PopoverViewDeprecated
  - leboncoin/spark-ios#Modules/Components/SegmentedControl/Sources/Core/View/Internal/SparkSegmentedControlItemRenderer.swift:SparkSegmentedControlItemRenderer
  - leboncoin/spark-ios#Modules/Components/ProgressBar/Sources/Core/Single/View/Deprecated/ProgressBarContentViewDeprecated.swift:ProgressBarContentViewDeprecated
  - rhodist-pilot/primitives#apps/ssr-testing/app/password-toggle-field/page.tsx:Page
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: f60b41eeb46c
---

# SparkSegmentedControlItemAccessibilityRenderer

[← all components](../../README.md) · 70.8 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkSegmentedControlItemAccessibilityRenderer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["SparkSegmentedControlItemAccessibilityRenderer"]{0.500, 0.500, 0.400, 0.840, 1.000, 1.000, 1.000, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 2 of 3 | 50%, below threshold |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 3 of 5 | 40%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 84% |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |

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
HStack   2 styles
├─ self
└─ self
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [SparkSegmentedControlItem](sparkcomponentsegmentedcontrol-sparksegmentedcontrolitem.md) | 83.7 |

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [SparkTabItemAccessibilityRenderer](sparkcomponenttab-sparktabitemaccessibilityrenderer.md) | identical |

## How it compares

```mermaid
quadrantChart
    title SparkSegmentedControlItemAccessibilityRenderer
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkSegmentedControlItemAccessibilityRenderer +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    PopoverViewDeprecated: [0.82, 0.34]
    SparkSegmentedControlItemRenderer: [0.75, 0.50]
    ProgressBarContentViewDeprecated: [0.37, 0.65]
    Page · repo/ssr-testing: [0.24, 0.10]
    ComponentDisplayView: [0.13, 0.70]
    SparkHStack +3 tied: [0.11, 0.50]
    RatingInputSample: [0.08, 0.10]
    LabeledCheckboxGroupExample +1 tied: [0.08, 0.18]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [SparkTabItemAccessibilityRenderer](sparkcomponenttab-sparktabitemaccessibilityrenderer.md) |
| 0.02 | 1 | [PopoverViewDeprecated](sparkcomponentpopover-popoverviewdeprecated.md) |
| 0.03 | 1 | [SparkSegmentedControlItemRenderer](sparkcomponentsegmentedcontrol-sparksegmentedcontrolitemrenderer.md) |
| 0.13 | 1 | [ProgressBarContentViewDeprecated](sparkcomponentprogressbar-progressbarcontentviewdeprecated.md) |
| 0.16 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-password-toggle-field-page-page.md) |
| 0.19 | 1 | [ComponentDisplayView](sparkdemo-componentdisplayview.md) |
| 0.19 | 4 | [SparkHStack](sparkcommon-sparkhstack.md), [SparkLazyHStack](sparkcommon-sparklazyhstack.md), [SparkLazyVStack](sparkcommon-sparklazyvstack.md), [SparkVStack](sparkcommon-sparkvstack.md) |
| 0.20 | 1 | [RatingInputSample](../leboncoin-spark-android/spark-catalog-ratinginputsample.md) |
| 0.20 | 2 | [LabeledCheckboxGroupExample](../leboncoin-spark-android/spark-catalog-labeledcheckboxgroupexample.md), [LabeledRadioButtonGroupExample](../leboncoin-spark-android/spark-catalog-labeledradiobuttongroupexample.md) |
| 0.20 | 1 | [FileUploadPreviewGroupComponentView](sparkdemo-fileuploadpreviewgroupcomponentview.md) |
| 0.20 | 1 | [RatingFull](../leboncoin-spark-android/spark-catalog-ratingfull.md) |
| 0.20 | 3 | [CheckboxProvider](../radix-ui-primitives/radix-ui-react-checkbox-checkboxprovider.md), [RadioProvider](../radix-ui-primitives/radix-ui-react-radio-group-radioprovider.md), [SwitchProvider](../radix-ui-primitives/radix-ui-react-switch-switchprovider.md) |
| 0.20 | 2 | [ButtonSample](../leboncoin-spark-android/spark-buttonsample.md), [RatingsScenario](../leboncoin-spark-android/spark-catalog-ratingsscenario.md) |
| 0.21 | 2 | [SparkOptionalHStack](sparkcommon-sparkoptionalhstack.md), [SparkOptionalVStack](sparkcommon-sparkoptionalvstack.md) |
| 0.21 | 1 | [AllComponentsShowcase](../leboncoin-spark-android/catalog-allcomponentsshowcase.md) |
| 0.21 | 1 | [PopperContent](../radix-ui-primitives/radix-ui-react-popper-poppercontent.md) |
| 0.21 | 1 | [OnlineIndicator](../leboncoin-spark-android/spark-onlineindicator.md) |
| 0.21 | 3 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-home.md) |
| 0.22 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tooltip-purepanel-purepanel.md) |
| 0.22 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) |
| 0.22 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-visually-hidden-page-page.md) |
| 0.22 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) |
| 0.22 | 1 | [InternalTable](../ant-design-ant-design/antd-internaltable.md) |
| 0.22 | 1 | [SingleExampleShowcase](../leboncoin-spark-android/catalog-singleexampleshowcase.md) |
| 0.22 | 1 | [ScrollAreaViewport](../radix-ui-primitives/radix-ui-react-scroll-area-scrollareaviewport.md) |
| 0.22 | 1 | [Shell](../tailwindlabs-headlessui/playground-react-shell.md) |
| 0.22 | 1 | [TextFieldViewInternal](sparkcomponenttextinput-textfieldviewinternal.md) |
| 0.22 | 1 | [RatingDisplayStar](../leboncoin-spark-web/spark-ui-components-ratingdisplaystar.md) |
| 0.23 | 1 | [AspectRatio](../radix-ui-primitives/radix-ui-react-aspect-ratio-aspectratio.md) |
| 0.23 | 1 | [RawPurePanel](../ant-design-ant-design/antd-rawpurepanel.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/SegmentedControl/Sources/Core/View/Internal/SparkSegmentedControlItemAccessibilityRenderer.swift`
- Read on 2026-12-02
- Fingerprint `f60b41eeb46c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
