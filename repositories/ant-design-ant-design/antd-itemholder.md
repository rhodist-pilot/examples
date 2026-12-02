---
component: ant-design/ant-design#components/form/FormItem/ItemHolder.tsx:ItemHolder
name: ItemHolder
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 51.27
dimensions:
  accessibility: null
  api-design: 0.65
  code-quality: 0.9684
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 0.4
  performance: 0.5
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 0.4
  versioning: 1
findings: 15
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - pluralization
  - spacing-tokens
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/list/Item.tsx:Meta
  - ant-design/ant-design#components/transfer/Actions.tsx:Transfer.Operation
  - ant-design/ant-design#components/result/index.tsx:Result
  - ant-design/ant-design#components/empty/index.tsx:Empty
  - huntabyte/bits-ui#docs/src/lib/components/demo-code-container.svelte:DemoCodeContainer
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 21b15d306a20
---

# ItemHolder

[← all components](../../README.md) · 51.3 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ItemHolder
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ItemHolder"]{0.400, 0.650, 0.143, 0.000, 0.500, 0.968, 1.000, 0.400, 0.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 2 | 40%, below threshold |
| API Design | 0.10 | 70% | 3 of 5 | 65%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 97% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 40%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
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
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, rootClassName, style, errors, warnings, meta, children, fieldId, isRequired, onSubItemMetaChange. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 6 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

8 elements, nested 6 deep: 0 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div                                   text from computed
├─ Row                                text from computed
│  ├─ FormItemLabel
│  └─ FormItemInput
│     └─ NoStyleItemContext.Provider
│        └─ StatusProvider            text from prop
│           └─ children               text from prop  ·  slot: default
└─ div                                when marginBottom is true  ·  1 styles
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [FormItemInput](antd-formiteminput.md) | `../FormItemInput` | 73.6 |
| [FormItemLabel](antd-formitemlabel.md) | `../FormItemLabel` | 74.2 |
| NoStyleItemContext.Provider | `../context` | _not audited_ |
| Row | `../../grid` | _not audited_ |
| [StatusProvider](antd-statusprovider.md) | `./StatusProvider` | 63.6 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title ItemHolder
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ItemHolder: [0.93, 0.50] radius: 8, color: #1a7f37
    Meta: [0.82, 0.84]
    Transfer.Operation: [0.37, 0.85]
    Result: [0.32, 0.90]
    Empty: [0.17, 0.86]
    DemoCodeContainer: [0.16, 0.66]
    StatusProvider: [0.13, 0.72]
    BorderBeam: [0.08, 0.81]
    SparkSegmentedGauge: [0.08, 0.86]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 1 | [Meta](antd-meta.md) |
| 0.36 | 1 | [Transfer.Operation](antd-transfer-operation.md) |
| 0.36 | 1 | [Result](antd-result.md) |
| 0.37 | 1 | [Empty](antd-components-empty-index-empty.md) |
| 0.37 | 1 | [DemoCodeContainer](../huntabyte-bits-ui/docs-democodecontainer.md) |
| 0.38 | 1 | [StatusProvider](antd-statusprovider.md) |
| 0.38 | 1 | [BorderBeam](antd-borderbeam.md) |
| 0.38 | 1 | [SparkSegmentedGauge](../leboncoin-spark-android/spark-sparksegmentedgauge.md) |
| 0.38 | 1 | [Space.Addon](antd-space-addon.md) |
| 0.38 | 1 | [Button.Group](antd-button-group.md) |
| 0.39 | 1 | [Circle](antd-circle.md) |
| 0.39 | 1 | [Table.Grid](../leboncoin-spark-web/spark-ui-components-table-grid.md) |
| 0.39 | 1 | [Carousel](antd-carousel.md) |
| 0.39 | 1 | [Badge.Ribbon](antd-badge-ribbon.md) |
| 0.39 | 1 | [SubItem](../huntabyte-bits-ui/docs-subitem.md) |
| 0.39 | 1 | [Icon](../leboncoin-spark-web/spark-ui-components-icon.md) |
| 0.39 | 1 | [PurePanel](antd-components-message-purepanel-purepanel.md) |
| 0.40 | 1 | [Form.ErrorList](antd-form-errorlist.md) |
| 0.40 | 1 | [Item · antd](antd-item.md) |
| 0.40 | 1 | [ConfirmContent](antd-confirmcontent.md) |
| 0.40 | 1 | [List.Item](antd-list-item.md) |
| 0.40 | 1 | [Pagination](antd-pagination.md) |
| 0.40 | 1 | [Looper](antd-looper.md) |
| 0.40 | 1 | [Loader](../wobsoriano-svelte-sonner/svelte-sonner-loader.md) |
| 0.40 | 1 | [Carousel.Slide](../leboncoin-spark-web/spark-ui-components-carousel-slide.md) |
| 0.40 | 1 | [Item · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-examples-command-vercel-item-item.md) |
| 0.40 | 1 | [Skeleton.Node](antd-skeleton-node.md) |
| 0.40 | 1 | [DropdownMenuScrollPaddingTest](../sveltejs-kit/tests-dropdownmenuscrollpaddingtest.md) |
| 0.40 | 1 | [Affix](antd-affix.md) |
| 0.41 | 1 | [CircularMeter.Content](../leboncoin-spark-web/spark-ui-components-circularmeter-content.md) |
| 0.41 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.41 | 1 | [ToastViewport](../mui-base-ui/base-ui-react-toastviewport.md) |
| 0.41 | 1 | [AccessibleIcon](../radix-ui-primitives/radix-ui-react-accessible-icon-accessibleicon.md) |
| 0.41 | 1 | [Line](antd-line.md) |
| 0.41 | 1 | [CatalogTabBar](../leboncoin-spark-android/spark-catalog-catalogtabbar.md) |
| 0.41 | 1 | [Overlay](antd-components-popover-purepanel-overlay.md) |
| 0.41 | 1 | [Col](antd-col.md) |
| 0.41 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.41 | 1 | [Avatar.Placeholder](../leboncoin-spark-web/spark-ui-components-avatar-placeholder.md) |
| 0.41 | 1 | [ForwardBubbleList](../ant-design-x/ant-design-x-forwardbubblelist.md) |

## Where these numbers came from

- Source: `components/form/FormItem/ItemHolder.tsx`
- Read on 2026-12-02
- Fingerprint `21b15d306a20`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
