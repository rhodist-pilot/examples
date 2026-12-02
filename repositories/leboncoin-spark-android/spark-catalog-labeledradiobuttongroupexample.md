---
component: leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/toggles/RadioButtonExamples.kt:LabeledRadioButtonGroupExample
name: LabeledRadioButtonGroupExample
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 50.92
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.5
  i18n: null
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0
  token-compliance: 0.4
  versioning: null
findings: 10
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - spacing-tokens
  - style-overrides
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/toggles/CheckboxExamples.kt:LabeledCheckboxGroupExample
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/rating/RatingExamples.kt:RatingInputSample
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Components/FileUpload/PreviewGroup/FileUploadPreviewGroupComponentView.swift:FileUploadPreviewGroupComponentView
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/rating/RatingExamples.kt:RatingFull
  - leboncoin/spark-android#spark/src/samples/kotlin/com/adevinta/spark/samples/components/ButtonSample.kt:ButtonSample
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 956447b33b80
---

# LabeledRadioButtonGroupExample

[← all components](../../README.md) · 50.9 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title LabeledRadioButtonGroupExample
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["LabeledRadioButtonGroupExample"]{0.400, 0.500, 0.500, 0.000, 0.333, 1.000, 1.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 2 | 40%, below threshold |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 3 of 6 | 50%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 19 runtime dependencies against a threshold of 3. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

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

3 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Column                                       1 styles
├─ LabeledRadioButtonGroupHorizontalExample
└─ LabeledRadioButtonVerticalGroupExample
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [LabeledRadioButtonGroupHorizontalExample](spark-catalog-labeledradiobuttongrouphorizontalexample.md) | — | 59.9 |
| [LabeledRadioButtonVerticalGroupExample](spark-catalog-labeledradiobuttonverticalgroupexample.md) | — | 65.5 |

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [LabeledCheckboxGroupExample](spark-catalog-labeledcheckboxgroupexample.md) | identical |

## How it compares

```mermaid
quadrantChart
    title LabeledRadioButtonGroupExample
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    LabeledRadioButtonGroupExample +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    RatingInputSample: [0.82, 0.43]
    FileUploadPreviewGroupComponentView: [0.76, 0.90]
    RatingFull: [0.69, 0.43]
    ButtonSample +1 tied: [0.67, 0.52]
    RatingDisplaySample: [0.11, 0.51]
    CheckboxDemo +1 tied: [0.09, 0.58]
    RadioButtonCardWithoutToggleExample: [0.08, 0.50]
    LabeledSwitchGroupExample: [0.08, 0.66]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [LabeledCheckboxGroupExample](spark-catalog-labeledcheckboxgroupexample.md) |
| 0.02 | 1 | [RatingInputSample](spark-catalog-ratinginputsample.md) |
| 0.03 | 1 | [FileUploadPreviewGroupComponentView](../leboncoin-spark-ios/sparkdemo-fileuploadpreviewgroupcomponentview.md) |
| 0.04 | 1 | [RatingFull](spark-catalog-ratingfull.md) |
| 0.04 | 2 | [ButtonSample](spark-buttonsample.md), [RatingsScenario](spark-catalog-ratingsscenario.md) |
| 0.12 | 1 | [RatingDisplaySample](spark-catalog-ratingdisplaysample.md) |
| 0.13 | 2 | [CheckboxDemo](../huntabyte-bits-ui/docs-checkboxdemo.md), [LabelDemo](../huntabyte-bits-ui/docs-labeldemo.md) |
| 0.13 | 1 | [RadioButtonCardWithoutToggleExample](spark-catalog-radiobuttoncardwithouttoggleexample.md) |
| 0.13 | 1 | [LabeledSwitchGroupExample](spark-catalog-labeledswitchgroupexample.md) |
| 0.13 | 3 | [BorderIllustrationView](../leboncoin-spark-ios/sparkdemo-borderillustrationview.md), [BorderRadiusIllustrationView](../leboncoin-spark-ios/sparkdemo-borderradiusillustrationview.md), [CornerRadiusIllustrationView](../leboncoin-spark-ios/sparkdemo-cornerradiusillustrationview.md) |
| 0.13 | 1 | [SwitchDemo](../huntabyte-bits-ui/docs-switchdemo.md) |
| 0.13 | 1 | [ToggleDemo](../huntabyte-bits-ui/docs-toggledemo.md) |
| 0.13 | 1 | [ColorItemShape](../leboncoin-spark-ios/sparkdemo-coloritemshape.md) |
| 0.14 | 1 | [DevModeView](../leboncoin-spark-ios/sparkdemo-devmodeview.md) |
| 0.14 | 1 | [EnergyRatingExample](spark-catalog-energyratingexample.md) |
| 0.14 | 1 | [DateTimePicker](../coderhaoxin-react-flatpickr/react-flatpickr-datetimepicker.md) |
| 0.14 | 1 | [FileUploadComponentView](../leboncoin-spark-ios/sparkdemo-fileuploadcomponentview.md) |
| 0.14 | 1 | [FilterExample](spark-catalog-filterexample.md) |
| 0.14 | 1 | [BitsConfigDirInheritTest](../sveltejs-kit/tests-bitsconfigdirinherittest.md) |
| 0.15 | 1 | [MultiRowExample](spark-catalog-multirowexample.md) |
| 0.15 | 1 | [DismissableLayerBranch](../radix-ui-primitives/radix-ui-react-dismissable-layer-dismissablelayerbranch.md) |
| 0.16 | 3 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-home.md) |
| 0.16 | 1 | [SingleRowExample](spark-catalog-singlerowexample.md) |
| 0.16 | 1 | [RatingSimpleSample](spark-catalog-ratingsimplesample.md) |
| 0.16 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.16 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tooltip-purepanel-purepanel.md) |
| 0.16 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) |
| 0.17 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |
| 0.17 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-visually-hidden-page-page.md) |
| 0.17 | 1 | [TooltipDemoCustomAnchor](../huntabyte-bits-ui/docs-tooltipdemocustomanchor.md) |
| 0.17 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) |
| 0.17 | 1 | [InputOTP.Separator](../leboncoin-spark-web/spark-ui-components-inputotp-separator.md) |
| 0.17 | 1 | [Shell](../tailwindlabs-headlessui/playground-react-shell.md) |
| 0.17 | 1 | [FormFieldDynamicUIView](../leboncoin-spark-ios/spark-formfielddynamicuiview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/toggles/RadioButtonExamples.kt`
- Read on 2026-12-02
- Fingerprint `956447b33b80`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
