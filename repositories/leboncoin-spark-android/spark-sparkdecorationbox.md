---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/SparkTextFieldImpl.kt:SparkDecorationBox
name: SparkDecorationBox
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 73.28
dimensions:
  accessibility: null
  api-design: 0.5952
  code-quality: 0.7622
  composition: 0.625
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.86
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - component-description
  - element-access
  - few-inputs
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - input-naming
  - simple-functions
  - small-files
  - state-coverage
  - style-overrides
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/SparkTextFieldImpl.kt:Transition
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/SparkTextFieldImpl.kt:Decoration
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/popover/Tooltip.kt:TooltipBox
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/segmentedcontrol/SegmentedControl.kt:SegmentedControlImpl
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/chips/Chip.kt:ChipContent
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: b74ad004ec40
---

# SparkDecorationBox

[← all components](../../README.md) · 73.3 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title SparkDecorationBox
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SparkDecorationBox"]{1.000, 0.595, 0.071, 0.860, 0.333, 0.762, 1.000, 1.000, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 6 | 60%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 · 2 could not be checked | 76% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, innerTextField, visualTransformation, label, interactionSource, colors, readOnly, placeholder, supportingText, leadingIcon, trailingIcon, singleLine, enabled, state, border. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: innerTextField (slot), label (slot), placeholder (slot), supportingText (slot), leadingIcon (slot), trailingIcon (slot), border (slot). |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| File size | Code Quality | 40% | The component is small enough to read in one sitting. | The component is 661 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Complexity | Code Quality | 45% | No function in the component is too complex to follow. | The most complex function scores 21 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input defaults | API Design | 67% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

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

No elements. Rhodist read the component, and it renders nothing itself, like a provider or a component that only adds behavior.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [SparkTextField](spark-sparktextfield.md) | 75.4 |

## How it compares

```mermaid
quadrantChart
    title SparkDecorationBox
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkDecorationBox: [0.93, 0.50] radius: 8, color: #1a7f37
    Transition: [0.82, 0.47]
    Decoration: [0.55, 0.48]
    TooltipBox: [0.31, 0.69]
    SegmentedControlImpl: [0.28, 0.50]
    ChipContent: [0.22, 0.62]
    AnimatedNullableVisibility: [0.11, 0.52]
    CatalogConfigurationOverride: [0.11, 0.10]
    SparkTheme: [0.08, 0.43]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [Transition](spark-transition.md) |
| 0.29 | 1 | [Decoration](spark-decoration.md) |
| 0.31 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.31 | 1 | [SegmentedControlImpl](spark-segmentedcontrolimpl.md) |
| 0.32 | 1 | [ChipContent](spark-chipcontent.md) |
| 0.32 | 1 | [AnimatedNullableVisibility](spark-catalog-animatednullablevisibility.md) |
| 0.32 | 1 | [CatalogConfigurationOverride](spark-catalog-catalogconfigurationoverride.md) |
| 0.33 | 1 | [SparkTheme](spark-core-sparktheme.md) |
| 0.34 | 1 | [Horizontal](spark-horizontal.md) |
| 0.34 | 1 | [Vertical](spark-vertical.md) |
| 0.34 | 1 | [SparkTenantTheme · spark-core](spark-core-sparktenanttheme.md) |
| 0.34 | 2 | [LargeTopAppBar](spark-largetopappbar.md), [MediumTopAppBar](spark-mediumtopappbar.md) |
| 0.35 | 1 | [FileUploadPattern](spark-fileuploadpattern.md) |
| 0.35 | 1 | [ModalNavigationDrawer](spark-modalnavigationdrawer.md) |
| 0.35 | 1 | [FormItemInput](../ant-design-ant-design/antd-formiteminput.md) |
| 0.35 | 1 | [DismissibleNavigationDrawer](spark-dismissiblenavigationdrawer.md) |
| 0.35 | 2 | [PermanentNavigationDrawer](spark-permanentnavigationdrawer.md), [SparkPermanentNavigationDrawer](spark-sparkpermanentnavigationdrawer.md) |
| 0.36 | 1 | [BadgedBox](spark-badgedbox.md) |
| 0.36 | 1 | [PermanentDrawerSheet](spark-permanentdrawersheet.md) |
| 0.36 | 1 | [PreviewTheme](spark-core-previewtheme.md) |
| 0.36 | 1 | [FileUploadSingleButton](spark-fileuploadsinglebutton.md) |
| 0.36 | 1 | [NavigationRail](spark-navigationrail.md) |
| 0.36 | 1 | [ButtonSingleSelect](spark-buttonsingleselect.md) |
| 0.36 | 1 | [SparkTabGroup](spark-sparktabgroup.md) |
| 0.36 | 2 | [ChipOutlined](spark-chipoutlined.md), [ChipTinted](spark-chiptinted.md) |
| 0.36 | 1 | [BottomAppBar](spark-bottomappbar.md) |
| 0.36 | 1 | [SparkNavigationRail](spark-sparknavigationrail.md) |
| 0.36 | 1 | [CollapsePanel](../ant-design-ant-design/antd-collapsepanel.md) |
| 0.36 | 2 | [IconToggleButtonSample](spark-catalog-icontogglebuttonsample.md), [TagSample](spark-catalog-tagsample.md) |
| 0.36 | 3 | [TagFilled](spark-tagfilled.md), [TagOutlined](spark-tagoutlined.md), [TagTinted](spark-tagtinted.md) |
| 0.36 | 1 | [SparkTenantTheme · spark-catalog](spark-catalog-sparktenanttheme.md) |
| 0.36 | 1 | [SectionHeadline](spark-sectionheadline.md) |
| 0.36 | 2 | [SegmentedGauge](spark-segmentedgauge.md), [SegmentedGaugeShort](spark-segmentedgaugeshort.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/textfields/SparkTextFieldImpl.kt`
- Read on 2026-12-02
- Fingerprint `b74ad004ec40`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
