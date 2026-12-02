---
component: leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/ColorSelector.kt:ColorSelector
name: ColorSelector
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 59.13
dimensions:
  accessibility: 0.6667
  api-design: 0.9286
  code-quality: 0.982
  composition: 0.75
  dependencies: 1
  documentation: 0.5714
  i18n: 0.4
  performance: 0.3334
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 0.54
  versioning: null
findings: 19
failing:
  - border-tokens
  - color-tokens
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - loading-state-handling
  - pluralization
  - rtl-layout-awareness
  - semantic-elements
  - spacing-tokens
  - state-coverage
  - test-existence
  - text-overflow-handling
  - theme-compatibility
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/icons/IconPickerItem.kt:IconPickerItem
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/ColorSelector.kt:CustomColorItem
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/ColorSelector.kt:ColorTokenItem
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/bottomsheet/BottomSheetExamples.kt:TextContent
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/bottomsheet/BottomSheetConfigurator.kt:TextContent
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: a2b044c08321
---

# ColorSelector

[← all components](../../README.md) · 59.1 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title ColorSelector
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ColorSelector"]{0.667, 0.540, 0.929, 0.571, 0.000, 0.333, 0.982, 1.000, 0.400, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 3 · 1 could not be checked | 67%, below threshold |
| Design Token Compliance | 0.12 | 60% | 3 of 7 | 54%, below threshold |
| API Design | 0.10 | 70% | 5 of 6 | 93% |
| Documentation | 0.10 | 70% | 3 of 6 | 57%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 98% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 4 | 40%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 19 runtime dependencies against a threshold of 3. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Right-to-left layout | Internationalization | 0% | Every directional style follows the direction of the text. | Replace the 2 physical directional propert(ies) with logical equivalents (inline-start, inline-end), which follow text direction automatically. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Border tokens | Design Token Compliance | 25% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Color tokens | Design Token Compliance | 50% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Theme compatibility | Design Token Compliance | 50% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |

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

6 elements, nested 3 deep: 1 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Row                clickable  ·  6 styles, 4 hardcoded
├─ Text            text from prop  ·  1 styles
└─ Row             2 styles, 1 hardcoded
   ├─ Box          5 styles, 2 hardcoded
   └─ Text         text from prop  ·  2 styles
ColorPickerDialog  when showDialog is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **Row** — Interactive, with no accessible name.
- (~) **Row** — 4 hardcoded style values that could come from design tokens.
- (~) **Row** — 1 hardcoded style value that could come from design tokens.
- (~) **Box** — 2 hardcoded style values that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [ColorPickerDialog](spark-catalog-colorpickerdialog.md) | — | 46.0 |

## How it compares

```mermaid
quadrantChart
    title ColorSelector
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ColorSelector: [0.93, 0.50] radius: 8, color: #1a7f37
    IconPickerItem: [0.82, 0.63]
    CustomColorItem: [0.79, 0.26]
    ColorTokenItem: [0.77, 0.28]
    TextContent · spark-catalog: [0.18, 0.11]
    TextContent · spark-catalog: [0.17, 0.10]
    Item: [0.13, 0.28]
    WipIllustration: [0.10, 0.55]
    PromoBanner: [0.08, 0.47]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [IconPickerItem](spark-catalog-iconpickeritem.md) |
| 0.28 | 1 | [CustomColorItem](spark-catalog-customcoloritem.md) |
| 0.29 | 1 | [ColorTokenItem](spark-catalog-colortokenitem.md) |
| 0.38 | 1 | [TextContent · spark-catalog](spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-textcontent.md) |
| 0.39 | 1 | [TextContent · spark-catalog](spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-textcontent.md) |
| 0.39 | 1 | [Item](spark-core-item.md) |
| 0.40 | 1 | [WipIllustration](spark-catalog-wipillustration.md) |
| 0.40 | 1 | [PromoBanner](../acme-storefront/acme-storefront-promobanner.md) |
| 0.40 | 1 | [LabeledCheckboxGroupVerticalExample](spark-catalog-labeledcheckboxgroupverticalexample.md) |
| 0.40 | 2 | [ShapeItem · spark-catalog](spark-catalog-shapeitem.md), [ShapeItem · spark-core](spark-core-shapeitem.md) |
| 0.40 | 1 | [BenchmarkExampleItem](catalog-benchmarkexampleitem.md) |
| 0.40 | 1 | [EmptyExamplesState](spark-catalog-emptyexamplesstate.md) |
| 0.40 | 1 | [IconButton · spark](spark-adevinta-spark-components-image-avataraddonscope-d2f8bf03-iconbutton.md) |
| 0.41 | 1 | [Indicator](spark-segmentedcontrol-segmentedcontroldefaults-ded196ab-indicator.md) |
| 0.41 | 1 | [ColorPickerDialog](spark-catalog-colorpickerdialog.md) |
| 0.41 | 1 | [DragHandle](spark-draghandle.md) |
| 0.41 | 1 | [ShakeRetriggerExample](spark-catalog-shakeretriggerexample.md) |
| 0.41 | 1 | [AvatarLetterState](spark-avatarletterstate.md) |
| 0.41 | 1 | [ColorItemView](../leboncoin-spark-ios/sparkdemo-coloritemview.md) |
| 0.41 | 1 | [DropShadowItemView](../leboncoin-spark-ios/sparkdemo-dropshadowitemview.md) |
| 0.41 | 2 | [CardContent · spark-catalog](spark-catalog-catalog-configurator-samples-card-cardconfigurator-6ab910b9-cardcontent.md), [CardContent · spark-catalog](spark-catalog-samples-card-cardhighlightedconfigurator-5648b5e4-cardcontent.md) |
| 0.41 | 1 | [IconButton · spark](spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) |
| 0.41 | 1 | [ConfiguredBottomSheet](spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-configuredbottomsheet.md) |
| 0.42 | 1 | [CounterComponentsExample](spark-catalog-countercomponentsexample.md) |
| 0.42 | 1 | [SnackbarUIView](../leboncoin-spark-ios/spark-snackbaruiview.md) |
| 0.42 | 1 | [CounterFormattedExample](spark-catalog-counterformattedexample.md) |
| 0.42 | 1 | [LayoutSpacingItemView](../leboncoin-spark-ios/sparkdemo-layoutspacingitemview.md) |
| 0.42 | 1 | [SparkRating](spark-sparkrating.md) |
| 0.42 | 1 | [PreviewFileTexts](spark-previewfiletexts.md) |
| 0.42 | 1 | [DimItemView](../leboncoin-spark-ios/sparkdemo-dimitemview.md) |
| 0.42 | 1 | [TypographyItemView](../leboncoin-spark-ios/sparkdemo-typographyitemview.md) |
| 0.42 | 1 | [ChipSuggestion](spark-catalog-chipsuggestion.md) |
| 0.42 | 1 | [NavigationMenuTrigger](../mui-base-ui/base-ui-react-navigationmenutrigger.md) |
| 0.42 | 1 | [ButtonGroupLayout](spark-catalog-buttongrouplayout.md) |
| 0.42 | 1 | [StepperFormScaffold](spark-stepperformscaffold.md) |
| 0.42 | 1 | [ColorItem](spark-core-coloritem.md) |
| 0.42 | 1 | [Badge](../acmekit/sources-badge.md) |
| 0.42 | 1 | [CounterBasicExample](spark-catalog-counterbasicexample.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/ColorSelector.kt`
- Read on 2026-12-02
- Fingerprint `a2b044c08321`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
