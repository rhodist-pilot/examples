---
component: NG-ZORRO/ng-zorro-antd#components/table/src/cell/th-addon.component.ts:NzThAddOn
name: NzThAddOn
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 22.2.1
score: 57.65
dimensions:
  accessibility: null
  api-design: 0.8078
  code-quality: 0.8156
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.337
  resilience: 0.3428
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 18
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-inputs
  - import-hygiene
  - input-documentation
  - loading-state-handling
  - pluralization
  - simple-functions
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - test-existence
  - tree-shakability
  - usage-examples
  - usage-guidance
similar:
  - NG-ZORRO/ng-zorro-antd#components/table/src/cell/th-selection.component.ts:NzThSelection
  - NG-ZORRO/ng-zorro-antd#components/upload/upload.component.ts:NzUpload
  - NG-ZORRO/ng-zorro-antd#components/tree-view/option.ts:NzTreeNodeOption
  - NG-ZORRO/ng-zorro-antd#components/table/src/cell/td-addon.component.ts:NzTdAddOn
  - NG-ZORRO/ng-zorro-antd#components/menu/submenu-title.component.ts:NzSubMenuTitle
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: bd7f15c23968
---

# NzThAddOn

[← all components](../../README.md) · 57.6 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title NzThAddOn
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzThAddOn"]{1.000, 0.808, 0.000, 0.000, 0.337, 0.816, 1.000, 0.000, 0.343, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 81% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 34%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 7 | 82% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 34%, below threshold |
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
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzColumnKey, nzFilterMultiple, nzSortOrder, nzSortPriority, nzSortDirections, nzFilters, nzSortFn, nzFilterFn, nzShowSort, nzShowFilter, nzCustomFilter, onNzCheckedChange, onNzSortOrderChange, onNzFilterChange. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 270670 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 39688 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Complexity | Code Quality | 35% | No function in the component is too complex to follow. | The most complex function scores 23 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input count | API Design | 60% | The component takes few enough inputs to be understood at a glance. | The component takes 14 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 2 deep: 0 interactive, 6 shown only under a condition, and 3 places where it accepts other content. Read from the source code; the component was never run.

```text
th
├─ nz-table-filter   when nzShowFilter is true or nzCustomFilter is true
├─ ng-content        slot: nz-th-extra  ·  conditionally
├─ ng-content        slot: nz-filter-trigger  ·  conditionally
├─ nz-table-sorters  conditionally
├─ span              when ellipsisDir.nzEllipsis is true and fixedDir is true
└─ ng-content        slot: default  ·  conditionally
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-table-filter** — Rhodist could not tell what kind of element \<nz-table-filter> is.
- (~) **nz-table-sorters** — Rhodist could not tell what kind of element \<nz-table-sorters> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzThAddOn
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzThAddOn: [0.93, 0.50] radius: 8, color: #1a7f37
    NzThSelection: [0.82, 0.55]
    NzUpload: [0.21, 0.55]
    NzTreeNodeOption: [0.18, 0.90]
    NzTdAddOn: [0.16, 0.73]
    NzSubMenuTitle: [0.14, 0.82]
    NzSider: [0.10, 0.68]
    NzThead: [0.10, 0.74]
    NzFilterTrigger: [0.08, 0.62]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.38 | 1 | [NzThSelection](ng-zorro-antd-nzthselection.md) |
| 0.46 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.47 | 1 | [NzTreeNodeOption](ng-zorro-antd-nztreenodeoption.md) |
| 0.47 | 1 | [NzTdAddOn](ng-zorro-antd-nztdaddon.md) |
| 0.47 | 1 | [NzSubMenuTitle](ng-zorro-antd-nzsubmenutitle.md) |
| 0.48 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.48 | 1 | [NzThead](ng-zorro-antd-nzthead.md) |
| 0.48 | 1 | [NzFilterTrigger](ng-zorro-antd-nzfiltertrigger.md) |
| 0.48 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.48 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.48 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.48 | 1 | [NzCheckboxGroup](ng-zorro-antd-nzcheckboxgroup.md) |
| 0.49 | 1 | [NzSelectTopControl](ng-zorro-antd-nzselecttopcontrol.md) |
| 0.49 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.49 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.49 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.49 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.49 | 1 | [NzListItem](ng-zorro-antd-nzlistitem.md) |
| 0.50 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.50 | 1 | [NzSelectArrow](ng-zorro-antd-nzselectarrow.md) |
| 0.50 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.50 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.50 | 1 | [CdkTable](../angular-components/angular-cdk-cdktable.md) |
| 0.50 | 1 | [NzList](ng-zorro-antd-nzlist.md) |
| 0.51 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.51 | 1 | [NzPagination](ng-zorro-antd-nzpagination.md) |
| 0.51 | 1 | [NzCalendarHeader](ng-zorro-antd-nzcalendarheader.md) |
| 0.51 | 1 | [NzGraph](ng-zorro-antd-nzgraph.md) |
| 0.51 | 1 | [NzBadgeSup](ng-zorro-antd-nzbadgesup.md) |
| 0.51 | 1 | [NzOptionContainer](ng-zorro-antd-nzoptioncontainer.md) |
| 0.51 | 1 | [NzTableContent](ng-zorro-antd-nztablecontent.md) |
| 0.51 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.51 | 1 | [NzCheckbox](ng-zorro-antd-nzcheckbox.md) |
| 0.51 | 1 | [NzBadge](ng-zorro-antd-nzbadge.md) |
| 0.51 | 1 | [NzPaginationDefault](ng-zorro-antd-nzpaginationdefault.md) |
| 0.51 | 1 | [NzTreeNodeCheckbox](ng-zorro-antd-nztreenodecheckbox.md) |
| 0.52 | 1 | [NzTable](ng-zorro-antd-nztable.md) |
| 0.52 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.52 | 1 | [Form.List](../ant-design-ant-design/antd-form-list.md) |
| 0.52 | 1 | [NzAutocomplete](ng-zorro-antd-nzautocomplete.md) |

## Where these numbers came from

- Source: `components/table/src/cell/th-addon.component.ts`
- Read on 2026-12-02
- Fingerprint `bd7f15c23968`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
