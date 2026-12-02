---
component: leboncoin/spark-android#catalog/src/main/kotlin/com/adevinta/spark/catalog/BenchmarkActivity.kt:ScenarioShowcase
name: ScenarioShowcase
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 40.31
dimensions:
  accessibility: 0
  api-design: 0.6
  code-quality: 0.7958
  composition: 0.625
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.381
  resilience: null
  security: 1
  testing: 0
  token-compliance: 0.4
  versioning: null
findings: 15
failing:
  - component-description
  - defined-annotations
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - input-naming
  - no-debug-output
  - spacing-tokens
  - state-coverage
  - style-overrides
  - test-existence
  - tree-shakability
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/tabbar/CatalogTabBar.kt:CatalogTabBar
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/tab/Tab.kt:TabLayout
  - leboncoin/spark-ios#Modules/Common/Sources/Core/Scaled/Stack/SwiftUI/SparkHStack.swift:SparkHStack
  - leboncoin/spark-ios#Modules/Common/Sources/Core/Scaled/Stack/SwiftUI/SparkLazyHStack.swift:SparkLazyHStack
  - leboncoin/spark-ios#Modules/Common/Sources/Core/Scaled/Stack/SwiftUI/SparkLazyVStack.swift:SparkLazyVStack
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 90d77f66d0f1
---

# ScenarioShowcase

[← all components](../../README.md) · 40.3 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title ScenarioShowcase
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["ScenarioShowcase"]{0.000, 0.400, 0.600, 0.071, 0.000, 0.381, 0.796, 1.000, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 0 of 1 · 1 could not be checked | 0%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 2 | 40%, below threshold |
| API Design | 0.10 | 70% | 2 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 0 of 2 · 3 could not be checked | 38%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 · 2 could not be checked | 80% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Defined annotations | Accessibility | 0% | Every accessibility attribute the component declares is one the platform defines. | Remove the accessibility attributes the platform does not define, or replace them with ones it does. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: scenarioId, scenario. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: scenario (slot). |
| Debug leftovers | Code Quality | 0% | The component ships no debugging output. | Remove the 1 debug artifact(s). They pollute the console, risk leaking information, and signal unfinished work. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: importing it runs nothing; it is published as a module consumers can import from. Publish it so the build can leave the rest behind. |
| Runtime dependencies | Performance | 43% | The component depends on few packages at run time. | The component declares 7 runtime dependencies against a threshold of 3. |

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

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Column  testTagsAsResourceId="true"  ·  2 styles
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title ScenarioShowcase
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ScenarioShowcase: [0.93, 0.50] radius: 8, color: #1a7f37
    CatalogTabBar: [0.82, 0.63]
    TabLayout: [0.71, 0.88]
    SparkHStack +3 tied: [0.44, 0.83]
    AllComponentsShowcase: [0.12, 0.48]
    AnimatedButtons +1 tied: [0.11, 0.84]
    CardHeading: [0.10, 0.74]
    Skeleton.Node: [0.08, 0.90]
    NavigationBarItemLayout: [0.08, 0.78]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.16 | 1 | [CatalogTabBar](spark-catalog-catalogtabbar.md) |
| 0.17 | 1 | [TabLayout](spark-tablayout.md) |
| 0.18 | 4 | [SparkHStack](../leboncoin-spark-ios/sparkcommon-sparkhstack.md), [SparkLazyHStack](../leboncoin-spark-ios/sparkcommon-sparklazyhstack.md), [SparkLazyVStack](../leboncoin-spark-ios/sparkcommon-sparklazyvstack.md), [SparkVStack](../leboncoin-spark-ios/sparkcommon-sparkvstack.md) |
| 0.20 | 1 | [AllComponentsShowcase](catalog-allcomponentsshowcase.md) |
| 0.20 | 2 | [AnimatedButtons](../leboncoin-spark-web/spark-animatedbuttons.md), [Carousel.Viewport](../leboncoin-spark-web/spark-ui-components-carousel-viewport.md) |
| 0.20 | 1 | [CardHeading](spark-cardheading.md) |
| 0.21 | 1 | [Skeleton.Node](../ant-design-ant-design/antd-skeleton-node.md) |
| 0.21 | 1 | [NavigationBarItemLayout](spark-catalog-navigationbaritemlayout.md) |
| 0.21 | 1 | [CommandWrapper](../huntabyte-bits-ui/docs-commandwrapper.md) |
| 0.21 | 1 | [AccessibleIcon](../radix-ui-primitives/radix-ui-react-accessible-icon-accessibleicon.md) |
| 0.21 | 2 | [ButtonSample](spark-buttonsample.md), [RatingsScenario](spark-catalog-ratingsscenario.md) |
| 0.21 | 1 | [Carousel.Slides](../leboncoin-spark-web/spark-ui-components-carousel-slides.md) |
| 0.21 | 1 | [OnlineIndicator](spark-onlineindicator.md) |
| 0.21 | 1 | [RatingInputSample](spark-catalog-ratinginputsample.md) |
| 0.21 | 1 | [FileUploadPreviewGroupComponentView](../leboncoin-spark-ios/sparkdemo-fileuploadpreviewgroupcomponentview.md) |
| 0.21 | 2 | [LabeledCheckboxGroupExample](spark-catalog-labeledcheckboxgroupexample.md), [LabeledRadioButtonGroupExample](spark-catalog-labeledradiobuttongroupexample.md) |
| 0.21 | 2 | [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md), [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md) |
| 0.21 | 1 | [SparkBadgedBox](spark-sparkbadgedbox.md) |
| 0.21 | 1 | [SlotArea](spark-core-slotarea.md) |
| 0.21 | 1 | [SingleExampleShowcase](catalog-singleexampleshowcase.md) |
| 0.22 | 1 | [RatingFull](spark-catalog-ratingfull.md) |
| 0.22 | 1 | [Providers](../rhodist-pilot-primitives/repo-ssr-testing-providers.md) |
| 0.22 | 2 | [FileUpload.Context](../leboncoin-spark-web/spark-ui-components-fileupload-context.md), [FormField.Control](../leboncoin-spark-web/spark-ui-components-formfield-control.md) |
| 0.22 | 1 | [SupportingText](spark-supportingtext.md) |
| 0.22 | 1 | [Frozen](../tailwindlabs-headlessui/headlessui-react-frozen.md) |
| 0.23 | 1 | [Avatar.Placeholder](../leboncoin-spark-web/spark-ui-components-avatar-placeholder.md) |
| 0.23 | 2 | [SparkSegmentedControlItemAccessibilityRenderer](../leboncoin-spark-ios/sparkcomponentsegmentedcontrol-sparksegmentedcontrolitemaccessibilityrenderer.md), [SparkTabItemAccessibilityRenderer](../leboncoin-spark-ios/sparkcomponenttab-sparktabitemaccessibilityrenderer.md) |
| 0.23 | 1 | [Carousel.Controls](../leboncoin-spark-web/spark-ui-components-carousel-controls.md) |
| 0.23 | 1 | [PopoverViewDeprecated](../leboncoin-spark-ios/sparkcomponentpopover-popoverviewdeprecated.md) |
| 0.24 | 1 | [SparkSegmentedControlItemRenderer](../leboncoin-spark-ios/sparkcomponentsegmentedcontrol-sparksegmentedcontrolitemrenderer.md) |
| 0.24 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-password-toggle-field-page-page.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `catalog/src/main/kotlin/com/adevinta/spark/catalog/BenchmarkActivity.kt`
- Read on 2026-12-02
- Fingerprint `90d77f66d0f1`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
