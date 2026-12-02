---
component: NG-ZORRO/ng-zorro-antd#components/comment/comment.component.ts:NzComment
name: NzComment
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@hsuanxyz"
ownerSource: codeowners
version: 22.2.1
score: 66.14
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.8482
  resilience: 0
  security: 1
  testing: 0.4
  token-compliance: 1
  versioning: 1
findings: 16
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - pluralization
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/skeleton/skeleton.component.ts:NzSkeleton
  - NG-ZORRO/ng-zorro-antd#components/list/list-item-meta.component.ts:NzListItemMeta
  - NG-ZORRO/ng-zorro-antd#components/card/card.component.ts:NzCard
  - NG-ZORRO/ng-zorro-antd#components/list/list-item.component.ts:NzListItem
  - NG-ZORRO/ng-zorro-antd#components/space/space.component.ts:NzSpace
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 5e87614e8337
---

# NzComment

[← all components](../../README.md) · 66.1 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@hsuanxyz](https://github.com/hsuanxyz) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzComment
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzComment"]{1.000, 0.800, 0.000, 0.400, 0.848, 0.938, 1.000, 0.000, 0.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 85% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 0%, below threshold |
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
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzAuthor, nzDatetime. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

14 elements, nested 6 deep: 0 interactive, 3 shown only under a condition, and 3 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-comment
├─ div
│  ├─ div
│  │  └─ ng-content  slot: nz-avatar[nz-comment-avatar]
│  └─ div
│     ├─ div
│     │  ├─ span     when nzAuthor is true
│     │  └─ span     when nzDatetime is true
│     ├─ ng-content  slot: nz-comment-content
│     └─ ul          when actions.length is true
│        └─ li
│           └─ span
└─ div
   └─ ng-content     slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-comment** — Rhodist could not tell what kind of element \<nz-comment> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzComment
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzComment: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSkeleton: [0.82, 0.59]
    NzListItemMeta: [0.69, 0.55]
    NzCard: [0.47, 0.56]
    NzListItem: [0.46, 0.53]
    NzSpace: [0.29, 0.60]
    NzTreeNode: [0.16, 0.47]
    NzResult: [0.11, 0.60]
    NavigationMenuSubmenuViewportDemo: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 1 | [NzSkeleton](ng-zorro-antd-nzskeleton.md) |
| 0.29 | 1 | [NzListItemMeta](ng-zorro-antd-nzlistitemmeta.md) |
| 0.31 | 1 | [NzCard](ng-zorro-antd-nzcard.md) |
| 0.31 | 1 | [NzListItem](ng-zorro-antd-nzlistitem.md) |
| 0.32 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.33 | 1 | [NzTreeNode](ng-zorro-antd-nztreenode.md) |
| 0.33 | 1 | [NzResult](ng-zorro-antd-nzresult.md) |
| 0.33 | 1 | [NavigationMenuSubmenuViewportDemo](../huntabyte-bits-ui/docs-navigationmenusubmenuviewportdemo.md) |
| 0.33 | 1 | [NavigationMenuSubmenuDemo](../huntabyte-bits-ui/docs-navigationmenusubmenudemo.md) |
| 0.34 | 1 | [NavigationMenuNoViewportDemo](../huntabyte-bits-ui/docs-navigationmenunoviewportdemo.md) |
| 0.34 | 3 | [NavigationMenuDemo](../huntabyte-bits-ui/docs-navigationmenudemo.md), [NavigationMenuDemoForceMount](../huntabyte-bits-ui/docs-navigationmenudemoforcemount.md), [NavigationMenuNoHoverDemo](../huntabyte-bits-ui/docs-navigationmenunohoverdemo.md) |
| 0.34 | 1 | [NzMenuGroup](ng-zorro-antd-nzmenugroup.md) |
| 0.34 | 1 | [NzTimeline](ng-zorro-antd-nztimeline.md) |
| 0.35 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.35 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.37 | 1 | [TableRootWrapper](../leboncoin-spark-web/spark-ui-components-tablerootwrapper.md) |
| 0.38 | 1 | [NzList](ng-zorro-antd-nzlist.md) |
| 0.38 | 1 | [NzAnchorLink](ng-zorro-antd-nzanchorlink.md) |
| 0.38 | 1 | [NzStatistic](ng-zorro-antd-nzstatistic.md) |
| 0.38 | 1 | [NzPageHeader](ng-zorro-antd-nzpageheader.md) |
| 0.38 | 2 | [Combobox](../leboncoin-spark-web/spark-ui-components-combobox.md), [Dropdown](../leboncoin-spark-web/spark-ui-components-dropdown.md) |
| 0.38 | 1 | [Popover](../leboncoin-spark-web/spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.38 | 1 | [NzEmpty](ng-zorro-antd-nzempty.md) |
| 0.38 | 1 | [NzLayout](ng-zorro-antd-nzlayout.md) |
| 0.38 | 1 | [DialogDemoCustom](../huntabyte-bits-ui/docs-dialogdemocustom.md) |
| 0.39 | 1 | [Pagination](../leboncoin-spark-web/spark-ui-components-pagination.md) |
| 0.39 | 1 | [NzTimelineItem](ng-zorro-antd-nztimelineitem.md) |
| 0.39 | 1 | [VirtualExample](../tailwindlabs-headlessui/playground-vue-virtualexample.md) |
| 0.39 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.39 | 1 | [Carousel](../leboncoin-spark-web/spark-ui-components-carousel.md) |
| 0.39 | 1 | [SimpleTabs](../tailwindlabs-headlessui/playground-vue-simpletabs.md) |
| 0.39 | 1 | [Side](ng-zorro-antd-side.md) |
| 0.39 | 1 | [Menu](../leboncoin-spark-web/spark-ui-components-menu.md) |
| 0.39 | 1 | [NzCheckboxGroup](ng-zorro-antd-nzcheckboxgroup.md) |
| 0.39 | 1 | [TooltipDemoSkipDelay](../huntabyte-bits-ui/docs-tooltipdemoskipdelay.md) |
| 0.39 | 1 | [Home](../tailwindlabs-headlessui/playground-vue-home.md) |
| 0.39 | 1 | [NzGraphEdge](ng-zorro-antd-nzgraphedge.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/comment/comment.component.ts`
- Read on 2026-12-02
- Fingerprint `5e87614e8337`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
