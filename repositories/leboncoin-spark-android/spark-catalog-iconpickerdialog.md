---
component: leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/icons/IconPickerDialog.kt:IconPickerDialog
name: IconPickerDialog
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 54.66
dimensions:
  accessibility: null
  api-design: 0.8958
  code-quality: 0.9875
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: 0.5714
  performance: 0.3334
  resilience: 0.75
  security: 1
  testing: 0
  token-compliance: 0.4
  versioning: null
findings: 15
failing:
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - error-containment
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - pluralization
  - spacing-tokens
  - state-coverage
  - test-existence
  - text-overflow-handling
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/ColorSelector.kt:ColorPickerDialog
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/ComponentsScreen.kt:ComponentsListScreen
  - leboncoin/spark-android#catalog/src/main/kotlin/com/adevinta/spark/catalog/BenchmarkIconsActivity.kt:BenchmarkIconsGrid
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/CatalogApp.kt:HomeTabBar
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/DropdownEnum.kt:DropdownEnum
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 1780859b6974
---

# IconPickerDialog

[← all components](../../README.md) · 54.7 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title IconPickerDialog
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["IconPickerDialog"]{0.400, 0.896, 0.071, 0.000, 0.333, 0.988, 1.000, 0.571, 0.750, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 2 | 40%, below threshold |
| API Design | 0.10 | 70% | 5 of 7 | 90% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 99% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 3 | 57% |
| Resilience & Error Handling | 0.05 | 50% | 2 of 3 | 75% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 19 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: showDialog, onDismissRequest, onIconSelected, modifier, currentIcon, allowNullSelection. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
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

4 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ModalScaffold
├─ TrackScrollJank
├─ LazyVerticalGrid  4 styles
└─ Text              text from i18n
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [ModalScaffold](spark-modalscaffold.md) | — | 78.0 |
| [TrackScrollJank](spark-catalog-trackscrolljank.md) | — | 57.5 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [IconPickerItem](spark-catalog-iconpickeritem.md) | 63.9 |

## How it compares

```mermaid
quadrantChart
    title IconPickerDialog
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    IconPickerDialog: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorPickerDialog: [0.82, 0.33]
    ComponentsListScreen: [0.70, 0.34]
    BenchmarkIconsGrid: [0.27, 0.18]
    HomeTabBar: [0.20, 0.59]
    DropdownEnum: [0.18, 0.68]
    FileUploadList: [0.18, 0.90]
    ButtonGroup: [0.18, 0.68]
    ConfiguredBottomSheet: [0.08, 0.47]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.33 | 1 | [ColorPickerDialog](spark-catalog-colorpickerdialog.md) |
| 0.34 | 1 | [ComponentsListScreen](spark-catalog-adevinta-spark-catalog-examples-componentsscreen-7a753385-componentslistscreen.md) |
| 0.39 | 1 | [BenchmarkIconsGrid](catalog-benchmarkiconsgrid.md) |
| 0.40 | 1 | [HomeTabBar](spark-catalog-hometabbar.md) |
| 0.41 | 1 | [DropdownEnum](spark-catalog-dropdownenum.md) |
| 0.41 | 1 | [FileUploadList](spark-fileuploadlist.md) |
| 0.41 | 1 | [ButtonGroup](spark-catalog-buttongroup.md) |
| 0.42 | 1 | [ConfiguredBottomSheet](spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-configuredbottomsheet.md) |
| 0.42 | 1 | [ComponentsScreen](spark-catalog-componentsscreen.md) |
| 0.42 | 1 | [RepeatOnLongPress](spark-repeatonlongpress.md) |
| 0.42 | 1 | [SectionHeader](spark-catalog-sectionheader.md) |
| 0.42 | 1 | [ComponentItem](spark-catalog-componentitem.md) |
| 0.43 | 2 | [ListContent · spark-catalog](spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-listcontent.md), [ListContent · spark-catalog](spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-listcontent.md) |
| 0.43 | 1 | [AppIcon](spark-catalog-appicon.md) |
| 0.43 | 1 | [HookModal](../ant-design-ant-design/antd-hookmodal.md) |
| 0.43 | 1 | [CommandRerenderTest](../sveltejs-kit/tests-commandrerendertest.md) |
| 0.43 | 1 | [Progressbar](spark-progressbar.md) |
| 0.43 | 1 | [IconPickerItem](spark-catalog-iconpickeritem.md) |
| 0.43 | 1 | [Icon](spark-core-icon.md) |
| 0.43 | 1 | [NzTreeNodeCheckbox](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodecheckbox.md) |
| 0.43 | 1 | [BottomSheetScaffoldSample](spark-bottomsheetscaffoldsample.md) |
| 0.43 | 1 | [TooltipDemoDelayDuration](../huntabyte-bits-ui/docs-tooltipdemodelayduration.md) |
| 0.43 | 1 | [SparkUISegmentedGauge](../leboncoin-spark-ios/spark-sparkuisegmentedgauge.md) |
| 0.43 | 1 | [NzColorBlock](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcolorblock.md) |
| 0.43 | 1 | [AccordionDemoTransitions](../huntabyte-bits-ui/docs-accordiondemotransitions.md) |
| 0.43 | 1 | [DropdownMenu](spark-dropdownmenu.md) |
| 0.43 | 1 | [ConfiguratorComponentScreen](spark-catalog-configuratorcomponentscreen.md) |
| 0.43 | 1 | [SparkUITag](../leboncoin-spark-ios/spark-sparkuitag.md) |
| 0.44 | 1 | [Callout](../huntabyte-bits-ui/docs-callout.md) |
| 0.44 | 1 | [ConfigedSegmentedControl](spark-catalog-configedsegmentedcontrol.md) |
| 0.44 | 1 | [Chip](spark-chip.md) |
| 0.44 | 1 | [WipIllustration](spark-catalog-wipillustration.md) |
| 0.44 | 1 | [ConfiguratorComponentsScreen](spark-catalog-configuratorcomponentsscreen.md) |
| 0.44 | 1 | [EmptyExamplesState](spark-catalog-emptyexamplesstate.md) |
| 0.44 | 3 | [DimsView](../leboncoin-spark-ios/sparkdemo-dimsview.md), [ElevationView](../leboncoin-spark-ios/sparkdemo-elevationview.md), [LayoutView](../leboncoin-spark-ios/sparkdemo-layoutview.md) |
| 0.44 | 1 | [NzTreeNodeBuiltinCheckbox](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodebuiltincheckbox.md) |
| 0.44 | 1 | [CircularProgressIndicator](spark-circularprogressindicator.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/icons/IconPickerDialog.kt`
- Read on 2026-12-02
- Fingerprint `1780859b6974`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
