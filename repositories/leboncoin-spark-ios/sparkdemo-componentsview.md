---
component: leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Main/ComponentsView.swift:ComponentsView
name: ComponentsView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 75.06
dimensions:
  accessibility: 1
  api-design: 0.75
  code-quality: 0.6964
  composition: 0.625
  dependencies: 1
  documentation: 0.4375
  i18n: 0
  performance: 1
  resilience: 0
  security: 1
  testing: 0.7077
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - component-description
  - element-access
  - empty-state-handling
  - error-containment
  - input-documentation
  - interaction-tests
  - pluralization
  - simple-functions
  - small-files
  - style-overrides
  - text-overflow-handling
  - translatable-text
  - usage-examples
similar:
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/OtherView.swift:OtherView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Typography/TypographyView.swift:TypographyView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/FeatureToggle/View/FeatureTogglesView.swift:FeatureTogglesView
  - huntabyte/bits-ui#docs/src/lib/components/demos/tooltip-demo-skip-delay.svelte:TooltipDemoSkipDelay
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Components/FileUpload/Main/View/FileUploadComponentsView.swift:FileUploadComponentsView
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 9b5674ea595e
---

# ComponentsView

[← all components](../../README.md) · 75.1 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ComponentsView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["ComponentsView"]{1.000, 1.000, 0.750, 0.438, 0.708, 1.000, 0.696, 1.000, 0.000, 0.000, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 3 | 75% |
| Documentation | 0.10 | 70% | 4 of 7 | 44%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 71% |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 4 of 6 · 2 could not be checked | 70%, below threshold |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 3 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: framework. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 43 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 3 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| File size | Code Quality | 68% | The component is small enough to read in one sitting. | The component is 493 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

13 elements, nested 5 deep: 1 interactive, 5 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
NavigationStack
└─ List
   ├─ Section                           "Latest component"  ·  when latestComponent is provided
   │  └─ self
   ├─ Section
   │  ├─ ForEach
   │  │  └─ self                        for each item
   │  ├─ Text                           "All components"
   │  └─ Text                           text from computed
   └─ Section                           when DemoConfiguration.isDevMode is true
      └─ NavigationLink                 name "Dev Mode"
         ├─ DevModeUIViewRepresentable  when self.framework is 'uiKit'
         └─ DevModeView                 when self.framework is 'swiftUI'
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Section** — Text written directly into the component, not through translation.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (i) **Text** — Text written directly into the component, not through translation.
- (!) **NavigationLink** — Responds to pointer input but not to the keyboard.
- (i) **NavigationLink** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| DevModeUIViewRepresentable | — | _not audited_ |
| [DevModeView](sparkdemo-devmodeview.md) | — | 65.4 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [MainView](sparkdemo-mainview.md) | 67.5 |

## How it compares

```mermaid
quadrantChart
    title ComponentsView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ComponentsView: [0.93, 0.50] radius: 8, color: #1a7f37
    OtherView: [0.82, 0.33]
    TypographyView: [0.61, 0.48]
    FeatureTogglesView: [0.42, 0.48]
    TooltipDemoSkipDelay: [0.19, 0.20]
    FileUploadComponentsView: [0.17, 0.44]
    BorderView: [0.14, 0.48]
    DropShadowView: [0.10, 0.48]
    A11yReport: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.30 | 1 | [OtherView](sparkdemo-otherview.md) |
| 0.32 | 1 | [TypographyView](sparkdemo-typographyview.md) |
| 0.34 | 1 | [FeatureTogglesView](sparkdemo-featuretogglesview.md) |
| 0.36 | 1 | [TooltipDemoSkipDelay](../huntabyte-bits-ui/docs-tooltipdemoskipdelay.md) |
| 0.37 | 1 | [FileUploadComponentsView](sparkdemo-fileuploadcomponentsview.md) |
| 0.37 | 1 | [BorderView](sparkdemo-borderview.md) |
| 0.37 | 1 | [DropShadowView](sparkdemo-dropshadowview.md) |
| 0.38 | 1 | [A11yReport](../leboncoin-spark-web/spark-a11yreport.md) |
| 0.38 | 1 | [IconographyView](sparkdemo-iconographyview.md) |
| 0.38 | 1 | [A11yTextLink](../leboncoin-spark-web/spark-a11ytextlink.md) |
| 0.38 | 1 | [AdaptativeStackIllustrationView](sparkdemo-adaptativestackillustrationview.md) |
| 0.38 | 1 | [ContextMenuDemoNested](../huntabyte-bits-ui/docs-contextmenudemonested.md) |
| 0.38 | 1 | [AccordionDemo](../huntabyte-bits-ui/docs-accordiondemo.md) |
| 0.38 | 1 | [DropdownMenuDemoNested](../huntabyte-bits-ui/docs-dropdownmenudemonested.md) |
| 0.39 | 1 | [ColorView](sparkdemo-colorview.md) |
| 0.39 | 1 | [ComponentConfigurationView](sparkdemo-componentconfigurationview.md) |
| 0.39 | 2 | [ComboboxDemo](../huntabyte-bits-ui/docs-comboboxdemo.md), [ComboboxDemoAutoScrollDelay](../huntabyte-bits-ui/docs-comboboxdemoautoscrolldelay.md) |
| 0.39 | 1 | [ColorSectionView](sparkdemo-colorsectionview.md) |
| 0.39 | 1 | [AccordionDemoTransitions](../huntabyte-bits-ui/docs-accordiondemotransitions.md) |
| 0.39 | 1 | [TooltipDemoDelayDuration](../huntabyte-bits-ui/docs-tooltipdemodelayduration.md) |
| 0.39 | 1 | [A11yCard](../leboncoin-spark-web/spark-a11ycard.md) |
| 0.39 | 1 | [A11yFileUpload](../leboncoin-spark-web/spark-a11yfileupload.md) |
| 0.39 | 1 | [A11yProgress](../leboncoin-spark-web/spark-a11yprogress.md) |
| 0.39 | 1 | [PropsTable](../huntabyte-bits-ui/docs-propstable.md) |
| 0.39 | 1 | [OutlineColorPreview](../leboncoin-spark-web/spark-outlinecolorpreview.md) |
| 0.39 | 1 | [SidebarNavItems](../huntabyte-bits-ui/docs-sidebarnavitems.md) |
| 0.39 | 1 | [TextColorPreview](../leboncoin-spark-web/spark-textcolorpreview.md) |
| 0.40 | 1 | [SidebarNavMainItems](../huntabyte-bits-ui/docs-sidebarnavmainitems.md) |
| 0.40 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-listbox-overlaps-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-listbox-listbox-with-pure-tailwind-ba307042-home.md) |
| 0.40 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-primitive-merge-page-page.md) |
| 0.40 | 1 | [NavigationMenuNoViewportDemo](../huntabyte-bits-ui/docs-navigationmenunoviewportdemo.md) |
| 0.40 | 1 | [CssVarsTable](../huntabyte-bits-ui/docs-cssvarstable.md) |
| 0.40 | 1 | [NavigationMenuSubmenuViewportDemo](../huntabyte-bits-ui/docs-navigationmenusubmenuviewportdemo.md) |
| 0.40 | 3 | [NavigationMenuDemo](../huntabyte-bits-ui/docs-navigationmenudemo.md), [NavigationMenuDemoForceMount](../huntabyte-bits-ui/docs-navigationmenudemoforcemount.md), [NavigationMenuNoHoverDemo](../huntabyte-bits-ui/docs-navigationmenunohoverdemo.md) |
| 0.40 | 1 | [SiteHeader](../huntabyte-bits-ui/docs-siteheader.md) |
| 0.40 | 1 | [CodeSyntaxView](sparkdemo-codesyntaxview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Demo/Sources/Core/Scene/Components/Main/ComponentsView.swift`
- Read on 2026-12-02
- Fingerprint `9b5674ea595e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
