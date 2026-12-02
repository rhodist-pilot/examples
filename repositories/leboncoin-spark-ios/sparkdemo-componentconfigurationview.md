---
component: leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/ComponentConfigurationView.swift:ComponentConfigurationView
name: ComponentConfigurationView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 70.6
dimensions:
  accessibility: 1
  api-design: 0.5
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.4
  i18n: 0.4286
  performance: 1
  resilience: 0
  security: 1
  testing: 0.7077
  token-compliance: 0.6267
  versioning: 1
findings: 10
failing:
  - color-tokens
  - component-description
  - composed-content
  - element-access
  - empty-state-handling
  - error-containment
  - interaction-tests
  - style-overrides
  - translatable-text
  - usage-examples
similar:
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/ExtraTools/CodeSyntax/CodeSyntaxView.swift:CodeSyntaxView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Iconography/View/IconographyView.swift:IconographyView
  - leboncoin/spark-web#e2e/a11y/pages/VisuallyHidden.tsx:A11yVisuallyHidden
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/OtherView.swift:OtherView
  - sveltejs/kit#tests/src/tests/tooltip/tooltip-scroll-container-test.svelte:TooltipScrollContainerTest
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 800c90ffefa3
---

# ComponentConfigurationView

[← all components](../../README.md) · 70.6 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ComponentConfigurationView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["ComponentConfigurationView"]{1.000, 0.627, 0.500, 0.400, 0.708, 1.000, 1.000, 1.000, 0.429, 0.000, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 4 of 5 | 63% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 3 of 5 | 40%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 71% |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 43%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 2 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

17 elements, nested 6 deep: 1 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
NavigationView
└─ VStack                                     5 styles, 1 hardcoded
   ├─ self                                    3 styles, 1 hardcoded
   └─ List
      ├─ Section                              "Properties"
      │  ├─ ThemeConfigurationItemView
      │  ├─ self
      │  ├─ ToggleConfigurationItemView       when configuration.isEnabled.showConfiguration is true
      │  ├─ ToggleConfigurationItemView       when framework.isUIKit is true and configuration.uiKitIsSelected.showConfiguration is true
      │  └─ OptionalEnumConfigurationItemView when framework.isUIKit is true and configuration.uiKitControlType.showConfiguration is true
      ├─ self
      ├─ self
      ├─ self
      ├─ self
      └─ Section
         └─ Button                            name "Dismiss"
            └─ self
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **VStack** — 1 hardcoded style value that could come from design tokens.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — 1 hardcoded style value that could come from design tokens.
- (i) **Section** — Text written directly into the component, not through translation.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (i) **Button** — Text written directly into the component, not through translation.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [OptionalEnumConfigurationItemView](sparkdemo-optionalenumconfigurationitemview.md) | — | 74.4 |
| [ThemeConfigurationItemView](sparkdemo-themeconfigurationitemview.md) | — | 75.9 |
| [ToggleConfigurationItemView](sparkdemo-toggleconfigurationitemview.md) | — | 78.8 |

## How it compares

```mermaid
quadrantChart
    title ComponentConfigurationView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ComponentConfigurationView: [0.93, 0.50] radius: 8, color: #1a7f37
    CodeSyntaxView: [0.82, 0.52]
    IconographyView: [0.74, 0.55]
    A11yVisuallyHidden: [0.73, 0.31]
    OtherView: [0.60, 0.38]
    TooltipScrollContainerTest: [0.14, 0.54]
    FeatureTogglesView: [0.12, 0.55]
    Page · repo/ssr-testing: [0.10, 0.10]
    SparkSegmentedControlItemRenderer: [0.08, 0.50]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.34 | 1 | [CodeSyntaxView](sparkdemo-codesyntaxview.md) |
| 0.34 | 1 | [IconographyView](sparkdemo-iconographyview.md) |
| 0.34 | 1 | [A11yVisuallyHidden](../leboncoin-spark-web/spark-a11yvisuallyhidden.md) |
| 0.35 | 1 | [OtherView](sparkdemo-otherview.md) |
| 0.38 | 1 | [TooltipScrollContainerTest](../sveltejs-kit/tests-tooltipscrollcontainertest.md) |
| 0.38 | 1 | [FeatureTogglesView](sparkdemo-featuretogglesview.md) |
| 0.38 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-password-toggle-field-page-page.md) |
| 0.38 | 1 | [SparkSegmentedControlItemRenderer](sparkcomponentsegmentedcontrol-sparksegmentedcontrolitemrenderer.md) |
| 0.39 | 1 | [ComponentsView](sparkdemo-componentsview.md) |
| 0.39 | 1 | [TooltipDemoSkipDelay](../huntabyte-bits-ui/docs-tooltipdemoskipdelay.md) |
| 0.39 | 1 | [PopoverViewDeprecated](sparkcomponentpopover-popoverviewdeprecated.md) |
| 0.39 | 1 | [A11yBadge](../leboncoin-spark-web/spark-a11ybadge.md) |
| 0.39 | 1 | [BottomSheetScaffoldSample](../leboncoin-spark-android/spark-bottomsheetscaffoldsample.md) |
| 0.39 | 2 | [SparkSegmentedControlItemAccessibilityRenderer](sparkcomponentsegmentedcontrol-sparksegmentedcontrolitemaccessibilityrenderer.md), [SparkTabItemAccessibilityRenderer](sparkcomponenttab-sparktabitemaccessibilityrenderer.md) |
| 0.39 | 1 | [Example](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-both-apis-example.md) |
| 0.39 | 1 | [AccordionDemoHorizontalCards](../huntabyte-bits-ui/docs-accordiondemohorizontalcards.md) |
| 0.39 | 1 | [AdaptativeStackIllustrationView](sparkdemo-adaptativestackillustrationview.md) |
| 0.39 | 1 | [ColorSectionView](sparkdemo-colorsectionview.md) |
| 0.40 | 1 | [A11yButton](../leboncoin-spark-web/spark-a11ybutton.md) |
| 0.40 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |
| 0.40 | 1 | [A11yTextarea](../leboncoin-spark-web/spark-a11ytextarea.md) |
| 0.40 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.40 | 1 | [SliderInAccordionTest](../sveltejs-kit/tests-sliderinaccordiontest.md) |
| 0.40 | 1 | [TypographyView](sparkdemo-typographyview.md) |
| 0.40 | 2 | [HoverCardPortal](../radix-ui-primitives/radix-ui-react-hover-card-hovercardportal.md), [MenuPortal](../radix-ui-primitives/radix-ui-react-menu-menuportal.md) |
| 0.40 | 1 | [A11yTag](../leboncoin-spark-web/spark-a11ytag.md) |
| 0.40 | 1 | [EdgeToEdgeExample](../leboncoin-spark-android/spark-catalog-edgetoedgeexample.md) |
| 0.40 | 1 | [A11yKbd](../leboncoin-spark-web/spark-a11ykbd.md) |
| 0.40 | 2 | [ComboboxDemo](../huntabyte-bits-ui/docs-comboboxdemo.md), [ComboboxDemoAutoScrollDelay](../huntabyte-bits-ui/docs-comboboxdemoautoscrolldelay.md) |
| 0.40 | 1 | [A11ySwitch](../leboncoin-spark-web/spark-a11yswitch.md) |
| 0.40 | 1 | [A11yCheckbox](../leboncoin-spark-web/spark-a11ycheckbox.md) |
| 0.40 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-scroll-area-page-page.md) |
| 0.40 | 1 | [MobileNav](../huntabyte-bits-ui/docs-mobilenav.md) |
| 0.40 | 1 | [AccordionDemo](../huntabyte-bits-ui/docs-accordiondemo.md) |
| 0.40 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.41 | 1 | [NavigationMenuForceMountTest](../sveltejs-kit/tests-navigationmenuforcemounttest.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Demo/Sources/Core/Scene/Components/Common/Configuration/View/ComponentConfigurationView.swift`
- Read on 2026-12-02
- Fingerprint `800c90ffefa3`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
