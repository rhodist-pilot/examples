---
component: leboncoin/spark-ios#Modules/Components/TextInput/Sources/Core/TextField/View/SwiftUI/Deprecated/TextFieldView.swift:TextFieldView
name: TextFieldView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 70.83
dimensions:
  accessibility: null
  api-design: 0.8333
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.5714
  i18n: null
  performance: 1
  resilience: 1
  security: 1
  testing: 0.54
  token-compliance: 0.2743
  versioning: 1
findings: 8
failing:
  - accessibility-tests
  - component-description
  - edge-case-coverage
  - input-naming
  - spacing-tokens
  - style-overrides
  - theme-compatibility
  - usage-examples
similar:
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxEmpty.tsx:Combobox.Empty
  - leboncoin/spark-ios#Modules/Common/Sources/Core/Scaled/Stack/SwiftUI/SparkHStack.swift:SparkHStack
  - leboncoin/spark-ios#Modules/Common/Sources/Core/Scaled/Stack/SwiftUI/SparkLazyHStack.swift:SparkLazyHStack
  - leboncoin/spark-ios#Modules/Common/Sources/Core/Scaled/Stack/SwiftUI/SparkLazyVStack.swift:SparkLazyVStack
  - leboncoin/spark-ios#Modules/Common/Sources/Core/Scaled/Stack/SwiftUI/SparkVStack.swift:SparkVStack
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: a136e1f301c5
---

# TextFieldView

[← all components](../../README.md) · 70.8 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TextFieldView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["TextFieldView"]{0.274, 0.833, 0.571, 0.540, 1.000, 1.000, 1.000, 1.000, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 3 | 27%, below threshold |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 4 of 6 | 57%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 54%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: leftView (slot), rightView (slot), text (ref). |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
VStack                    1 styles, 1 hardcoded
└─ TextFieldViewInternal
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **VStack** — 1 hardcoded style value that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [TextFieldViewInternal](sparkcomponenttextinput-textfieldviewinternal.md) | — | 62.5 |

## How it compares

```mermaid
quadrantChart
    title TextFieldView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TextFieldView: [0.93, 0.50] radius: 8, color: #1a7f37
    Combobox.Empty: [0.82, 0.67]
    SparkHStack +3 tied: [0.66, 0.50]
    SparkTabItem: [0.65, 0.84]
    SparkSegmentedControlItem: [0.40, 0.84]
    Drawer.Body: [0.31, 0.69]
    SparkFileUploadButton: [0.28, 0.78]
    AlertDialog.Body +1 tied: [0.23, 0.74]
    TextFieldCommonConfigurationView: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.36 | 1 | [Combobox.Empty](../leboncoin-spark-web/spark-ui-components-combobox-empty.md) |
| 0.37 | 4 | [SparkHStack](sparkcommon-sparkhstack.md), [SparkLazyHStack](sparkcommon-sparklazyhstack.md), [SparkLazyVStack](sparkcommon-sparklazyvstack.md), [SparkVStack](sparkcommon-sparkvstack.md) |
| 0.37 | 1 | [SparkTabItem](sparkcomponenttab-sparktabitem.md) |
| 0.37 | 1 | [SparkSegmentedControlItem](sparkcomponentsegmentedcontrol-sparksegmentedcontrolitem.md) |
| 0.37 | 1 | [Drawer.Body](../leboncoin-spark-web/spark-ui-components-drawer-body.md) |
| 0.37 | 1 | [SparkFileUploadButton](sparkcomponentfileupload-sparkfileuploadbutton.md) |
| 0.37 | 2 | [AlertDialog.Body](../leboncoin-spark-web/spark-ui-components-alertdialog-body.md), [Dialog.Body](../leboncoin-spark-web/spark-ui-components-dialog-body.md) |
| 0.38 | 1 | [TextFieldCommonConfigurationView](sparkdemo-textfieldcommonconfigurationview.md) |
| 0.38 | 1 | [TextFieldAddons](sparkcomponenttextinput-textfieldaddons.md) |
| 0.38 | 1 | [FileUpload.PreviewImage](../leboncoin-spark-web/spark-ui-components-fileupload-previewimage.md) |
| 0.38 | 1 | [SelectionCardContainer](../leboncoin-spark-android/spark-selectioncardcontainer.md) |
| 0.38 | 1 | [CatalogTabBar](../leboncoin-spark-android/spark-catalog-catalogtabbar.md) |
| 0.38 | 1 | [RadioButtonGroupView](sparkcomponentradiobutton-radiobuttongroupview.md) |
| 0.39 | 1 | [SparkAdaptiveStack](sparkcommon-sparkadaptivestack.md) |
| 0.39 | 2 | [Combobox.Label](../leboncoin-spark-web/spark-ui-components-combobox-label.md), [Dropdown.Label](../leboncoin-spark-web/spark-ui-components-dropdown-label.md) |
| 0.39 | 1 | [NavigationBarItemLayout](../leboncoin-spark-android/spark-catalog-navigationbaritemlayout.md) |
| 0.39 | 1 | [BackLayerTransition](../leboncoin-spark-android/spark-catalog-backlayertransition.md) |
| 0.39 | 2 | [SparkOptionalHStack](sparkcommon-sparkoptionalhstack.md), [SparkOptionalVStack](sparkcommon-sparkoptionalvstack.md) |
| 0.39 | 1 | [TabLayout](../leboncoin-spark-android/spark-tablayout.md) |
| 0.39 | 1 | [SparkTab](sparkcomponenttab-sparktab.md) |
| 0.39 | 1 | [SlotArea](../leboncoin-spark-android/spark-core-slotarea.md) |
| 0.39 | 1 | [Combobox.Trigger](../leboncoin-spark-web/spark-ui-components-combobox-trigger.md) |
| 0.39 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.39 | 1 | [ScenarioShowcase](../leboncoin-spark-android/catalog-scenarioshowcase.md) |
| 0.39 | 1 | [SparkSegmentedGauge](../leboncoin-spark-android/spark-sparksegmentedgauge.md) |
| 0.39 | 1 | [LabelledDivider](../leboncoin-spark-android/spark-labelleddivider.md) |
| 0.39 | 1 | [SparkTextField](sparkcomponenttextinput-sparktextfield.md) |
| 0.40 | 1 | [Tabs.Trigger](../leboncoin-spark-web/spark-ui-components-tabs-trigger.md) |
| 0.40 | 1 | [AnimatedNullableVisibility](../leboncoin-spark-android/spark-catalog-animatednullablevisibility.md) |
| 0.40 | 1 | [ScrollingList.Controls](../leboncoin-spark-web/spark-ui-components-scrollinglist-controls.md) |
| 0.40 | 1 | [Dropdown.Divider](../leboncoin-spark-web/spark-ui-components-dropdown-divider.md) |
| 0.40 | 2 | [ProgressTrackerHorizontalView](sparkcomponentprogresstracker-progresstrackerhorizontalview.md), [ProgressTrackerVerticalView](sparkcomponentprogresstracker-progresstrackerverticalview.md) |
| 0.40 | 1 | [Skeleton.Node](../ant-design-ant-design/antd-skeleton-node.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/TextInput/Sources/Core/TextField/View/SwiftUI/Deprecated/TextFieldView.swift`
- Read on 2026-12-02
- Fingerprint `a136e1f301c5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
