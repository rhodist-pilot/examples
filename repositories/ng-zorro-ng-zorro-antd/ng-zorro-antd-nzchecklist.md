---
component: NG-ZORRO/ng-zorro-antd#components/check-list/check-list.component.ts:NzCheckList
name: NzCheckList
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@OriginRing"
ownerSource: codeowners
version: 22.2.1
score: 68.89
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0.8571
  performance: 0.337
  resilience: 0.5
  security: 1
  testing: 0.3077
  token-compliance: 1
  versioning: 1
findings: 18
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - import-hygiene
  - input-documentation
  - interaction-tests
  - pluralization
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/graph/graph-edge.component.ts:NzGraphEdge
  - NG-ZORRO/ng-zorro-antd#components/card/card-meta.component.ts:NzCardMeta
  - ant-design/ant-design#components/grid/row.tsx:Row
  - NG-ZORRO/ng-zorro-antd#components/slider/marks.component.ts:NzSliderMarks
  - NG-ZORRO/ng-zorro-antd#components/slider/step.component.ts:NzSliderStep
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e25f20d46c8a
---

# NzCheckList

[← all components](../../README.md) · 68.9 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@OriginRing](https://github.com/OriginRing) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzCheckList
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzCheckList"]{1.000, 1.000, 0.000, 0.308, 0.337, 0.938, 1.000, 0.857, 0.500, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 6 of 6 | 100% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 31%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 34%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 2 of 3 | 86% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzItems, nzVisible, nzIndex, nzProgress, nzTriggerRender, nzTitle, nzFooter, onNzHide. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 217421 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 33494 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 6 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 4 deep: 0 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-check-list
├─ nz-check-list-button
│  ├─ nz-icon             when nzTriggerRender is false
│  ├─ div                 text from prop  ·  when nzTriggerRender is false
│  └─ div                 when visible is false and unfinished is true
│     └─ div              text from i18n
└─ nz-check-list-content  conditionally
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-check-list** — Rhodist could not tell what kind of element \<nz-check-list> is.
- (~) **nz-check-list-button** — Rhodist could not tell what kind of element \<nz-check-list-button> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-check-list-content** — Rhodist could not tell what kind of element \<nz-check-list-content> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzCheckList
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzCheckList: [0.93, 0.50] radius: 8, color: #1a7f37
    NzGraphEdge: [0.82, 0.54]
    NzCardMeta: [0.56, 0.84]
    Row: [0.55, 0.90]
    NzSliderMarks +1 tied: [0.45, 0.58]
    NzSelectArrow: [0.43, 0.44]
    NgAntdColorPreset: [0.13, 0.51]
    NzSpace: [0.10, 0.52]
    NzFloatButtonContent: [0.08, 0.74]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 1 | [NzGraphEdge](ng-zorro-antd-nzgraphedge.md) |
| 0.33 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.33 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.33 | 2 | [NzSliderMarks](ng-zorro-antd-nzslidermarks.md), [NzSliderStep](ng-zorro-antd-nzsliderstep.md) |
| 0.34 | 1 | [NzSelectArrow](ng-zorro-antd-nzselectarrow.md) |
| 0.35 | 1 | [NgAntdColorPreset](ng-zorro-antd-ngantdcolorpreset.md) |
| 0.35 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.35 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.35 | 1 | [Popover](../leboncoin-spark-web/spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.35 | 1 | [Card](../leboncoin-spark-web/spark-ui-components-card.md) |
| 0.35 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.35 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.35 | 1 | [NzTableInnerDefault](ng-zorro-antd-nztableinnerdefault.md) |
| 0.35 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.35 | 1 | [Form.List](../ant-design-ant-design/antd-form-list.md) |
| 0.35 | 1 | [NzResizeHandles](ng-zorro-antd-nzresizehandles.md) |
| 0.35 | 1 | [Typography.Text](../ant-design-ant-design/antd-typography-text.md) |
| 0.35 | 1 | [NzTableSorters](ng-zorro-antd-nztablesorters.md) |
| 0.36 | 1 | [Pagination](../leboncoin-spark-web/spark-ui-components-pagination.md) |
| 0.36 | 1 | [NzStatistic](ng-zorro-antd-nzstatistic.md) |
| 0.36 | 1 | [Toast](../leboncoin-spark-web/spark-ui-components-toast.md) |
| 0.36 | 1 | [NzTreeIndent](ng-zorro-antd-nztreeindent.md) |
| 0.36 | 1 | [Tooltip](../tailwindlabs-headlessui/headlessui-react-tooltip.md) |
| 0.36 | 1 | [ProgressTracker](../leboncoin-spark-web/spark-ui-components-progresstracker.md) |
| 0.36 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.36 | 1 | [NzCollapse](ng-zorro-antd-nzcollapse.md) |
| 0.36 | 1 | [DropdownMenu](../tusen-ai-naive-ui/naive-ui-dropdownmenu.md) |
| 0.36 | 1 | [Menu · antd](../ant-design-ant-design/antd-menu.md) |
| 0.36 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.36 | 1 | [Menu · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-menu.md) |
| 0.36 | 1 | [Collapsible](../radix-ui-primitives/radix-ui-react-collapsible-collapsible.md) |
| 0.36 | 1 | [NzList](ng-zorro-antd-nzlist.md) |
| 0.36 | 1 | [NzListItemMeta](ng-zorro-antd-nzlistitemmeta.md) |
| 0.37 | 2 | [NzTabAddButton](ng-zorro-antd-nztabaddbutton.md), [NzTabCloseButton](ng-zorro-antd-nztabclosebutton.md) |
| 0.37 | 1 | [NzTreeView](ng-zorro-antd-components-tree-view-tree-view-nztreeview.md) |
| 0.37 | 1 | [NzTableTitleFooter](ng-zorro-antd-nztabletitlefooter.md) |
| 0.37 | 1 | [NzTextareaCount](ng-zorro-antd-nztextareacount.md) |
| 0.37 | 1 | [Typography.Link](../ant-design-ant-design/antd-typography-link.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/check-list/check-list.component.ts`
- Read on 2026-12-02
- Fingerprint `e25f20d46c8a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
