---
component: ant-design/ant-design#components/table/hooks/useFilter/FilterDropdown.tsx:FilterDropdown
name: FilterDropdown
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 49.99
dimensions:
  accessibility: null
  api-design: 0.6762
  code-quality: 0.6732
  composition: 0.625
  dependencies: 1
  documentation: 0.1429
  i18n: 1
  performance: 0.5
  resilience: 0.6667
  security: 1
  testing: 0
  token-compliance: 0.2629
  versioning: 1
findings: 17
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - simple-functions
  - small-files
  - spacing-tokens
  - style-overrides
  - test-existence
  - theme-compatibility
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/form/FormItemLabel.tsx:FormItemLabel
  - acme/design-system#feature-react-composition/src/Field/Field.tsx:Field
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/gauge/SegmentedGauge.kt:SparkSegmentedGauge
  - acme/design-system#feature-swiftui-module/Sources/AcmeTag/Tag.swift:Tag
  - leboncoin/spark-ios#Modules/Components/Tag/Sources/Core/View/UIKit/SparkUITag.swift:SparkUITag
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 5d4b310e98a5
---

# FilterDropdown

[← all components](../../README.md) · 50.0 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title FilterDropdown
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["FilterDropdown"]{0.263, 0.676, 0.143, 0.000, 0.500, 0.673, 1.000, 1.000, 0.667, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 3 | 26%, below threshold |
| API Design | 0.10 | 70% | 3 of 6 | 68%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 8 | 67%, below threshold |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 67% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: tablePrefixCls, prefixCls, dropdownPrefixCls, column, filterState, filterOnClose, filterMultiple, filterMode, filterSearch, columnKey, children, triggerFilter, locale, getPopupContainer, filterResetToDefaultFilteredValue, rootClassName. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 55 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input defaults | API Design | 33% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input count | API Design | 40% | The component takes few enough inputs to be understood at a glance. | The component takes 16 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| File size | Code Quality | 61% | The component is small enough to read in one sitting. | The component is 536 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/table/hooks/useFilter/FilterDropdown.tsx:247` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'onSelectKeys' |
| `components/table/hooks/useFilter/FilterDropdown.tsx:271` | `react/set-state-in-effect` | error | Calling setState synchronously within an effect can trigger cascading renders |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ span         text from prop
│  └─ children  text from prop  ·  slot: default
└─ Dropdown
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Dropdown](antd-dropdown.md) | `../../../dropdown` | 71.0 |

## How it compares

```mermaid
quadrantChart
    title FilterDropdown
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FilterDropdown: [0.93, 0.50] radius: 8, color: #1a7f37
    FormItemLabel: [0.82, 0.76]
    Field: [0.44, 0.75]
    SparkSegmentedGauge: [0.40, 0.73]
    Tag: [0.40, 0.68]
    SparkUITag: [0.35, 0.68]
    SparkUISegmentedGauge: [0.35, 0.81]
    SparkUIBadge: [0.15, 0.90]
    BenchmarkExampleItem: [0.08, 0.51]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.35 | 1 | [FormItemLabel](antd-formitemlabel.md) |
| 0.36 | 1 | [Field](../acme-design-system/fixture-feature-react-composition-field.md) |
| 0.36 | 1 | [SparkSegmentedGauge](../leboncoin-spark-android/spark-sparksegmentedgauge.md) |
| 0.36 | 1 | [Tag](../acme-design-system/acmetag-tag.md) |
| 0.36 | 1 | [SparkUITag](../leboncoin-spark-ios/spark-sparkuitag.md) |
| 0.36 | 1 | [SparkUISegmentedGauge](../leboncoin-spark-ios/spark-sparkuisegmentedgauge.md) |
| 0.37 | 1 | [SparkUIBadge](../leboncoin-spark-ios/spark-sparkuibadge.md) |
| 0.37 | 1 | [BenchmarkExampleItem](../leboncoin-spark-android/catalog-benchmarkexampleitem.md) |
| 0.37 | 1 | [Cell](antd-cell.md) |
| 0.37 | 1 | [Carousel](antd-carousel.md) |
| 0.37 | 1 | [ButtonGroupLayout](../leboncoin-spark-android/spark-catalog-buttongrouplayout.md) |
| 0.38 | 1 | [StepperFormScaffold](../leboncoin-spark-android/spark-stepperformscaffold.md) |
| 0.38 | 1 | [Space.Addon](antd-space-addon.md) |
| 0.38 | 1 | [NoCompactStyle](antd-nocompactstyle.md) |
| 0.38 | 1 | [NzTreeNodeTitle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodetitle.md) |
| 0.38 | 2 | [SparkOptionalHStack](../leboncoin-spark-ios/sparkcommon-sparkoptionalhstack.md), [SparkOptionalVStack](../leboncoin-spark-ios/sparkcommon-sparkoptionalvstack.md) |
| 0.38 | 1 | [AccessibleIcon](../radix-ui-primitives/radix-ui-react-accessible-icon-accessibleicon.md) |
| 0.38 | 1 | [DemoContainer](../huntabyte-bits-ui/docs-democontainer.md) |
| 0.38 | 1 | [Badge.Ribbon](antd-badge-ribbon.md) |
| 0.39 | 1 | [SparkAdaptiveStack](../leboncoin-spark-ios/sparkcommon-sparkadaptivestack.md) |
| 0.39 | 1 | [BadgedBoxIntentPreview](../leboncoin-spark-android/spark-badgedboxintentpreview.md) |
| 0.39 | 1 | [SelectionCardContainer](../leboncoin-spark-android/spark-selectioncardcontainer.md) |
| 0.39 | 1 | [ConfiguredHighlightedCard](../leboncoin-spark-android/spark-catalog-configuredhighlightedcard.md) |
| 0.39 | 1 | [Item](antd-item.md) |
| 0.39 | 1 | [LabelledDivider](../leboncoin-spark-android/spark-labelleddivider.md) |
| 0.39 | 1 | [EllipsisTooltip](antd-ellipsistooltip.md) |
| 0.39 | 2 | [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-configurator-samples-card-cardconfigurator-6ab910b9-cardcontent.md), [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-samples-card-cardhighlightedconfigurator-5648b5e4-cardcontent.md) |
| 0.39 | 1 | [LocaleProvider](antd-localeprovider.md) |
| 0.39 | 1 | [StatusProvider](antd-statusprovider.md) |
| 0.39 | 1 | [Space.Compact](antd-space-compact.md) |
| 0.40 | 4 | [SparkHStack](../leboncoin-spark-ios/sparkcommon-sparkhstack.md), [SparkLazyHStack](../leboncoin-spark-ios/sparkcommon-sparklazyhstack.md), [SparkLazyVStack](../leboncoin-spark-ios/sparkcommon-sparklazyvstack.md), [SparkVStack](../leboncoin-spark-ios/sparkcommon-sparkvstack.md) |
| 0.40 | 1 | [Table.BulkBarSelectedCount](../leboncoin-spark-web/spark-ui-components-table-bulkbarselectedcount.md) |
| 0.40 | 1 | [Skeleton.Node](antd-skeleton-node.md) |
| 0.40 | 1 | [NzCronExpressionLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionlabel.md) |
| 0.40 | 1 | [Icon](../leboncoin-spark-web/spark-ui-components-icon.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/table/hooks/useFilter/FilterDropdown.tsx`
- Read on 2026-12-02
- Fingerprint `5d4b310e98a5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
