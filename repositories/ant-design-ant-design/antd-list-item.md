---
component: ant-design/ant-design#components/list/Item.tsx:List.Item
name: List.Item
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 72.19
dimensions:
  accessibility: null
  api-design: 0.75
  code-quality: 0.9921
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 0.8
  performance: 0.5
  resilience: 0.0556
  security: 1
  testing: 0.58
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - input-naming
  - null-tolerance
  - pluralization
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/tabs/index.tsx:Tabs
  - ant-design/ant-design#components/list/Item.tsx:Meta
  - ant-design/ant-design#components/button/ButtonGroup.tsx:Button.Group
  - ant-design/ant-design#components/form/ErrorList.tsx:Form.ErrorList
  - ant-design/ant-design#components/timeline/Timeline.tsx:Timeline
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 0bf58ae3d887
---

# List.Item

[← all components](../../README.md) · 72.2 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title List.Item
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["List.Item"]{1.000, 0.750, 0.143, 0.580, 0.500, 0.992, 1.000, 0.800, 0.056, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 75% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 58%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 99% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 6%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, classNames, children, prefixCls, style, styles, extra, actions, colStyle. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing optional inputs | Resilience & Error Handling | 11% | Every optional input can be left out without breaking the component. | Add defensive access for the 8 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. |
| Input naming | API Design | 50% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: extra (slot). |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Col  text from prop
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Col](antd-col.md) | `../grid` | 77.1 |

## How it compares

```mermaid
quadrantChart
    title List.Item
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    List.Item: [0.93, 0.50] radius: 8, color: #1a7f37
    Tabs: [0.82, 0.50]
    Meta: [0.80, 0.43]
    Button.Group: [0.33, 0.61]
    Form.ErrorList: [0.33, 0.52]
    Timeline: [0.28, 0.10]
    CollapsePanel: [0.22, 0.63]
    Indicator: [0.14, 0.10]
    Breadcrumb: [0.08, 0.40]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.24 | 1 | [Tabs](antd-tabs.md) |
| 0.25 | 1 | [Meta](antd-meta.md) |
| 0.27 | 1 | [Button.Group](antd-button-group.md) |
| 0.27 | 1 | [Form.ErrorList](antd-form-errorlist.md) |
| 0.27 | 1 | [Timeline](antd-timeline.md) |
| 0.28 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.28 | 1 | [Indicator](antd-indicator.md) |
| 0.29 | 1 | [Breadcrumb](antd-breadcrumb.md) |
| 0.29 | 1 | [LinkBox.Raised](../leboncoin-spark-web/spark-ui-components-linkbox-raised.md) |
| 0.30 | 1 | [FormItemInput](antd-formiteminput.md) |
| 0.30 | 1 | [PurePanel · antd](antd-components-float-button-purepanel-purepanel.md) |
| 0.30 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.31 | 1 | [Table.Body](../leboncoin-spark-web/spark-ui-components-table-body.md) |
| 0.31 | 1 | [BottomAppBar](../leboncoin-spark-android/spark-bottomappbar.md) |
| 0.31 | 1 | [StatusProvider](antd-statusprovider.md) |
| 0.31 | 1 | [Form.List](antd-form-list.md) |
| 0.31 | 1 | [PermanentDrawerSheet](../leboncoin-spark-android/spark-permanentdrawersheet.md) |
| 0.31 | 1 | [TooltipBox](../leboncoin-spark-android/spark-tooltipbox.md) |
| 0.32 | 1 | [NavigationRail](../leboncoin-spark-android/spark-navigationrail.md) |
| 0.32 | 2 | [PermanentNavigationDrawer](../leboncoin-spark-android/spark-permanentnavigationdrawer.md), [SparkPermanentNavigationDrawer](../leboncoin-spark-android/spark-sparkpermanentnavigationdrawer.md) |
| 0.32 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.32 | 1 | [BadgedBox](../leboncoin-spark-android/spark-badgedbox.md) |
| 0.32 | 1 | [ComboboxList](../mui-base-ui/base-ui-react-comboboxlist.md) |
| 0.32 | 1 | [NavigationMenuViewport](../mui-base-ui/base-ui-react-navigationmenuviewport.md) |
| 0.32 | 1 | [Table.BulkBar](../leboncoin-spark-web/spark-ui-components-table-bulkbar.md) |
| 0.32 | 1 | [Breadcrumb.Item](antd-breadcrumb-item.md) |
| 0.33 | 1 | [SwitcherIconCom](antd-switchericoncom.md) |
| 0.33 | 2 | [CenterAlignedTopAppBar](../leboncoin-spark-android/spark-centeralignedtopappbar.md), [TopAppBar](../leboncoin-spark-android/spark-topappbar.md) |
| 0.33 | 1 | [Rate](antd-rate.md) |
| 0.33 | 1 | [SparkNavigationRail](../leboncoin-spark-android/spark-sparknavigationrail.md) |
| 0.33 | 1 | [PureList](antd-components-notification-purelist-purelist.md) |
| 0.33 | 1 | [PurePanel · antd](antd-components-popover-purepanel-purepanel.md) |
| 0.33 | 1 | [ConfiguratorComponentsScreen](../leboncoin-spark-android/spark-catalog-configuratorcomponentsscreen.md) |
| 0.33 | 5 | [DismissibleDrawerSheet](../leboncoin-spark-android/spark-dismissibledrawersheet.md), [ModalDrawerSheet](../leboncoin-spark-android/spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](../leboncoin-spark-android/spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](../leboncoin-spark-android/spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](../leboncoin-spark-android/spark-sparkpermanentdrawersheet.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/list/Item.tsx`
- Read on 2026-12-02
- Fingerprint `0bf58ae3d887`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
