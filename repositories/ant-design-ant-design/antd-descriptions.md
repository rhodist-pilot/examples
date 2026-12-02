---
component: ant-design/ant-design#components/descriptions/index.tsx:Descriptions
name: Descriptions
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 73.92
dimensions:
  accessibility: null
  api-design: 0.7024
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.1619
  i18n: 0.48
  performance: 0.5
  resilience: 0.0334
  security: 1
  testing: 0.84
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-inputs
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - input-naming
  - null-tolerance
  - pluralization
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/timeline/Timeline.tsx:Timeline
  - ant-design/ant-design#components/space/index.tsx:Space
  - ant-design/ant-design#components/list/index.tsx:List
  - ant-design/ant-design#components/breadcrumb/Breadcrumb.tsx:Breadcrumb
  - ant-design/ant-design#components/badge/Badge.tsx:Badge
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: be100d239f48
---

# Descriptions

[← all components](../../README.md) · 73.9 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Descriptions
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Descriptions"]{1.000, 0.702, 0.162, 0.840, 0.500, 1.000, 1.000, 0.480, 0.033, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 6 | 70% |
| Documentation | 0.10 | 70% | 1 of 6 | 16%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 84% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 48%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 3%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 3 of 3 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input documentation | Documentation | 7% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, rootClassName, bordered, children, title, extra, column, layout, colon, labelStyle, contentStyle, classNames, styles, items. |
| Missing optional inputs | Resilience & Error Handling | 7% | Every optional input can be left out without breaking the component. | Add defensive access for the 14 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Input defaults | API Design | 8% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Input naming | API Design | 33% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: title (slot), extra (slot). |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

9 elements, nested 6 deep: 0 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
DescriptionsContext.Provider
└─ div                        text from computed
   ├─ div                     text from computed  ·  when hasTitle is true or hasExtra is true
   │  ├─ div                  text from prop  ·  when hasTitle is true
   │  └─ div                  text from prop  ·  when hasExtra is true
   └─ div
      └─ table
         └─ tbody             text from i18n
            └─ Row            for each item
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| DescriptionsContext.Provider | `./DescriptionsContext` | _not audited_ |
| Row | `./Row` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Descriptions
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Descriptions: [0.93, 0.50] radius: 8, color: #1a7f37
    Timeline: [0.82, 0.10]
    Space: [0.49, 0.44]
    List: [0.30, 0.38]
    Breadcrumb: [0.19, 0.36]
    Badge: [0.17, 0.45]
    List.Item: [0.10, 0.44]
    Cell: [0.09, 0.52]
    Result: [0.08, 0.48]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.35 | 1 | [Timeline](antd-timeline.md) |
| 0.38 | 1 | [Space](antd-space.md) |
| 0.39 | 1 | [List](antd-list.md) |
| 0.40 | 1 | [Breadcrumb](antd-breadcrumb.md) |
| 0.41 | 1 | [Badge](antd-badge.md) |
| 0.41 | 1 | [List.Item](antd-list-item.md) |
| 0.41 | 1 | [Cell](antd-cell.md) |
| 0.41 | 1 | [Result](antd-result.md) |
| 0.43 | 1 | [Divider](antd-divider.md) |
| 0.43 | 1 | [Spin](antd-spin.md) |
| 0.43 | 1 | [StatusProvider](antd-statusprovider.md) |
| 0.44 | 1 | [Empty](antd-components-empty-index-empty.md) |
| 0.44 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.44 | 1 | [Meta](antd-meta.md) |
| 0.44 | 1 | [PurePanel](antd-components-notification-purepanel-purepanel.md) |
| 0.44 | 1 | [Avatar.Group](antd-avatar-group.md) |
| 0.44 | 1 | [DemoCodeContainer](../huntabyte-bits-ui/docs-democodecontainer.md) |
| 0.44 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.45 | 1 | [Announce](../radix-ui-primitives/radix-ui-react-announce-announce.md) |
| 0.45 | 1 | [Tag](antd-tag.md) |
| 0.45 | 1 | [Tree](antd-tree.md) |
| 0.45 | 1 | [App](antd-app.md) |
| 0.46 | 1 | [DrawerPanel](antd-drawerpanel.md) |
| 0.46 | 1 | [Table.BulkBar](../leboncoin-spark-web/spark-ui-components-table-bulkbar.md) |
| 0.46 | 1 | [Card](antd-card.md) |
| 0.46 | 1 | [Badge.Ribbon](antd-badge-ribbon.md) |
| 0.46 | 1 | [FloatButton](antd-floatbutton.md) |
| 0.46 | 1 | [Carousel · @spark-ui/components](../leboncoin-spark-web/spark-ui-components-carousel.md) |
| 0.46 | 1 | [Carousel · antd](antd-carousel.md) |
| 0.46 | 1 | [Button.Group](antd-button-group.md) |
| 0.46 | 1 | [ScrollingList](../leboncoin-spark-web/spark-ui-components-scrollinglist.md) |
| 0.46 | 1 | [Collapse](antd-collapse.md) |
| 0.46 | 1 | [ItemHolder](antd-itemholder.md) |
| 0.46 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.46 | 1 | [Form](antd-form.md) |
| 0.47 | 1 | [NzTableInnerScroll](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztableinnerscroll.md) |
| 0.47 | 1 | [NzTableContent](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztablecontent.md) |
| 0.47 | 1 | [NzList](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlist.md) |
| 0.47 | 1 | [NzCheckList](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzchecklist.md) |
| 0.47 | 1 | [SegmentedGauge](../leboncoin-spark-web/spark-ui-components-segmentedgauge.md) |

## Where these numbers came from

- Source: `components/descriptions/index.tsx`
- Read on 2026-12-02
- Fingerprint `be100d239f48`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
