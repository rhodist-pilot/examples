---
component: leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/chips/ChipsExamples.kt:ChipSuggestion
name: ChipSuggestion
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 44.96
dimensions:
  accessibility: 0.5294
  api-design: 0.5
  code-quality: 0.9539
  composition: 0.3
  dependencies: 1
  documentation: 0.6667
  i18n: 0
  performance: 0.3334
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 0.184
  versioning: null
findings: 19
failing:
  - button-name
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - element-access
  - error-containment
  - few-runtime-dependencies
  - form-field-name
  - form-integration
  - loading-state-handling
  - rtl-layout-awareness
  - spacing-tokens
  - style-overrides
  - test-existence
  - text-overflow-handling
  - theme-compatibility
  - typography-tokens
  - usage-guidance
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/dialog/modal/ModalSample.kt:ModalSample
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/animation/AnimationExamples.kt:ShakeErrorExample
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/toggles/CheckboxExamples.kt:LabeledCheckboxGroupVerticalExample
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/chips/ChipsExamples.kt:ChipInput
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/toggles/CheckboxConfigurator.kt:CheckboxSample
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 2c9e3fe297a0
---

# ChipSuggestion

[← all components](../../README.md) · 45.0 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title ChipSuggestion
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ChipSuggestion"]{0.529, 0.184, 0.500, 0.667, 0.000, 0.333, 0.954, 1.000, 0.000, 0.000, 0.300, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 5 · 1 could not be checked | 53%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 4 | 18%, below threshold |
| API Design | 0.10 | 70% | 1 of 3 | 50%, below threshold |
| Documentation | 0.10 | 70% | 4 of 6 | 67%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 95% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 1 of 4 | 30%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Button names | Accessibility | 0% | Every button has a name assistive technology can announce. | Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 19 runtime dependencies against a threshold of 3. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Right-to-left layout | Internationalization | 0% | Every directional style follows the direction of the text. | Replace the 2 physical directional propert(ies) with logical equivalents (inline-start, inline-end), which follow text direction automatically. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Typography tokens | Design Token Compliance | 0% | Every typography value that a design token could carry comes from one. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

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

9 elements, nested 3 deep: 3 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
LaunchedEffect
TextField           1 styles
└─ TextFieldIcon
AnimatedVisibility
└─ FlowRow          3 styles, 2 hardcoded
   ├─ Chip          clickable  ·  1 styles
   └─ Chip          clickable  ·  1 styles
SelectionContainer
└─ Text             text from computed
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **TextField** — Interactive, with no accessible name.
- (!) **TextField** — Responds to pointer input but not to the keyboard.
- (~) **FlowRow** — 2 hardcoded style values that could come from design tokens.
- (!) **Chip** — Interactive, with no accessible name.
- (!) **Chip** — Interactive, with no accessible name.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| AnimatedVisibility | — | _not audited_ |
| LaunchedEffect | — | _not audited_ |
| SelectionContainer | — | _not audited_ |
| [TextFieldIcon](spark-textfieldicon.md) | — | 77.8 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title ChipSuggestion
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ChipSuggestion: [0.93, 0.50] radius: 8, color: #1a7f37
    ModalSample: [0.82, 0.56]
    ShakeErrorExample: [0.70, 0.60]
    LabeledCheckboxGroupVerticalExample: [0.55, 0.77]
    ChipInput: [0.49, 0.60]
    CheckboxSample: [0.48, 0.76]
    DocPageHeader: [0.28, 0.72]
    TooltipTriggerDetachTest: [0.11, 0.90]
    PlaceholderScenario: [0.08, 0.47]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 1 | [ModalSample](spark-catalog-modalsample.md) |
| 0.33 | 1 | [ShakeErrorExample](spark-catalog-shakeerrorexample.md) |
| 0.34 | 1 | [LabeledCheckboxGroupVerticalExample](spark-catalog-labeledcheckboxgroupverticalexample.md) |
| 0.35 | 1 | [ChipInput](spark-catalog-chipinput.md) |
| 0.35 | 1 | [CheckboxSample](spark-catalog-checkboxsample.md) |
| 0.36 | 1 | [DocPageHeader](../huntabyte-bits-ui/docs-docpageheader.md) |
| 0.38 | 1 | [TooltipTriggerDetachTest](../sveltejs-kit/tests-tooltiptriggerdetachtest.md) |
| 0.38 | 1 | [PlaceholderScenario](spark-catalog-placeholderscenario.md) |
| 0.38 | 1 | [DocsPager](../huntabyte-bits-ui/docs-docspager.md) |
| 0.38 | 1 | [EdgeToEdgeExample](spark-catalog-edgetoedgeexample.md) |
| 0.39 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.39 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.39 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-multiple-elements-home.md) |
| 0.39 | 1 | [CollapsibleReplacementTest](../sveltejs-kit/tests-collapsiblereplacementtest.md) |
| 0.39 | 1 | [RadioButtonContentSideExample](spark-catalog-radiobuttoncontentsideexample.md) |
| 0.39 | 2 | [InterFilter](spark-catalog-interfilter.md), [UnionFilter](spark-catalog-unionfilter.md) |
| 0.39 | 1 | [TooltipTriggerTeardownTest](../sveltejs-kit/tests-tooltiptriggerteardowntest.md) |
| 0.39 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.39 | 1 | [TooltipScrollContainerTest](../sveltejs-kit/tests-tooltipscrollcontainertest.md) |
| 0.39 | 1 | [DialogDemo](../huntabyte-bits-ui/docs-dialogdemo.md) |
| 0.39 | 1 | [PromoBanner](../acme-storefront/acme-storefront-promobanner.md) |
| 0.39 | 1 | [CounterFormattedExample](spark-catalog-counterformattedexample.md) |
| 0.39 | 1 | [SingleFilter](spark-catalog-singlefilter.md) |
| 0.40 | 2 | [ButtonIntentScenario](spark-catalog-buttonintentscenario.md), [ButtonLoadingScenario](spark-catalog-buttonloadingscenario.md) |
| 0.40 | 1 | [ChipSelection](spark-catalog-chipselection.md) |
| 0.40 | 1 | [PopoverEditorToolbarTest](../sveltejs-kit/tests-popovereditortoolbartest.md) |
| 0.40 | 1 | [TextFieldWithDropdown](spark-catalog-textfieldwithdropdown.md) |
| 0.40 | 1 | [CounterBasicExample](spark-catalog-counterbasicexample.md) |
| 0.40 | 1 | [CounterComponentsExample](spark-catalog-countercomponentsexample.md) |
| 0.40 | 1 | [CheckboxUIView](../leboncoin-spark-ios/spark-checkboxuiview.md) |
| 0.40 | 1 | [TextContent · spark-catalog](spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-textcontent.md) |
| 0.40 | 1 | [TextContent · spark-catalog](spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-textcontent.md) |
| 0.40 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |
| 0.40 | 1 | [ColorItemView](../leboncoin-spark-ios/sparkdemo-coloritemview.md) |
| 0.40 | 1 | [ShakeRetriggerExample](spark-catalog-shakeretriggerexample.md) |
| 0.40 | 1 | [SliderSample](spark-catalog-slidersample.md) |
| 0.41 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/chips/ChipsExamples.kt`
- Read on 2026-12-02
- Fingerprint `2c9e3fe297a0`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
