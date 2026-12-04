# Since the last report

[← the audit](README.md)

8140 components are in both reports: 962 scored higher and 296 lower. 6 are new. 19 more are other versions or copies of components counted here, and are not compared on their own. The average score went from 63.6 to 63.9. Of that change, +0.3 came from changes to the components in both reports, and 0.0 from components arriving and leaving.

## Scores

A contract change moved 315 scores, changes to the components, or to how Rhodist reads them, moved 940 scores and both together moved 3 scores. Rhodist was also updated since the last report, and a new version can read a component differently even when its code has not changed, so a score credited to a component may have moved because of Rhodist.

**Largest falls**

| Component | Repository | Before | After | Moved by |
| :--- | :--- | ---: | ---: | :--- |
| [A11YLabel](repositories/leboncoin-spark-ios/spark-a11ylabel.md) | leboncoin/spark-ios | 82.0 | 73.7 | component or Rhodist |
| [ButtonUIView](repositories/leboncoin-spark-ios/spark-buttonuiview.md) | leboncoin/spark-ios | 69.8 | 63.2 | component or Rhodist |
| [TextEditorUIView](repositories/leboncoin-spark-ios/spark-texteditoruiview.md) | leboncoin/spark-ios | 80.6 | 75.6 | component or Rhodist |
| [ChipContent](repositories/leboncoin-spark-android/spark-chipcontent.md) | leboncoin/spark-android | 79.4 | 74.6 | component or Rhodist |
| [SparkUISlider](repositories/leboncoin-spark-ios/spark-sparkuislider.md) | leboncoin/spark-ios | 77.4 | 73.2 | component or Rhodist |
| [ChipOutlined](repositories/leboncoin-spark-android/spark-chipoutlined.md) | leboncoin/spark-android | 88.6 | 85.0 | component or Rhodist |
| [ChipTinted](repositories/leboncoin-spark-android/spark-chiptinted.md) | leboncoin/spark-android | 88.6 | 85.0 | component or Rhodist |
| [SparkUIRatingDisplay](repositories/leboncoin-spark-ios/spark-sparkuiratingdisplay.md) | leboncoin/spark-ios | 76.9 | 73.6 | component or Rhodist |
| [SparkUIXXX](repositories/leboncoin-spark-ios/spark-claude-skills-spark-component-view-template-uikit-sparkuixxx-sparkuixxx.md) | leboncoin/spark-ios | 76.3 | 73.0 | component or Rhodist |
| [BadgeUIView](repositories/leboncoin-spark-ios/spark-badgeuiview.md) | leboncoin/spark-ios | 64.7 | 62.0 | component or Rhodist |

**Largest rises**

| Component | Repository | Before | After | Moved by |
| :--- | :--- | ---: | ---: | :--- |
| [PreviewTheme](repositories/leboncoin-spark-android/spark-core-previewtheme.md) | leboncoin/spark-android | 42.4 | 59.7 | component or Rhodist |
| [PreviewWrapper](repositories/leboncoin-spark-android/spark-core-previewwrapper.md) | leboncoin/spark-android | 46.0 | 63.2 | component or Rhodist |
| [TagView](repositories/leboncoin-spark-ios/sparkcomponenttag-tagview.md) | leboncoin/spark-ios | 64.4 | 81.2 | component or Rhodist |
| [SparkTag](repositories/leboncoin-spark-ios/sparkcomponenttag-sparktag.md) | leboncoin/spark-ios | 63.2 | 79.3 | component or Rhodist |
| [Elevated](repositories/leboncoin-spark-android/spark-elevated.md) | leboncoin/spark-android | 69.7 | 85.5 | component or Rhodist |
| [Flat](repositories/leboncoin-spark-android/spark-flat.md) | leboncoin/spark-android | 69.7 | 85.5 | component or Rhodist |
| [HighlightElevated](repositories/leboncoin-spark-android/spark-highlightelevated.md) | leboncoin/spark-android | 69.7 | 85.5 | component or Rhodist |
| [HighlightFlat](repositories/leboncoin-spark-android/spark-highlightflat.md) | leboncoin/spark-android | 69.7 | 85.5 | component or Rhodist |
| [BadgeView](repositories/leboncoin-spark-ios/sparkcomponentbadge-badgeview.md) | leboncoin/spark-ios | 67.4 | 83.1 | component or Rhodist |
| [SparkStepper](repositories/leboncoin-spark-ios/sparkcomponentstepper-sparkstepper.md) | leboncoin/spark-ios | 61.7 | 77.1 | component or Rhodist |

## What is new

| Component | Repository | Score |
| :--- | :--- | ---: |
| [HorizontalRadioButtonCardGroupExample](repositories/leboncoin-spark-android/spark-catalog-horizontalradiobuttoncardgroupexample.md) | leboncoin/spark-android | 61.5 |
| [SwitchCardListExample](repositories/leboncoin-spark-android/spark-catalog-switchcardlistexample.md) | leboncoin/spark-android | 61.5 |
| [VerticalCheckboxCardGroupExample](repositories/leboncoin-spark-android/spark-catalog-verticalcheckboxcardgroupexample.md) | leboncoin/spark-android | 61.5 |
| [Indicator](repositories/leboncoin-spark-android/spark-com-adevinta-spark-components-gauge-segmentedgauge-1b7266ed-indicator.md) | leboncoin/spark-android | 73.5 |
| [SparkFeatureFlagProvider](repositories/leboncoin-spark-android/spark-core-sparkfeatureflagprovider.md) | leboncoin/spark-android | 63.3 |
| [Label](repositories/leboncoin-spark-android/spark-label.md) | leboncoin/spark-android | 60.4 |

## Dimensions

Each dimension's average, counting only the components it scored in both reports, so components that arrived or left do not change these numbers.

| Dimension | Last report | This report | Components |
| :--- | ---: | ---: | ---: |
| Testing | 16% | 16% | 8140 |
| Documentation | 18% | 18% | 8140 |
| Resilience & Error Handling | 20% | 20% | 5751 |
| Internationalization | 41% | 41% | 1697 |
| API Design | 55% | 55% | 8140 |
| Performance | 69% | 68% | 8140 |
| Accessibility | 71% | 71% | 4591 |
| Composition & Integration | 74% | 74% | 8140 |
| Code Quality | 96% | 96% | 8140 |
| Dependencies | 97% | 98% | 8140 |
| Design Token Compliance | 97% | 99% | 8140 |
| Security | 99% | 99% | 8140 |
| Versioning & Stability | 88% | 100% | 1483 |

## Findings

Each check whose results changed, counting only the components in both reports. "No longer failing" also includes components the check no longer applies to.

| Finding | Dimension | Failing before | Failing now | No longer failing | Newly failing |
| :--- | :--- | ---: | ---: | :--- | :--- |
| Peer dependencies | Dependencies | 311 | 0 | Accordion, Accordion.Item, Accordion.ItemContent, Accordion.ItemHeader, Accordion.ItemTrigger and 306 more | — |
| Semantic versioning | Versioning & Stability | 264 | 1 | A, Add, Affix, Alert, AlphaSlider and 258 more | — |
| Spacing tokens | Design Token Compliance | 256 | 136 | AllComponentsShowcase, AspectRatio, BadgedBoxIntentPreview, BadgeView, BaseSparkButton and 115 more | — |
| Color tokens | Design Token Compliance | 151 | 52 | AcmeButton, AlertDialog, BackdropScaffold, BadgeView, BaseSparkButton and 94 more | — |
| Border tokens | Design Token Compliance | 84 | 40 | AlertDialog, BackdropScaffold, BadgeView, BaseSparkButton, BaseSparkTag and 39 more | — |
| Typography tokens | Design Token Compliance | 57 | 29 | AccessibleCounterText, AvatarLetterState, BadgeView, BorderItemView, ChipSuggestion and 23 more | — |
| Style overrides | Composition & Integration | 2745 | 2727 | BadgeUIView, ButtonMainUIView, CheckboxUIView, ChipUIView, FormFieldUIView and 13 more | — |
| Shadow tokens | Design Token Compliance | 30 | 15 | BackdropScaffold, BaseSparkButton, DropShadowItemView, ExtendedFloatingActionButton, FloatingActionButton and 10 more | — |
| Usage examples | Documentation | 7728 | 7722 | Card, SparkSwitch, Standalone, Switch, SwitchCardPreviewContent and 1 more | — |
| Tree-shakability | Performance | 3815 | 3810 | AllComponentsShowcase, BenchmarkExampleItem, BenchmarkIconsGrid, ScenarioShowcase, SingleExampleShowcase | — |
| Migration tooling | Versioning & Stability | 2 | 1 | SparkIcon | — |
| Style footprint | Performance | 1 | 0 | Toaster | — |
| Input documentation | Documentation | 5353 | 5353 | CheckboxUIView | A11YLabel |
| Theme compatibility | Design Token Compliance | 173 | 174 | — | ChipContent |
| Composed content | Composition & Integration | 3808 | 3810 | — | ChipOutlined, ChipTinted |
| Controlled and uncontrolled state | API Design | 272 | 274 | — | ChipOutlined, ChipTinted |
| Button names | Accessibility | 55 | 58 | — | ChipDashed, ChipOutlined, ChipTinted |
| Input naming | API Design | 347 | 350 | — | Chip, ChipDashed, ChipSelectable |
| Input count | API Design | 269 | 273 | — | FormFieldUIView, SparkUIRatingDisplay, SparkUISlider, SparkUIXXX |
| Input defaults | API Design | 4183 | 4192 | — | A11YLabel, BadgeUIView, ButtonMainUIView, ButtonUIView, IconUIView and 4 more |
| Boolean inputs | API Design | 33 | 45 | — | ButtonUIView, CheckboxUIView, ChipUIView, FormFieldUIView, SparkUICheckbox and 7 more |
| Missing optional inputs | Resilience & Error Handling | 3833 | 3847 | — | A11YLabel, BadgeUIView, ButtonUIView, IconUIView, SparkUIChip and 9 more |

## The last report's closest pairs

When a pair is made more different, the two stop being each other's closest match. This shows where each now ranks among the other's closest matches. Distances are not compared, because they shift whenever components are added.

| Pair | Now |
| :--- | :--- |
| Button · Button | Still each other's closest match. |
| ClearPressResponder · FormFieldProvider | Still each other's closest match. |
| ClearPressResponder · RadioGroupProvider | RadioGroupProvider is ClearPressResponder's 2nd closest match, and ClearPressResponder is RadioGroupProvider's 1st closest match. |
| DirectiveTestHost · Src | Still each other's closest match. |
| CdkFooterRow · CdkHeaderRow | Still each other's closest match. |
| CdkFooterRow · CdkRow | CdkRow is CdkFooterRow's 2nd closest match, and CdkFooterRow is CdkRow's 1st closest match. |
| CdkHeaderRow · CdkRow | CdkRow is CdkHeaderRow's 2nd closest match, and CdkHeaderRow is CdkRow's 2nd closest match. |
| Icon · Icon | Still each other's closest match. |
| AccountBookFilled · AccountBookOutlined | Still each other's closest match. |
| AccountBookFilled · AccountBookTwoTone | AccountBookTwoTone is AccountBookFilled's 2nd closest match, and AccountBookFilled is AccountBookTwoTone's 1st closest match. |
