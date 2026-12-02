---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/CheckBox.kt:CheckboxStates
name: CheckboxStates
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 70.44
dimensions:
  accessibility: 1
  api-design: 0.75
  code-quality: 0.9845
  composition: 0.375
  dependencies: 1
  documentation: 0.4375
  i18n: 0
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0.8923
  token-compliance: 0.4
  versioning: null
findings: 12
failing:
  - component-description
  - composed-content
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - spacing-tokens
  - style-overrides
  - text-overflow-handling
  - translatable-text
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/toggles/RadioButtonExamples.kt:RadioButtonContentSideExample
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/slider/SliderConfigurator.kt:SliderSample
  - rhodist-pilot/primitives#apps/ssr-testing/app/roving-focus-group/page.tsx:Page
  - tailwindlabs/headlessui#playgrounds/react/page-examples/dialog/dialog.tsx:Home
  - tailwindlabs/headlessui#playgrounds/react/page-examples/dialog/sibling-dialogs.tsx:App
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 129787f36c59
---

# CheckboxStates

[← all components](../../README.md) · 70.4 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title CheckboxStates
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["CheckboxStates"]{1.000, 0.400, 0.750, 0.438, 0.892, 0.333, 0.985, 1.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 3 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 2 | 40%, below threshold |
| API Design | 0.10 | 70% | 2 of 3 | 75% |
| Documentation | 0.10 | 70% | 3 of 7 | 44%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 98% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: isError. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 7 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 67% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 2 of 3 found. |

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

15 elements, nested 3 deep: 7 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Column               1 styles
├─ CheckboxLabelled  clickable  ·  disabled="false"
│  └─ Text           name "CheckBox On"
├─ CheckboxLabelled  clickable  ·  disabled="true"
│  └─ Text           name "CheckBox On"
├─ CheckboxLabelled  clickable  ·  disabled="false"
│  └─ Text           name "CheckBox Indeterminate"
├─ CheckboxLabelled  clickable  ·  disabled="true"
│  └─ Text           name "CheckBox Indeterminate"
├─ CheckboxLabelled  clickable  ·  disabled="false"
│  └─ Text           name "CheckBox Off"
├─ CheckboxLabelled  clickable  ·  disabled="true"
│  └─ Text           name "CheckBox Off"
└─ CheckboxLabelled  clickable  ·  disabled="false"  ·  1 styles, 1 hardcoded
   └─ Text           name "CheckBox On Second line of label"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **CheckboxLabelled** — Interactive, with no accessible name.
- (i) **Text** — Text written directly into the component, not through translation.
- (!) **CheckboxLabelled** — Interactive, with no accessible name.
- (i) **Text** — Text written directly into the component, not through translation.
- (!) **CheckboxLabelled** — Interactive, with no accessible name.
- (i) **Text** — Text written directly into the component, not through translation.
- (!) **CheckboxLabelled** — Interactive, with no accessible name.
- (i) **Text** — Text written directly into the component, not through translation.
- (!) **CheckboxLabelled** — Interactive, with no accessible name.
- (i) **Text** — Text written directly into the component, not through translation.
- (!) **CheckboxLabelled** — Interactive, with no accessible name.
- (i) **Text** — Text written directly into the component, not through translation.
- (!) **CheckboxLabelled** — Interactive, with no accessible name.
- (~) **CheckboxLabelled** — 1 hardcoded style value that could come from design tokens.
- (i) **Text** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [CheckboxLabelled](spark-checkboxlabelled.md) | — | 88.3 |

## How it compares

```mermaid
quadrantChart
    title CheckboxStates
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CheckboxStates: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioButtonContentSideExample: [0.82, 0.36]
    SliderSample: [0.72, 0.30]
    Page: [0.57, 0.16]
    Home · playground-react: [0.27, 0.28]
    App: [0.24, 0.25]
    DropdownWithinDialog: [0.12, 0.40]
    FiveSegmentTypesExample: [0.11, 0.10]
    SizesExample: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 1 | [RadioButtonContentSideExample](spark-catalog-radiobuttoncontentsideexample.md) |
| 0.30 | 1 | [SliderSample](spark-catalog-slidersample.md) |
| 0.31 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-roving-focus-group-page-page.md) |
| 0.34 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-dialog-dialog-home.md) |
| 0.34 | 1 | [App](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-dialog-sibling-dialogs-app.md) |
| 0.35 | 1 | [DropdownWithinDialog](../leboncoin-spark-web/spark-dropdownwithindialog.md) |
| 0.35 | 1 | [FiveSegmentTypesExample](spark-catalog-fivesegmenttypesexample.md) |
| 0.36 | 1 | [SizesExample](spark-catalog-sizesexample.md) |
| 0.36 | 2 | [CustomColorsExample](spark-catalog-customcolorsexample.md), [ThreeSegmentTypesExample](spark-catalog-threesegmenttypesexample.md) |
| 0.36 | 1 | [AppearExample](../tailwindlabs-headlessui/playground-react-appearexample.md) |
| 0.36 | 1 | [PriceLevelExample](spark-catalog-pricelevelexample.md) |
| 0.36 | 1 | [ContentTypesExample](spark-catalog-contenttypesexample.md) |
| 0.36 | 1 | [DropdownWithAdjacentButtons](../leboncoin-spark-web/spark-dropdownwithadjacentbuttons.md) |
| 0.36 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) |
| 0.37 | 1 | [LabeledCheckboxGroupVerticalExample](spark-catalog-labeledcheckboxgroupverticalexample.md) |
| 0.37 | 1 | [ComboboxWithinDialog](../leboncoin-spark-web/spark-comboboxwithindialog.md) |
| 0.37 | 1 | [BasicPulseExample](spark-catalog-basicpulseexample.md) |
| 0.37 | 1 | [ShakePresetsExample](spark-catalog-shakepresetsexample.md) |
| 0.37 | 1 | [SingleRowExample](spark-catalog-singlerowexample.md) |
| 0.37 | 3 | [PulseColorsExample](spark-catalog-pulsecolorsexample.md), [PulseShapesExample](spark-catalog-pulseshapesexample.md), [PulseTimingExample](spark-catalog-pulsetimingexample.md) |
| 0.37 | 1 | [ShakeErrorExample](spark-catalog-shakeerrorexample.md) |
| 0.37 | 1 | [EdgeToEdgeExample](spark-catalog-edgetoedgeexample.md) |
| 0.38 | 1 | [ModalSample](spark-catalog-modalsample.md) |
| 0.38 | 1 | [VerticalAlignmentExample](spark-catalog-verticalalignmentexample.md) |
| 0.38 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.38 | 5 | [DateHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-dateheader.md), [DecadeHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-decadeheader.md), [MonthHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-monthheader.md), [QuarterHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-quarterheader.md), [YearHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-yearheader.md) |
| 0.38 | 1 | [RatingSimpleSample](spark-catalog-ratingsimplesample.md) |
| 0.38 | 1 | [FilterExample](spark-catalog-filterexample.md) |
| 0.38 | 1 | [MultiRowExample](spark-catalog-multirowexample.md) |
| 0.38 | 1 | [BadgedBoxIntentPreview](spark-badgedboxintentpreview.md) |
| 0.38 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) |
| 0.38 | 1 | [RatingStarSample](spark-catalog-ratingstarsample.md) |
| 0.38 | 1 | [DocsPager](../huntabyte-bits-ui/docs-docspager.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/toggles/CheckBox.kt`
- Read on 2026-12-02
- Fingerprint `129787f36c59`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
