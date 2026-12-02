---
component: NG-ZORRO/ng-zorro-antd#components/table/src/cell/th-selection.component.ts:NzThSelection
name: NzThSelection
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 22.2.1
score: 60.33
dimensions:
  accessibility: null
  api-design: 0.7917
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.473
  resilience: 0.5
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 16
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - import-hygiene
  - input-documentation
  - pluralization
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/table/src/Th.tsx:Th
  - huntabyte/bits-ui#docs/src/lib/components/ui/table/table-head.svelte:TableHead
  - huntabyte/bits-ui#docs/src/lib/components/markdown/th.svelte:Th
  - NG-ZORRO/ng-zorro-antd#components/resizable/resize-handles.component.ts:NzResizeHandles
  - NG-ZORRO/ng-zorro-antd#components/tree/tree-indent.component.ts:NzTreeIndent
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: f9b5fe63666b
---

# NzThSelection

[← all components](../../README.md) · 60.3 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title NzThSelection
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzThSelection"]{1.000, 0.792, 0.000, 0.000, 0.473, 0.938, 1.000, 0.000, 0.500, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 79% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 47%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzSelections, nzChecked, nzDisabled, nzIndeterminate, nzLabel, nzShowCheckbox, nzShowRowSelection, onNzCheckedChange. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 147512 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Typed inputs | API Design | 38% | Every input declares its type. | Add types to every public input. Untyped: nzChecked, nzDisabled, nzIndeterminate, nzShowCheckbox, nzShowRowSelection. |
| Compressed bundle size | Performance | 44% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 21663 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
th
├─ nz-table-selection
└─ ng-content          slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-table-selection** — Rhodist could not tell what kind of element \<nz-table-selection> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzThSelection
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzThSelection: [0.93, 0.50] radius: 8, color: #1a7f37
    Th · naive-ui: [0.82, 0.86]
    TableHead +1 tied: [0.79, 0.23]
    NzResizeHandles: [0.76, 0.89]
    NzTreeIndent: [0.46, 0.90]
    Form.List: [0.39, 0.90]
    LoadingBarProvider: [0.36, 0.60]
    Rate: [0.13, 0.73]
    NotificationProvider: [0.08, 0.62]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.31 | 1 | [Th · naive-ui](../tusen-ai-naive-ui/naive-ui-th.md) |
| 0.31 | 2 | [TableHead](../huntabyte-bits-ui/docs-tablehead.md), [Th · docs](../huntabyte-bits-ui/docs-th.md) |
| 0.31 | 1 | [NzResizeHandles](ng-zorro-antd-nzresizehandles.md) |
| 0.32 | 1 | [NzTreeIndent](ng-zorro-antd-nztreeindent.md) |
| 0.32 | 1 | [Form.List](../ant-design-ant-design/antd-form-list.md) |
| 0.33 | 1 | [LoadingBarProvider](../tusen-ai-naive-ui/naive-ui-loadingbarprovider.md) |
| 0.33 | 1 | [Rate](../ant-design-ant-design/antd-rate.md) |
| 0.33 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.34 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.34 | 2 | [NzSliderMarks](ng-zorro-antd-nzslidermarks.md), [NzSliderStep](ng-zorro-antd-nzsliderstep.md) |
| 0.34 | 1 | [Form.ErrorList](../ant-design-ant-design/antd-form-errorlist.md) |
| 0.34 | 1 | [CollapseItemContent](../tusen-ai-naive-ui/naive-ui-collapseitemcontent.md) |
| 0.34 | 1 | [Time](../tusen-ai-naive-ui/naive-ui-time.md) |
| 0.34 | 1 | [NzTextareaCount](ng-zorro-antd-nztextareacount.md) |
| 0.34 | 1 | [NzTableSorters](ng-zorro-antd-nztablesorters.md) |
| 0.34 | 2 | [AccordionMultiTest](../sveltejs-kit/tests-accordionmultitest.md), [AccordionSingleTest](../sveltejs-kit/tests-accordionsingletest.md) |
| 0.34 | 1 | [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) |
| 0.34 | 1 | [NzFormItem](ng-zorro-antd-nzformitem.md) |
| 0.35 | 1 | [DropdownGroup](../tusen-ai-naive-ui/naive-ui-dropdowngroup.md) |
| 0.35 | 11 | [NzAvatarGroup](ng-zorro-antd-nzavatargroup.md), [NzBreadCrumbSeparator](ng-zorro-antd-nzbreadcrumbseparator.md), [NzCheckListButton](ng-zorro-antd-nzchecklistbutton.md), [NzContent](ng-zorro-antd-nzcontent.md), [NzFooter](ng-zorro-antd-nzfooter.md), [NzFormSplit](ng-zorro-antd-nzformsplit.md) and 5 more |
| 0.35 | 1 | [NzTableContent](ng-zorro-antd-nztablecontent.md) |
| 0.35 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.35 | 1 | [Table.Body](../leboncoin-spark-web/spark-ui-components-table-body.md) |
| 0.35 | 1 | [NScrollbar](../tusen-ai-naive-ui/naive-ui-nscrollbar.md) |
| 0.35 | 1 | [NzSubmenuInlineChild](ng-zorro-antd-nzsubmenuinlinechild.md) |
| 0.35 | 1 | [NzColorBlock](ng-zorro-antd-nzcolorblock.md) |
| 0.35 | 1 | [TooltipProvider](../huntabyte-bits-ui/bits-ui-tooltipprovider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 11. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/table/src/cell/th-selection.component.ts`
- Read on 2026-12-02
- Fingerprint `f9b5fe63666b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
