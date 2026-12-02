---
component: ant-design/ant-design#components/list/index.tsx:List
name: List
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 70.41
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 0.6404
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 0.8
  performance: 0.5
  resilience: 0.4762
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
  - few-inputs
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - input-naming
  - lint-compliance
  - null-tolerance
  - simple-functions
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/input-number/index.tsx:InputNumber
  - ant-design/ant-design#components/badge/Badge.tsx:Badge
  - ant-design/ant-design#components/tree/Tree.tsx:Tree
  - ant-design/ant-design#components/spin/index.tsx:Spin
  - ant-design/ant-design#components/space/index.tsx:Space
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: ebc2a4bc44a6
---

# List

[← all components](../../README.md) · 70.4 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title List
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["List"]{1.000, 0.667, 0.143, 0.580, 0.500, 0.640, 1.000, 0.800, 0.476, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 6 | 67%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 58%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 64%, below threshold |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 48%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 21 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: bordered, className, rootClassName, style, children, dataSource, extra, grid, id, itemLayout, loading, loadMore, pagination, prefixCls, rowKey, renderItem, size, split, header, footer, locale. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 41 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Lint violations | Code Quality | 10% | The component's code meets the organization's lint rules. | Fix the 6 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Input defaults | API Design | 33% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input naming | API Design | 33% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: extra (slot), loadMore (slot), header (slot), footer (slot). |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. |
| Missing optional inputs | Resilience & Error Handling | 48% | Every optional input can be left out without breaking the component. | Add defensive access for the 11 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |

## What the linter found

6 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/list/index.tsx:272` | `react/exhaustive-deps` | error | React Hook useMemo has missing dependencies: 'grid.column', and 'grid' |
| `components/list/index.tsx:279` | `react/exhaustive-deps` | error | React Hook useMemo has a complex expression in the dependency array. |
| `components/list/index.tsx:279` | `react/use-memo` | error | Expected the dependency list to be an array of simple expressions (e.g. `x`, `x.y.z`, `x?.y?.z`) |
| `components/list/index.tsx:305` | `react/exhaustive-deps` | error | React Hook useMemo has a missing dependency: 'grid' |
| `components/list/index.tsx:306` | `react/exhaustive-deps` | error | React Hook useMemo has a complex expression in the dependency array. |
| `components/list/index.tsx:306` | `react/use-memo` | error | Expected the dependency list to be an array of simple expressions (e.g. `x`, `x.y.z`, `x?.y?.z`) |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 4 deep: 0 interactive, 2 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
ListContext.Provider
└─ div                text from computed
   ├─ div             text from prop  ·  when isReactRenderable(…) is true
   ├─ Spin            text from prop
   │  └─ children     text from prop  ·  slot: default
   └─ div             text from prop  ·  when isReactRenderable(…) is true
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| ListContext.Provider | `./context` | _not audited_ |
| [Spin](antd-spin.md) | `../spin` | 79.3 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title List
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    List: [0.93, 0.50] radius: 8, color: #1a7f37
    InputNumber: [0.82, 0.70]
    Badge: [0.70, 0.59]
    Tree: [0.56, 0.69]
    Spin: [0.25, 0.90]
    Space: [0.20, 0.58]
    Timeline: [0.18, 0.12]
    Collapse: [0.08, 0.77]
    Result: [0.08, 0.64]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.33 | 1 | [Badge](antd-badge.md) |
| 0.33 | 1 | [Tree](antd-tree.md) |
| 0.35 | 1 | [Spin](antd-spin.md) |
| 0.35 | 1 | [Space](antd-space.md) |
| 0.36 | 1 | [Timeline](antd-timeline.md) |
| 0.36 | 1 | [Collapse](antd-collapse.md) |
| 0.36 | 1 | [Result](antd-result.md) |
| 0.37 | 1 | [DrawerPanel](antd-drawerpanel.md) |
| 0.37 | 1 | [Form](antd-form.md) |
| 0.37 | 1 | [App](antd-app.md) |
| 0.38 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.38 | 1 | [FloatButton](antd-floatbutton.md) |
| 0.38 | 1 | [Empty](antd-components-empty-index-empty.md) |
| 0.39 | 1 | [Breadcrumb](antd-breadcrumb.md) |
| 0.39 | 1 | [Card](antd-card.md) |
| 0.39 | 1 | [Descriptions](antd-descriptions.md) |
| 0.40 | 1 | [Dropdown.Button](antd-dropdown-button.md) |
| 0.40 | 1 | [Carousel](antd-carousel.md) |
| 0.40 | 1 | [Announce](../radix-ui-primitives/radix-ui-react-announce-announce.md) |
| 0.40 | 1 | [Tag](antd-tag.md) |
| 0.40 | 1 | [Layout.Sider](antd-layout-sider.md) |
| 0.40 | 1 | [Form.Item](antd-form-item.md) |
| 0.40 | 1 | [ScrollingList](../leboncoin-spark-web/spark-ui-components-scrollinglist.md) |
| 0.40 | 1 | [InfiniteScroll](../ankeetmaini-react-infinite-scroll-component/react-infinite-scroll-component-infinitescroll.md) |
| 0.40 | 1 | [Badge.Ribbon](antd-badge-ribbon.md) |
| 0.41 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.41 | 1 | [TreeSelect](antd-treeselect.md) |
| 0.41 | 1 | [Cell](antd-cell.md) |
| 0.41 | 1 | [Divider](antd-divider.md) |
| 0.41 | 1 | [NzBadge](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbadge.md) |
| 0.42 | 1 | [List.Item](antd-list-item.md) |
| 0.42 | 1 | [Button.Group](antd-button-group.md) |
| 0.42 | 1 | [Skeleton](antd-skeleton.md) |
| 0.42 | 1 | [Card.Meta](antd-card-meta.md) |
| 0.42 | 1 | [Table.BulkBar](../leboncoin-spark-web/spark-ui-components-table-bulkbar.md) |
| 0.42 | 1 | [NoFormStyle](antd-noformstyle.md) |
| 0.42 | 1 | [Breadcrumb.Item](antd-breadcrumb-item.md) |
| 0.42 | 1 | [Tabs](antd-tabs.md) |
| 0.43 | 1 | [Masonry](antd-masonry.md) |

## Where these numbers came from

- Source: `components/list/index.tsx`
- Read on 2026-12-02
- Fingerprint `ebc2a4bc44a6`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
