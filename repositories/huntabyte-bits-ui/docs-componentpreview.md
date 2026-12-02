---
component: huntabyte/bits-ui#docs/src/lib/components/component-preview.svelte:ComponentPreview
name: ComponentPreview
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 58.59
dimensions:
  accessibility: null
  api-design: 0.6548
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.8194
  resilience: 0.2143
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 16
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - import-hygiene
  - input-defaults
  - input-documentation
  - input-naming
  - null-tolerance
  - pluralization
  - state-coverage
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/demo-code-container.svelte:DemoCodeContainer
  - huntabyte/bits-ui#docs/src/lib/components/demo-container.svelte:DemoContainer
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Component/ComponentViewable.swift:ComponentViewable
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/raycast/item.svelte:Item
  - ant-design/ant-design#components/form/ErrorList.tsx:Form.ErrorList
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 879a0fbf29da
---

# ComponentPreview

[← all components](../../README.md) · 58.6 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ComponentPreview
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ComponentPreview"]{1.000, 0.655, 0.000, 0.000, 0.819, 0.938, 1.000, 0.000, 0.214, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 5 | 65%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 82% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 21%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: preview, children, fileName, class, containerClass, size, name, nonExpandableItems, componentName, variant. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input defaults | API Design | 43% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 43% | Every optional input can be left out without breaking the component. | Add defensive access for the 4 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input naming | API Design | 50% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: preview (slot). |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

4 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 2 places where it accepts other content. Read from the source code; the component was never run.

```text
DemoContainer
└─ slot            slot: preview
DemoCodeContainer
└─ slot            slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [DemoCodeContainer](docs-democodecontainer.md) | `./demo-code-container.svelte` | 60.4 |
| [DemoContainer](docs-democontainer.md) | `./demo-container.svelte` | 64.0 |

## How it compares

```mermaid
quadrantChart
    title ComponentPreview
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ComponentPreview: [0.93, 0.50] radius: 8, color: #1a7f37
    DemoCodeContainer: [0.82, 0.52]
    DemoContainer: [0.50, 0.57]
    ComponentViewable: [0.25, 0.81]
    Item · docs: [0.22, 0.51]
    Form.ErrorList: [0.11, 0.69]
    BadgedBox: [0.09, 0.89]
    NavigationRail: [0.08, 0.90]
    SubItem: [0.08, 0.51]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.24 | 1 | [DemoCodeContainer](docs-democodecontainer.md) |
| 0.28 | 1 | [DemoContainer](docs-democontainer.md) |
| 0.32 | 1 | [ComponentViewable](../leboncoin-spark-ios/sparkdemo-componentviewable.md) |
| 0.32 | 1 | [Item · docs](docs-docs-src-lib-components-examples-command-raycast-item-item.md) |
| 0.34 | 1 | [Form.ErrorList](../ant-design-ant-design/antd-form-errorlist.md) |
| 0.34 | 1 | [BadgedBox](../leboncoin-spark-android/spark-badgedbox.md) |
| 0.34 | 1 | [NavigationRail](../leboncoin-spark-android/spark-navigationrail.md) |
| 0.34 | 1 | [SubItem](docs-subitem.md) |
| 0.34 | 2 | [PermanentNavigationDrawer](../leboncoin-spark-android/spark-permanentnavigationdrawer.md), [SparkPermanentNavigationDrawer](../leboncoin-spark-android/spark-sparkpermanentnavigationdrawer.md) |
| 0.35 | 1 | [ScrollingList.Controls](../leboncoin-spark-web/spark-ui-components-scrollinglist-controls.md) |
| 0.35 | 1 | [FloatingLayer](bits-ui-floatinglayer.md) |
| 0.35 | 1 | [Meta](../ant-design-ant-design/antd-meta.md) |
| 0.35 | 1 | [IconView](../leboncoin-spark-ios/sparkcomponenticon-iconview.md) |
| 0.35 | 1 | [PortalConsumer](bits-ui-portalconsumer.md) |
| 0.36 | 1 | [WaCallout](../shoelace-style-webawesome/awesome-me-webawesome-wacallout.md) |
| 0.36 | 1 | [Avatar.Group](../ant-design-ant-design/antd-avatar-group.md) |
| 0.36 | 1 | [Item · docs](docs-docs-src-lib-components-examples-command-vercel-item-item.md) |
| 0.36 | 8 | [EmphasizeDim1](../leboncoin-spark-android/spark-core-emphasizedim1.md), [EmphasizeDim2](../leboncoin-spark-android/spark-core-emphasizedim2.md), [EmphasizeDim3](../leboncoin-spark-android/spark-core-emphasizedim3.md), [EmphasizeDim4](../leboncoin-spark-android/spark-core-emphasizedim4.md), [EmphasizeDim5](../leboncoin-spark-android/spark-core-emphasizedim5.md), [EmphasizeDisable](../leboncoin-spark-android/spark-core-emphasizedisable.md) and 2 more |
| 0.36 | 1 | [TooltipBox](../leboncoin-spark-android/spark-tooltipbox.md) |
| 0.36 | 1 | [Indicator](../ant-design-ant-design/antd-indicator.md) |
| 0.36 | 1 | [SparkTenantTheme](../leboncoin-spark-android/spark-catalog-sparktenanttheme.md) |
| 0.36 | 1 | [Blueprint](docs-blueprint.md) |
| 0.36 | 1 | [Timeline](../ant-design-ant-design/antd-timeline.md) |
| 0.36 | 1 | [Table.Body](../leboncoin-spark-web/spark-ui-components-table-body.md) |
| 0.36 | 1 | [List.Item](../ant-design-ant-design/antd-list-item.md) |
| 0.36 | 1 | [SnackbarHost](../leboncoin-spark-android/spark-snackbarhost.md) |
| 0.36 | 1 | [PermanentDrawerSheet](../leboncoin-spark-android/spark-permanentdrawersheet.md) |
| 0.36 | 1 | [StatusProvider](../ant-design-ant-design/antd-statusprovider.md) |
| 0.36 | 1 | [Row](../ant-design-ant-design/antd-components-descriptions-row-row.md) |
| 0.36 | 1 | [Form.List](../ant-design-ant-design/antd-form-list.md) |
| 0.37 | 2 | [HorizontalDivider](../leboncoin-spark-android/spark-horizontaldivider.md), [VerticalDivider](../leboncoin-spark-android/spark-verticaldivider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/component-preview.svelte`
- Read on 2026-12-02
- Fingerprint `879a0fbf29da`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
