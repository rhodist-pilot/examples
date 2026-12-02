---
component: leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/FeatureToggle/View/FeatureTogglesView.swift:FeatureTogglesView
name: FeatureTogglesView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 73.75
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.4
  i18n: 0
  performance: 1
  resilience: 0
  security: 1
  testing: 0.92
  token-compliance: 1
  versioning: 1
findings: 8
failing:
  - component-description
  - composed-content
  - element-access
  - empty-state-handling
  - error-containment
  - pluralization
  - style-overrides
  - usage-examples
similar:
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Border/BorderView.swift:BorderView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Typography/TypographyView.swift:TypographyView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Elevation/DropShadow/DropShadowView.swift:DropShadowView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Dims/DimsView.swift:DimsView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Elevation/ElevationView.swift:ElevationView
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: fe2ee9b46fae
---

# FeatureTogglesView

[← all components](../../README.md) · 73.8 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title FeatureTogglesView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["FeatureTogglesView"]{1.000, 0.500, 0.400, 0.920, 1.000, 1.000, 1.000, 0.000, 0.000, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 3 of 5 | 40%, below threshold |
| Testing | 0.12 | 60% | 4 of 4 | 92% |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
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

13 elements, nested 4 deep: 0 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
List
├─ ForEach
│  ├─ property  for each item
│  │  ├─ case
│  │  ├─ self
│  │  ├─ case
│  │  ├─ self
│  │  ├─ case
│  │  └─ self
│  └─ self      for each item
└─ Section      when featureToggles.items has items
   └─ ForEach
      └─ self   for each item
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **property** — Rhodist could not tell what kind of element \<property> is.
- (~) **case** — Rhodist could not tell what kind of element \<case> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **case** — Rhodist could not tell what kind of element \<case> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **case** — Rhodist could not tell what kind of element \<case> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title FeatureTogglesView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FeatureTogglesView: [0.93, 0.50] radius: 8, color: #1a7f37
    BorderView: [0.82, 0.50]
    TypographyView: [0.47, 0.49]
    DropShadowView: [0.35, 0.50]
    DimsView +2 tied: [0.23, 0.59]
    SparkDotsIndicator: [0.21, 0.53]
    FileUploadComponentsView: [0.18, 0.42]
    AdaptativeStackIllustrationView: [0.18, 0.56]
    Page: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.12 | 1 | [BorderView](sparkdemo-borderview.md) |
| 0.18 | 1 | [TypographyView](sparkdemo-typographyview.md) |
| 0.21 | 1 | [DropShadowView](sparkdemo-dropshadowview.md) |
| 0.23 | 3 | [DimsView](sparkdemo-dimsview.md), [ElevationView](sparkdemo-elevationview.md), [LayoutView](sparkdemo-layoutview.md) |
| 0.23 | 1 | [SparkDotsIndicator](sparkcomponentdotsindicator-sparkdotsindicator.md) |
| 0.24 | 1 | [FileUploadComponentsView](sparkdemo-fileuploadcomponentsview.md) |
| 0.24 | 1 | [AdaptativeStackIllustrationView](sparkdemo-adaptativestackillustrationview.md) |
| 0.26 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-primitive-merge-page-page.md) |
| 0.27 | 1 | [ColorView](sparkdemo-colorview.md) |
| 0.28 | 1 | [Combobox.SelectedItems](../leboncoin-spark-web/spark-ui-components-combobox-selecteditems.md) |
| 0.28 | 1 | [A11yToast](../leboncoin-spark-web/spark-a11ytoast.md) |
| 0.28 | 1 | [A11yChip](../leboncoin-spark-web/spark-a11ychip.md) |
| 0.28 | 1 | [Legend](../vendor-chart-kit/vendor-chart-kit-legend.md) |
| 0.28 | 1 | [A11yDivider](../leboncoin-spark-web/spark-a11ydivider.md) |
| 0.29 | 4 | [SelectDemo](../huntabyte-bits-ui/docs-selectdemo.md), [SelectDemoAutoScrollDelay](../huntabyte-bits-ui/docs-selectdemoautoscrolldelay.md), [SelectDemoCustomValue](../huntabyte-bits-ui/docs-selectdemocustomvalue.md), [SelectDemoMultiple](../huntabyte-bits-ui/docs-selectdemomultiple.md) |
| 0.29 | 1 | [ComboboxDemoTransition](../huntabyte-bits-ui/docs-comboboxdemotransition.md) |
| 0.29 | 1 | [CommandFlatScrollTest](../sveltejs-kit/tests-commandflatscrolltest.md) |
| 0.29 | 1 | [SliderInAccordionTest](../sveltejs-kit/tests-sliderinaccordiontest.md) |
| 0.29 | 1 | [SelectDemoTransition](../huntabyte-bits-ui/docs-selectdemotransition.md) |
| 0.29 | 1 | [DatePickerDemo](../huntabyte-bits-ui/docs-datepickerdemo.md) |
| 0.29 | 1 | [ThemeView](sparkdemo-themeview.md) |
| 0.29 | 2 | [DateFieldDemo](../huntabyte-bits-ui/docs-datefielddemo.md), [TimeFieldDemo](../huntabyte-bits-ui/docs-timefielddemo.md) |
| 0.30 | 1 | [A11yKbd](../leboncoin-spark-web/spark-a11ykbd.md) |
| 0.30 | 1 | [A11yAvatar](../leboncoin-spark-web/spark-a11yavatar.md) |
| 0.30 | 1 | [TooltipTetherRegistryTest](../sveltejs-kit/tests-tooltiptetherregistrytest.md) |
| 0.30 | 1 | [AccordionDemoHorizontalCards](../huntabyte-bits-ui/docs-accordiondemohorizontalcards.md) |
| 0.30 | 1 | [A11ySwitch](../leboncoin-spark-web/spark-a11yswitch.md) |
| 0.30 | 3 | [DateField](../huntabyte-bits-ui/docs-datefield.md), [TooltipDemoSingleton](../huntabyte-bits-ui/docs-tooltipdemosingleton.md), [TooltipDemoSingletonForceMount](../huntabyte-bits-ui/docs-tooltipdemosingletonforcemount.md) |
| 0.30 | 1 | [DateRangePickerDemo](../huntabyte-bits-ui/docs-daterangepickerdemo.md) |
| 0.30 | 1 | [TooltipDemoSkipDelay](../huntabyte-bits-ui/docs-tooltipdemoskipdelay.md) |
| 0.30 | 1 | [AccordionSingleForceMountTest](../sveltejs-kit/tests-accordionsingleforcemounttest.md) |
| 0.30 | 1 | [A11yIcon](../leboncoin-spark-web/spark-a11yicon.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Demo/Sources/Core/Scene/Other/FeatureToggle/View/FeatureTogglesView.swift`
- Read on 2026-12-02
- Fingerprint `fe2ee9b46fae`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
