---
component: ant-design/ant-design#components/tree/Tree.tsx:Tree
name: Tree
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 74.56
dimensions:
  accessibility: null
  api-design: 0.8061
  code-quality: 0.9297
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 1
  performance: 0.5
  resilience: 0.2
  security: 1
  testing: 0.62
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - accessibility-tests
  - changelog
  - component-description
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - usage-examples
  - usage-guidance
similar:
  - NG-ZORRO/ng-zorro-antd#components/statistic/statistic.component.ts:NzStatistic
  - ant-design/ant-design#components/collapse/CollapsePanel.tsx:CollapsePanel
  - ant-design/ant-design#components/carousel/index.tsx:Carousel
  - ant-design/ant-design#components/collapse/Collapse.tsx:Collapse
  - ant-design/ant-design#components/skeleton/Skeleton.tsx:Skeleton
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: a91613737d21
---

# Tree

[← all components](../../README.md) · 74.6 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Tree
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Tree"]{1.000, 0.806, 0.143, 0.620, 0.500, 0.930, 1.000, 1.000, 0.200, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 81% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 62% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 93% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 20%, below threshold |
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
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, checkable, disabled, disableCheckbox, title, key, eventKey, isLeaf, checked, expanded, loading, selected, selectable, icon, children. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input defaults | API Design | 14% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 20% | Every optional input can be left out without breaking the component. | Add defensive access for the 12 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
RcTree       text from prop
└─ children  text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| RcTree | `@rc-component/tree` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Tree.DirectoryTree](antd-tree-directorytree.md) | 71.2 |

## How it compares

```mermaid
quadrantChart
    title Tree
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Tree: [0.93, 0.50] radius: 8, color: #1a7f37
    NzStatistic: [0.82, 0.32]
    CollapsePanel: [0.68, 0.55]
    Carousel · antd: [0.31, 0.57]
    Collapse: [0.24, 0.58]
    Skeleton: [0.24, 0.69]
    ScrollingList: [0.14, 0.90]
    DefaultLoadingIcon: [0.12, 0.38]
    NzSliderHandle: [0.08, 0.25]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.31 | 1 | [NzStatistic](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzstatistic.md) |
| 0.31 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.33 | 1 | [Carousel · antd](antd-carousel.md) |
| 0.33 | 1 | [Collapse](antd-collapse.md) |
| 0.33 | 1 | [Skeleton](antd-skeleton.md) |
| 0.33 | 1 | [ScrollingList](../leboncoin-spark-web/spark-ui-components-scrollinglist.md) |
| 0.33 | 1 | [DefaultLoadingIcon](antd-defaultloadingicon.md) |
| 0.33 | 1 | [NzSliderHandle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsliderhandle.md) |
| 0.33 | 1 | [Drawer](antd-drawer.md) |
| 0.33 | 1 | [List](antd-list.md) |
| 0.33 | 1 | [StatusProvider](antd-statusprovider.md) |
| 0.34 | 1 | [NoCompactStyle](antd-nocompactstyle.md) |
| 0.34 | 1 | [NzCollapse](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcollapse.md) |
| 0.34 | 2 | [OpenClosedProvider](../tailwindlabs-headlessui/headlessui-react-openclosedprovider.md), [ResetOpenClosedProvider](../tailwindlabs-headlessui/headlessui-react-resetopenclosedprovider.md) |
| 0.34 | 1 | [Row](antd-components-grid-row-row.md) |
| 0.34 | 1 | [SwitcherIconCom](antd-switchericoncom.md) |
| 0.34 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.34 | 1 | [FormItemLabel](antd-formitemlabel.md) |
| 0.34 | 1 | [NzGraphEdge](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzgraphedge.md) |
| 0.34 | 1 | [TableRootWrapper](../leboncoin-spark-web/spark-ui-components-tablerootwrapper.md) |
| 0.34 | 1 | [Form.Item](antd-form-item.md) |
| 0.34 | 1 | [EllipsisTooltip](antd-ellipsistooltip.md) |
| 0.35 | 1 | [Rect](../tusen-ai-naive-ui/naive-ui-rect.md) |
| 0.35 | 1 | [Tabs](antd-tabs.md) |
| 0.35 | 1 | [Table.BulkBar](../leboncoin-spark-web/spark-ui-components-table-bulkbar.md) |
| 0.35 | 1 | [LocaleProvider](antd-localeprovider.md) |
| 0.35 | 1 | [Button.Group](antd-button-group.md) |
| 0.35 | 1 | [ToastBar](../timolins-react-hot-toast/react-hot-toast-toastbar.md) |
| 0.35 | 1 | [Space](antd-space.md) |
| 0.35 | 1 | [Announce](../radix-ui-primitives/radix-ui-react-announce-announce.md) |
| 0.35 | 1 | [Badge](antd-badge.md) |
| 0.35 | 1 | [NzSubmenuInlineChild](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsubmenuinlinechild.md) |
| 0.35 | 1 | [NzSpaceCompact](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzspacecompact.md) |
| 0.36 | 1 | [DisabledContextProvider](antd-disabledcontextprovider.md) |
| 0.36 | 2 | [ComboboxItemProvider](../leboncoin-spark-web/spark-ui-components-comboboxitemprovider.md), [DropdownItemProvider](../leboncoin-spark-web/spark-ui-components-dropdownitemprovider.md) |
| 0.36 | 1 | [Carousel · @spark-ui/components](../leboncoin-spark-web/spark-ui-components-carousel.md) |
| 0.36 | 1 | [TooltipBox](../leboncoin-spark-android/spark-tooltipbox.md) |
| 0.36 | 1 | [SizeContextProvider](antd-sizecontextprovider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/tree/Tree.tsx`
- Read on 2026-12-02
- Fingerprint `a91613737d21`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
