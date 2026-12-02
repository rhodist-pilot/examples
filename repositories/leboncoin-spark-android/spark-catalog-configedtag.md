---
component: leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/tags/TagsConfigurator.kt:ConfigedTag
name: ConfigedTag
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 62.16
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.375
  i18n: null
  performance: 0.3334
  resilience: 0.5
  security: 1
  testing: 0
  token-compliance: 0.66
  versioning: null
findings: 12
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - few-runtime-dependencies
  - input-documentation
  - loading-state-handling
  - spacing-tokens
  - test-existence
  - theme-compatibility
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/CheckBox.kt:CheckboxCardStates
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/card/CardHighlightedConfigurator.kt:ConfiguredHighlightedCard
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/bottomsheet/handle/DragHandle.kt:DragHandle
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/SparkTextField.kt:OutlinedBorderContainerBox
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/buttons/RebrandedIconButtonsConfigurator.kt:ConfiguredRebrandedIconButton
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 92857d896116
---

# ConfigedTag

[← all components](../../README.md) · 62.2 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title ConfigedTag
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ConfigedTag"]{0.660, 1.000, 0.375, 0.000, 0.333, 1.000, 1.000, 0.500, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 3 of 5 | 66% |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 19 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, style, tagText, intent, icon. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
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

5 elements, nested 3 deep: 0 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Surface            1 styles
└─ Box             1 styles, 1 hardcoded
   ├─ TagFilled    when intent is not 'Surface' or style is 'Filled' and style is 'Filled'
   ├─ TagOutlined  when intent is not 'Surface' or style is 'Filled' and style is 'Outlined'
   └─ TagTinted    when intent is not 'Surface' or style is 'Filled' and style is 'Tinted'
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Box** — 1 hardcoded style value that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| TagFilled | — | _not audited_ |
| TagOutlined | — | _not audited_ |
| [TagTinted](spark-tagtinted.md) | — | 72.3 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title ConfigedTag
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ConfigedTag: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxCardStates: [0.82, 0.66]
    ConfiguredHighlightedCard: [0.56, 0.63]
    DragHandle: [0.46, 0.62]
    OutlinedBorderContainerBox: [0.28, 0.90]
    ConfiguredRebrandedIconButton: [0.20, 0.35]
    ProgressBarContainerUIView: [0.17, 0.78]
    SparkUISpinner: [0.10, 0.65]
    TagView: [0.08, 0.54]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [CheckboxCardStates](spark-checkboxcardstates.md) |
| 0.27 | 1 | [ConfiguredHighlightedCard](spark-catalog-configuredhighlightedcard.md) |
| 0.27 | 1 | [DragHandle](spark-draghandle.md) |
| 0.29 | 1 | [OutlinedBorderContainerBox](spark-outlinedbordercontainerbox.md) |
| 0.30 | 1 | [ConfiguredRebrandedIconButton](spark-catalog-configuredrebrandediconbutton.md) |
| 0.30 | 1 | [ProgressBarContainerUIView](../leboncoin-spark-ios/spark-progressbarcontaineruiview.md) |
| 0.30 | 1 | [SparkUISpinner](../leboncoin-spark-ios/spark-sparkuispinner.md) |
| 0.31 | 1 | [TagView](../leboncoin-spark-ios/sparkcomponenttag-tagview.md) |
| 0.31 | 1 | [SparkBadge](spark-sparkbadge.md) |
| 0.31 | 1 | [Track](spark-track.md) |
| 0.31 | 1 | [WaSkeleton](../shoelace-style-webawesome/awesome-me-webawesome-waskeleton.md) |
| 0.31 | 2 | [HorizontalDivider](spark-horizontaldivider.md), [VerticalDivider](spark-verticaldivider.md) |
| 0.32 | 1 | [ConfigedSegmentedControl](spark-catalog-configedsegmentedcontrol.md) |
| 0.32 | 1 | [TreeNode](../tusen-ai-naive-ui/naive-ui-treenode.md) |
| 0.32 | 2 | [Indicator · spark](spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.32 | 1 | [IconDemoScreen](spark-catalog-icondemoscreen.md) |
| 0.32 | 1 | [Col](../ant-design-ant-design/antd-col.md) |
| 0.32 | 1 | [Indicator · spark](spark-segmentedcontrol-segmentedcontroldefaults-ded196ab-indicator.md) |
| 0.32 | 2 | [LabeledCheckboxGroupExample](spark-catalog-labeledcheckboxgroupexample.md), [LabeledRadioButtonGroupExample](spark-catalog-labeledradiobuttongroupexample.md) |
| 0.32 | 1 | [FileUploadPreviewGroupComponentView](../leboncoin-spark-ios/sparkdemo-fileuploadpreviewgroupcomponentview.md) |
| 0.32 | 1 | [IconUIView](../leboncoin-spark-ios/spark-iconuiview.md) |
| 0.33 | 1 | [SpinnerView](../leboncoin-spark-ios/sparkcomponentspinner-spinnerview.md) |
| 0.33 | 1 | [RatingInputSample](spark-catalog-ratinginputsample.md) |
| 0.33 | 1 | [RatingFull](spark-catalog-ratingfull.md) |
| 0.33 | 1 | [Cell](spark-cell.md) |
| 0.33 | 1 | [CatalogTabBar](spark-catalog-catalogtabbar.md) |
| 0.33 | 2 | [SparkUIRatingDisplay](../leboncoin-spark-ios/spark-sparkuiratingdisplay.md), [SparkUIXXX](../leboncoin-spark-ios/spark-claude-skills-spark-component-view-template-uikit-sparkuixxx-sparkuixxx.md) |
| 0.33 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.33 | 1 | [Colors](spark-core-colors.md) |
| 0.33 | 2 | [ButtonSample](spark-buttonsample.md), [RatingsScenario](spark-catalog-ratingsscenario.md) |
| 0.33 | 1 | [SparkSegmentedGauge](spark-sparksegmentedgauge.md) |
| 0.33 | 1 | [Card.Grid](../ant-design-ant-design/antd-card-grid.md) |
| 0.33 | 1 | [Space.Compact](../ant-design-ant-design/antd-space-compact.md) |
| 0.33 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.33 | 1 | [WaToast](../shoelace-style-webawesome/awesome-me-webawesome-watoast.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/tags/TagsConfigurator.kt`
- Read on 2026-12-02
- Fingerprint `92857d896116`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
