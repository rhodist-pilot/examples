---
component: NG-ZORRO/ng-zorro-antd#components/list/list.component.ts:NzList
name: NzList
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@cipchk"
ownerSource: codeowners
version: 22.2.1
score: 66.58
dimensions:
  accessibility: null
  api-design: 0.7708
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.3298
  resilience: 0.5577
  security: 1
  testing: 0.44
  token-compliance: 1
  versioning: 1
findings: 16
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - input-defaults
  - input-documentation
  - pluralization
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/list/list-item.component.ts:NzListItem
  - NG-ZORRO/ng-zorro-antd#components/list/list-item-meta.component.ts:NzListItemMeta
  - NG-ZORRO/ng-zorro-antd#components/result/result.component.ts:NzResult
  - NG-ZORRO/ng-zorro-antd#components/card/card.component.ts:NzCard
  - NG-ZORRO/ng-zorro-antd#components/space/space.component.ts:NzSpace
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 64214571c9b1
---

# NzList

[← all components](../../README.md) · 66.6 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@cipchk](https://github.com/cipchk) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzList
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzList"]{1.000, 0.771, 0.000, 0.440, 0.330, 0.938, 1.000, 0.000, 0.558, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 77% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 44%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 2 of 3 | 56% |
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
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzDataSource, nzBordered, nzGrid, nzHeader, nzFooter, nzItemLayout, nzRenderItem, nzLoading, nzLoadMore, nzPagination, nzSize, nzSplit, nzNoResult. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 136990 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 22435 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input defaults | API Design | 62% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

15 elements, nested 4 deep: 0 interactive, 7 shown only under a condition, and 5 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-list
├─ nz-list-header      when nzHeader is true
├─ ng-content          slot: nz-list-header
├─ nz-spin
│  ├─ div              when nzLoading is true and nzDataSource is true and nzDataSource is empty
│  ├─ div              when nzGrid is true and nzDataSource is true
│  │  └─ div
│  ├─ div              when nzGrid is false or nzDataSource is false
│  │  └─ ng-content    slot: default
│  └─ nz-list-empty    when nzLoading is false and nzDataSource is true and nzDataSource is empty
├─ nz-list-footer      when nzFooter is true
├─ ng-content          slot: nz-list-footer, [nz-list-footer]
├─ ng-content          slot: nz-list-load-more, [nz-list-load-more]
├─ nz-list-pagination  when nzPagination is true
└─ ng-content          slot: nz-list-pagination, [nz-list-pagination]
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-list** — Rhodist could not tell what kind of element \<nz-list> is.
- (~) **nz-list-header** — Rhodist could not tell what kind of element \<nz-list-header> is.
- (~) **nz-spin** — Rhodist could not tell what kind of element \<nz-spin> is.
- (~) **nz-list-empty** — Rhodist could not tell what kind of element \<nz-list-empty> is.
- (~) **nz-list-footer** — Rhodist could not tell what kind of element \<nz-list-footer> is.
- (~) **nz-list-pagination** — Rhodist could not tell what kind of element \<nz-list-pagination> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzList
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzList: [0.93, 0.50] radius: 8, color: #1a7f37
    NzListItem: [0.82, 0.53]
    NzListItemMeta: [0.58, 0.56]
    NzResult: [0.57, 0.66]
    NzCard: [0.48, 0.58]
    NzSpace: [0.34, 0.67]
    NzSpin: [0.13, 0.90]
    NzCheckList: [0.11, 0.64]
    NzBadge: [0.08, 0.78]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 1 | [NzListItem](ng-zorro-antd-nzlistitem.md) |
| 0.32 | 1 | [NzListItemMeta](ng-zorro-antd-nzlistitemmeta.md) |
| 0.32 | 1 | [NzResult](ng-zorro-antd-nzresult.md) |
| 0.33 | 1 | [NzCard](ng-zorro-antd-nzcard.md) |
| 0.34 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.36 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.36 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.37 | 1 | [NzBadge](ng-zorro-antd-nzbadge.md) |
| 0.37 | 1 | [NzSkeleton](ng-zorro-antd-nzskeleton.md) |
| 0.38 | 1 | [NzComment](ng-zorro-antd-nzcomment.md) |
| 0.38 | 1 | [NzMenuGroup](ng-zorro-antd-nzmenugroup.md) |
| 0.38 | 1 | [StatusProvider](../ant-design-ant-design/antd-statusprovider.md) |
| 0.38 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.38 | 1 | [NzStatistic](ng-zorro-antd-nzstatistic.md) |
| 0.39 | 1 | [NzGraphEdge](ng-zorro-antd-nzgraphedge.md) |
| 0.39 | 1 | [NzSpaceCompact](ng-zorro-antd-nzspacecompact.md) |
| 0.39 | 1 | [NzCollapse](ng-zorro-antd-nzcollapse.md) |
| 0.39 | 1 | [NzTableInnerDefault](ng-zorro-antd-nztableinnerdefault.md) |
| 0.39 | 1 | [NzOption](ng-zorro-antd-nzoption.md) |
| 0.39 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.39 | 1 | [NzTableContent](ng-zorro-antd-nztablecontent.md) |
| 0.39 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.40 | 1 | [Popover](../leboncoin-spark-web/spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.40 | 1 | [NzSelectArrow](ng-zorro-antd-nzselectarrow.md) |
| 0.40 | 1 | [NzFormControl](ng-zorro-antd-nzformcontrol.md) |
| 0.40 | 1 | [ScrollingList](../leboncoin-spark-web/spark-ui-components-scrollinglist.md) |
| 0.40 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.40 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.40 | 1 | [NzAutocomplete](ng-zorro-antd-nzautocomplete.md) |
| 0.40 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.40 | 1 | [NzCronExpression](ng-zorro-antd-nzcronexpression.md) |
| 0.40 | 1 | [NzTreeNode](ng-zorro-antd-nztreenode.md) |
| 0.41 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.41 | 2 | [Combobox](../leboncoin-spark-web/spark-ui-components-combobox.md), [Dropdown](../leboncoin-spark-web/spark-ui-components-dropdown.md) |
| 0.41 | 1 | [Avatar](../leboncoin-spark-web/spark-ui-components-avatar.md) |
| 0.41 | 1 | [NzEmpty](ng-zorro-antd-nzempty.md) |
| 0.41 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.41 | 1 | [Tree](../ant-design-ant-design/antd-tree.md) |
| 0.41 | 1 | [NzTableSorters](ng-zorro-antd-nztablesorters.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/list/list.component.ts`
- Read on 2026-12-02
- Fingerprint `64214571c9b1`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
