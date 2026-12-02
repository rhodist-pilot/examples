---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/card/Card.kt:CardHeading
name: CardHeading
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 62.75
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 0.7333
  composition: 0.625
  dependencies: 1
  documentation: 0.5
  i18n: null
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0.86
  token-compliance: 0.3333
  versioning: null
findings: 11
failing:
  - color-tokens
  - component-description
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - input-naming
  - simple-functions
  - small-files
  - style-overrides
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-ios#Modules/Components/ProgressTracker/Sources/Core/View/UIKit/ProgressTrackerTrackUIView.swift:ProgressTrackerTrackUIView
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/badge/BadgedBox.kt:SparkBadgedBox
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/command-wrapper.svelte:CommandWrapper
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/icons/IconsExamples.kt:NavigationBarItemLayout
  - leboncoin/spark-android#catalog/src/main/kotlin/com/adevinta/spark/catalog/BenchmarkActivity.kt:ScenarioShowcase
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 9c2e8978670b
---

# CardHeading

[← all components](../../README.md) · 62.8 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title CardHeading
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["CardHeading"]{0.333, 0.600, 0.500, 0.860, 0.333, 0.733, 1.000, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 2 | 33%, below threshold |
| API Design | 0.10 | 70% | 2 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 4 of 7 | 50%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 · 2 could not be checked | 73% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: heading, headingColor. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: heading (slot). |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1606 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Complexity | Code Quality | 60% | No function in the component is too complex to follow. | The most complex function scores 18 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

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

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Box                             4 styles, 1 hardcoded
└─ ProvideTextStyle
   └─ CompositionLocalProvider
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Box** — 1 hardcoded style value that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| CompositionLocalProvider | — | _not audited_ |
| ProvideTextStyle | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title CardHeading
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CardHeading: [0.93, 0.50] radius: 8, color: #1a7f37
    ProgressTrackerTrackUIView: [0.82, 0.54]
    SparkBadgedBox: [0.27, 0.87]
    CommandWrapper: [0.26, 0.60]
    NavigationBarItemLayout: [0.20, 0.56]
    ScenarioShowcase: [0.16, 0.10]
    AnimatedButtons +1 tied: [0.16, 0.66]
    OnlineIndicator: [0.15, 0.79]
    TabBackgroundLineDeprecated: [0.08, 0.66]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.16 | 1 | [ProgressTrackerTrackUIView](../leboncoin-spark-ios/spark-progresstrackertrackuiview.md) |
| 0.20 | 1 | [SparkBadgedBox](spark-sparkbadgedbox.md) |
| 0.20 | 1 | [CommandWrapper](../huntabyte-bits-ui/docs-commandwrapper.md) |
| 0.20 | 1 | [NavigationBarItemLayout](spark-catalog-navigationbaritemlayout.md) |
| 0.20 | 1 | [ScenarioShowcase](catalog-scenarioshowcase.md) |
| 0.20 | 2 | [AnimatedButtons](../leboncoin-spark-web/spark-animatedbuttons.md), [Carousel.Viewport](../leboncoin-spark-web/spark-ui-components-carousel-viewport.md) |
| 0.21 | 1 | [OnlineIndicator](spark-onlineindicator.md) |
| 0.21 | 1 | [TabBackgroundLineDeprecated](../leboncoin-spark-ios/sparkcomponenttab-tabbackgroundlinedeprecated.md) |
| 0.21 | 1 | [SlotArea](spark-core-slotarea.md) |
| 0.21 | 1 | [Skeleton.Node](../ant-design-ant-design/antd-skeleton-node.md) |
| 0.22 | 1 | [SpinnerUIView](../leboncoin-spark-ios/spark-spinneruiview.md) |
| 0.22 | 1 | [Providers](../rhodist-pilot-primitives/repo-ssr-testing-providers.md) |
| 0.22 | 1 | [TabLayout](spark-tablayout.md) |
| 0.22 | 1 | [ProgressBarMainUIViewDeprecated](../leboncoin-spark-ios/spark-progressbarmainuiviewdeprecated.md) |
| 0.22 | 2 | [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md), [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md) |
| 0.22 | 1 | [CatalogTabBar](spark-catalog-catalogtabbar.md) |
| 0.22 | 1 | [AccessibleIcon](../radix-ui-primitives/radix-ui-react-accessible-icon-accessibleicon.md) |
| 0.23 | 2 | [FileUpload.Context](../leboncoin-spark-web/spark-ui-components-fileupload-context.md), [FormField.Control](../leboncoin-spark-web/spark-ui-components-formfield-control.md) |
| 0.23 | 1 | [RadioButtonToggleUIView](../leboncoin-spark-ios/spark-radiobuttontoggleuiview.md) |
| 0.23 | 1 | [Frozen](../tailwindlabs-headlessui/headlessui-react-frozen.md) |
| 0.23 | 1 | [SparkBadge](spark-sparkbadge.md) |
| 0.23 | 1 | [Carousel.Slides](../leboncoin-spark-web/spark-ui-components-carousel-slides.md) |
| 0.23 | 1 | [Carousel.Controls](../leboncoin-spark-web/spark-ui-components-carousel-controls.md) |
| 0.23 | 1 | [CompanyAvatarPlaceholder](spark-companyavatarplaceholder.md) |
| 0.24 | 1 | [Transform](../react-component-color-picker/rc-component-color-picker-transform.md) |
| 0.24 | 1 | [FormFieldDynamicUIView](../leboncoin-spark-ios/spark-formfielddynamicuiview.md) |
| 0.24 | 1 | [IconUIView](../leboncoin-spark-ios/spark-iconuiview.md) |
| 0.24 | 1 | [SwitchDemo](../huntabyte-bits-ui/docs-switchdemo.md) |
| 0.24 | 1 | [Icon](../leboncoin-spark-web/spark-ui-components-icon.md) |
| 0.24 | 1 | [LayoutSpacingItemView](../leboncoin-spark-ios/sparkdemo-layoutspacingitemview.md) |
| 0.25 | 1 | [ColorItemShape](../leboncoin-spark-ios/sparkdemo-coloritemshape.md) |
| 0.25 | 1 | [ToggleDemo](../huntabyte-bits-ui/docs-toggledemo.md) |
| 0.25 | 1 | [BorderItemView](../leboncoin-spark-ios/sparkdemo-borderitemview.md) |
| 0.25 | 2 | [CheckboxDemo](../huntabyte-bits-ui/docs-checkboxdemo.md), [LabelDemo](../huntabyte-bits-ui/docs-labeldemo.md) |
| 0.25 | 1 | [DimItemView](../leboncoin-spark-ios/sparkdemo-dimitemview.md) |
| 0.25 | 1 | [LabeledSwitchGroupExample](spark-catalog-labeledswitchgroupexample.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/card/Card.kt`
- Read on 2026-12-02
- Fingerprint `9c2e8978670b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
