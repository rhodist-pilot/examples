---
component: leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Color/Sections/View/ColorSectionView.swift:ColorSectionView
name: ColorSectionView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 66.17
dimensions:
  accessibility: null
  api-design: 0.75
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.2857
  i18n: 0
  performance: 1
  resilience: 0
  security: 1
  testing: 0.92
  token-compliance: 0.456
  versioning: 1
findings: 13
failing:
  - color-tokens
  - component-description
  - element-access
  - empty-state-handling
  - error-containment
  - input-documentation
  - pluralization
  - style-overrides
  - text-overflow-handling
  - theme-compatibility
  - translatable-text
  - typography-tokens
  - usage-examples
similar:
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/FeatureToggle/View/FeatureTogglesView.swift:FeatureTogglesView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Border/BorderView.swift:BorderView
  - leboncoin/spark-android#spark/src/samples/kotlin/com/adevinta/spark/samples/components/bottomsheet/BottomSheetScaffoldSample.kt:BottomSheetScaffoldSample
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Typography/TypographyView.swift:TypographyView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/OtherView.swift:OtherView
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: e0e5055dd210
---

# ColorSectionView

[← all components](../../README.md) · 66.2 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ColorSectionView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ColorSectionView"]{0.456, 0.750, 0.286, 0.920, 1.000, 1.000, 1.000, 0.000, 0.000, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 3 of 6 | 46%, below threshold |
| API Design | 0.10 | 70% | 2 of 3 | 75% |
| Documentation | 0.10 | 70% | 3 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 4 of 4 | 92% |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 3 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: viewModel. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 8 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typography tokens | Design Token Compliance | 0% | Every typography value that a design token could carry comes from one. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Theme compatibility | Design Token Compliance | 50% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

14 elements, nested 4 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
List                    1 styles, 1 hardcoded
└─ Section
   ├─ ForEach
   │  └─ ColorItemView  for each item
   ├─ HStack            3 styles, 1 hardcoded
   │  ├─ Text           "☀️"  ·  1 styles
   │  ├─ Text           "🌚"  ·  1 styles
   │  ├─ Text           "⬛☀️"  ·  1 styles
   │  └─ Text           "⬛🌚"  ·  1 styles
   └─ VStack            3 styles, 1 hardcoded
      ├─ Text           "☀️ Light Mode"
      ├─ Text           "🌚 Dark Mode"
      ├─ Text           "⬛☀️ Light High Contrast"
      └─ Text           "⬛🌚 Dark High Contrast"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **List** — 1 hardcoded style value that could come from design tokens.
- (~) **HStack** — 1 hardcoded style value that could come from design tokens.
- (i) **Text** — Text written directly into the component, not through translation.
- (i) **Text** — Text written directly into the component, not through translation.
- (i) **Text** — Text written directly into the component, not through translation.
- (i) **Text** — Text written directly into the component, not through translation.
- (~) **VStack** — 1 hardcoded style value that could come from design tokens.
- (i) **Text** — Text written directly into the component, not through translation.
- (i) **Text** — Text written directly into the component, not through translation.
- (i) **Text** — Text written directly into the component, not through translation.
- (i) **Text** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [ColorItemView](sparkdemo-coloritemview.md) | — | 73.3 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ColorView](sparkdemo-colorview.md) | 68.8 |

## How it compares

```mermaid
quadrantChart
    title ColorSectionView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ColorSectionView: [0.93, 0.50] radius: 8, color: #1a7f37
    FeatureTogglesView: [0.82, 0.82]
    BorderView: [0.79, 0.82]
    BottomSheetScaffoldSample: [0.59, 0.10]
    TypographyView: [0.27, 0.80]
    OtherView: [0.24, 0.38]
    ColorItemView: [0.17, 0.80]
    DimItemView: [0.08, 0.46]
    LayoutSpacingItemView: [0.08, 0.46]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.34 | 1 | [FeatureTogglesView](sparkdemo-featuretogglesview.md) |
| 0.34 | 1 | [BorderView](sparkdemo-borderview.md) |
| 0.34 | 1 | [BottomSheetScaffoldSample](../leboncoin-spark-android/spark-bottomsheetscaffoldsample.md) |
| 0.35 | 1 | [TypographyView](sparkdemo-typographyview.md) |
| 0.35 | 1 | [OtherView](sparkdemo-otherview.md) |
| 0.36 | 1 | [ColorItemView](sparkdemo-coloritemview.md) |
| 0.36 | 1 | [DimItemView](sparkdemo-dimitemview.md) |
| 0.36 | 1 | [LayoutSpacingItemView](sparkdemo-layoutspacingitemview.md) |
| 0.36 | 1 | [Item](../leboncoin-spark-android/spark-core-item.md) |
| 0.37 | 1 | [BorderItemView](sparkdemo-borderitemview.md) |
| 0.37 | 1 | [TypographyCustomView](sparkdemo-typographycustomview.md) |
| 0.37 | 1 | [AvatarLetterState](../leboncoin-spark-android/spark-avatarletterstate.md) |
| 0.37 | 1 | [AccordionDemo](../huntabyte-bits-ui/docs-accordiondemo.md) |
| 0.37 | 2 | [ComboboxDemo](../huntabyte-bits-ui/docs-comboboxdemo.md), [ComboboxDemoAutoScrollDelay](../huntabyte-bits-ui/docs-comboboxdemoautoscrolldelay.md) |
| 0.37 | 1 | [ProgressTrackerIndicatorView](sparkcomponentprogresstracker-progresstrackerindicatorview.md) |
| 0.37 | 1 | [TypographyItemView](sparkdemo-typographyitemview.md) |
| 0.37 | 1 | [ContextMenuDemoNested](../huntabyte-bits-ui/docs-contextmenudemonested.md) |
| 0.37 | 1 | [TooltipDemoDelayDuration](../huntabyte-bits-ui/docs-tooltipdemodelayduration.md) |
| 0.37 | 1 | [PropsTable](../huntabyte-bits-ui/docs-propstable.md) |
| 0.37 | 1 | [NavigationMenuSubmenuViewportDemo](../huntabyte-bits-ui/docs-navigationmenusubmenuviewportdemo.md) |
| 0.38 | 1 | [TooltipDemoSkipDelay](../huntabyte-bits-ui/docs-tooltipdemoskipdelay.md) |
| 0.38 | 1 | [NavigationMenuNoViewportDemo](../huntabyte-bits-ui/docs-navigationmenunoviewportdemo.md) |
| 0.38 | 1 | [CardTimer](../huntabyte-bits-ui/docs-cardtimer.md) |
| 0.38 | 1 | [CodeSyntaxView](sparkdemo-codesyntaxview.md) |
| 0.38 | 1 | [DropShadowView](sparkdemo-dropshadowview.md) |
| 0.38 | 3 | [NavigationMenuDemo](../huntabyte-bits-ui/docs-navigationmenudemo.md), [NavigationMenuDemoForceMount](../huntabyte-bits-ui/docs-navigationmenudemoforcemount.md), [NavigationMenuNoHoverDemo](../huntabyte-bits-ui/docs-navigationmenunohoverdemo.md) |
| 0.38 | 1 | [DialogTooltipTest](../sveltejs-kit/tests-dialogtooltiptest.md) |
| 0.38 | 1 | [TextContent · spark-catalog](../leboncoin-spark-android/spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-textcontent.md) |
| 0.38 | 1 | [BenchmarkExampleItem](../leboncoin-spark-android/catalog-benchmarkexampleitem.md) |
| 0.38 | 1 | [DialogDemoNested](../huntabyte-bits-ui/docs-dialogdemonested.md) |
| 0.38 | 1 | [TextContent · spark-catalog](../leboncoin-spark-android/spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-textcontent.md) |
| 0.38 | 2 | [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-configurator-samples-card-cardconfigurator-6ab910b9-cardcontent.md), [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-samples-card-cardhighlightedconfigurator-5648b5e4-cardcontent.md) |
| 0.38 | 1 | [DataAttrsValueContentMobile](../huntabyte-bits-ui/docs-dataattrsvaluecontentmobile.md) |
| 0.38 | 3 | [PulseColorsExample](../leboncoin-spark-android/spark-catalog-pulsecolorsexample.md), [PulseShapesExample](../leboncoin-spark-android/spark-catalog-pulseshapesexample.md), [PulseTimingExample](../leboncoin-spark-android/spark-catalog-pulsetimingexample.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Demo/Sources/Core/Scene/Other/Theme/Color/Sections/View/ColorSectionView.swift`
- Read on 2026-12-02
- Fingerprint `e0e5055dd210`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
