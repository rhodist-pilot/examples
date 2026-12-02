---
component: NG-ZORRO/ng-zorro-antd#components/list/list-item.component.ts:NzListItem
name: NzListItem
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@cipchk"
ownerSource: codeowners
version: 22.2.1
score: 67.16
dimensions:
  accessibility: null
  api-design: 0.95
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.3298
  resilience: 0.3
  security: 1
  testing: 0.44
  token-compliance: 1
  versioning: 1
findings: 17
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - import-hygiene
  - input-documentation
  - loading-state-handling
  - pluralization
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/space/space.component.ts:NzSpace
  - NG-ZORRO/ng-zorro-antd#components/list/list-item-meta.component.ts:NzListItemMeta
  - NG-ZORRO/ng-zorro-antd#components/list/list.component.ts:NzList
  - NG-ZORRO/ng-zorro-antd#components/timeline/timeline.component.ts:NzTimeline
  - NG-ZORRO/ng-zorro-antd#components/comment/comment.component.ts:NzComment
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 9305bbac2bcf
---

# NzListItem

[← all components](../../README.md) · 67.2 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@cipchk](https://github.com/cipchk) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzListItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzListItem"]{1.000, 0.950, 0.000, 0.440, 0.330, 0.938, 1.000, 0.000, 0.300, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 95% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 44%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 30%, below threshold |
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
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzActions, nzContent, nzExtra, nzNoFlex. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 145648 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 23619 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

8 elements, nested 2 deep: 0 interactive, 7 shown only under a condition, and 4 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-list-item
├─ ul                  when nzActions is true and nzActions has items
├─ ng-content          slot: nz-list-item-actions, [nz-list-item-actions]  ·  conditionally
├─ ng-content          slot: nz-list-item-meta, [nz-list-item-meta]  ·  conditionally
├─ ng-content          slot: default  ·  conditionally
├─ ng-content          slot: nz-list-item-extra, [nz-list-item-extra]  ·  conditionally
├─ div                 when isVerticalAndExtra is true
└─ nz-list-item-extra  when nzExtra is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-list-item** — Rhodist could not tell what kind of element \<nz-list-item> is.
- (~) **nz-list-item-extra** — Rhodist could not tell what kind of element \<nz-list-item-extra> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzListItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzListItem: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSpace: [0.82, 0.90]
    NzListItemMeta: [0.63, 0.57]
    NzList: [0.47, 0.40]
    NzTimeline: [0.40, 0.42]
    NzComment: [0.32, 0.32]
    NzResult: [0.16, 0.90]
    NzCard: [0.10, 0.63]
    NzSkeleton: [0.08, 0.84]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.28 | 1 | [NzListItemMeta](ng-zorro-antd-nzlistitemmeta.md) |
| 0.29 | 1 | [NzList](ng-zorro-antd-nzlist.md) |
| 0.30 | 1 | [NzTimeline](ng-zorro-antd-nztimeline.md) |
| 0.31 | 1 | [NzComment](ng-zorro-antd-nzcomment.md) |
| 0.32 | 1 | [NzResult](ng-zorro-antd-nzresult.md) |
| 0.33 | 1 | [NzCard](ng-zorro-antd-nzcard.md) |
| 0.33 | 1 | [NzSkeleton](ng-zorro-antd-nzskeleton.md) |
| 0.33 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.34 | 1 | [NzMenuGroup](ng-zorro-antd-nzmenugroup.md) |
| 0.34 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.35 | 1 | [NzOption](ng-zorro-antd-nzoption.md) |
| 0.35 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.36 | 1 | [NzFormControl](ng-zorro-antd-nzformcontrol.md) |
| 0.36 | 2 | [Combobox](../leboncoin-spark-web/spark-ui-components-combobox.md), [Dropdown](../leboncoin-spark-web/spark-ui-components-dropdown.md) |
| 0.36 | 1 | [NzLayout](ng-zorro-antd-nzlayout.md) |
| 0.36 | 1 | [NzTreeNode](ng-zorro-antd-nztreenode.md) |
| 0.37 | 1 | [NzSpaceCompact](ng-zorro-antd-nzspacecompact.md) |
| 0.37 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.37 | 1 | [NzEmpty](ng-zorro-antd-nzempty.md) |
| 0.37 | 1 | [NzCheckboxGroup](ng-zorro-antd-nzcheckboxgroup.md) |
| 0.37 | 1 | [Popover](../leboncoin-spark-web/spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.37 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.37 | 1 | [Menu](../leboncoin-spark-web/spark-ui-components-menu.md) |
| 0.37 | 1 | [TableRootWrapper](../leboncoin-spark-web/spark-ui-components-tablerootwrapper.md) |
| 0.37 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.37 | 1 | [PasswordToggleField](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefield.md) |
| 0.37 | 1 | [NzCollapse](ng-zorro-antd-nzcollapse.md) |
| 0.38 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.38 | 1 | [NzGraphEdge](ng-zorro-antd-nzgraphedge.md) |
| 0.38 | 1 | [NzListItemExtra](ng-zorro-antd-nzlistitemextra.md) |
| 0.38 | 1 | [Carousel](../leboncoin-spark-web/spark-ui-components-carousel.md) |
| 0.38 | 1 | [Pagination](../leboncoin-spark-web/spark-ui-components-pagination.md) |
| 0.38 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.38 | 1 | [NzAlertMarquee](ng-zorro-antd-nzalertmarquee.md) |
| 0.38 | 1 | [StatusProvider](../ant-design-ant-design/antd-statusprovider.md) |
| 0.38 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.39 | 1 | [Card](../leboncoin-spark-web/spark-ui-components-card.md) |
| 0.39 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/list/list-item.component.ts`
- Read on 2026-12-02
- Fingerprint `9305bbac2bcf`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
