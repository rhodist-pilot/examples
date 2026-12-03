---
component: NG-ZORRO/ng-zorro-antd#components/descriptions/descriptions.component.ts:NzDescriptions
name: NzDescriptions
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@simplejason"
ownerSource: codeowners
version: 22.2.1
score: 67.63
dimensions:
  accessibility: null
  api-design: 0.9762
  code-quality: 0.9167
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.5952
  resilience: 0.3428
  security: 1
  testing: 0.4
  token-compliance: 1
  versioning: 1
findings: 16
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
  - loading-state-handling
  - pluralization
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/space/space.component.ts:NzSpace
  - NG-ZORRO/ng-zorro-antd#components/empty/empty.component.ts:NzEmpty
  - NG-ZORRO/ng-zorro-antd#components/spin/spin.component.ts:NzSpin
  - NG-ZORRO/ng-zorro-antd#components/statistic/statistic.component.ts:NzStatistic
  - NG-ZORRO/ng-zorro-antd#components/steps/step.component.ts:NzStep
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 58212c6805f5
---

# NzDescriptions

[← all components](../../README.md) · 67.6 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@simplejason](https://github.com/simplejason) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzDescriptions
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzDescriptions"]{1.000, 0.976, 0.000, 0.400, 0.595, 0.917, 1.000, 0.000, 0.343, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 98% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 4 of 4 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 34%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzBordered, nzLayout, nzColumn, nzSize, nzTitle, nzExtra, nzColon. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 7 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 49419 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

26 elements, nested 8 deep: 0 interactive, 11 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-descriptions
├─ div                     when nzTitle is true or nzExtra is true
│  ├─ div                  when nzTitle is true
│  └─ div                  when nzExtra is true
└─ div
   └─ table
      └─ tbody
         ├─ tr             when nzLayout is 'horizontal'
         │  ├─ td          when nzBordered is false
         │  │  └─ div
         │  │     ├─ span
         │  │     └─ span
         │  ├─ td          when nzBordered is true
         │  └─ td          when nzBordered is true
         ├─ tr             when nzBordered is false
         │  └─ td
         │     └─ div
         │        └─ span
         ├─ tr             when nzBordered is false
         │  └─ td
         │     └─ div
         │        └─ span
         ├─ tr             when nzBordered is true
         │  └─ td
         └─ tr             when nzBordered is true
            └─ td
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-descriptions** — Rhodist could not tell what kind of element \<nz-descriptions> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzDescriptions
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzDescriptions: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSpace: [0.82, 0.53]
    NzEmpty: [0.59, 0.75]
    NzSpin: [0.56, 0.76]
    NzStatistic: [0.48, 0.59]
    NzStep: [0.42, 0.10]
    NzCard: [0.22, 0.51]
    NzCronExpression: [0.16, 0.54]
    NzFormLabel: [0.08, 0.38]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.34 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.36 | 1 | [NzEmpty](ng-zorro-antd-nzempty.md) |
| 0.36 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.37 | 1 | [NzStatistic](ng-zorro-antd-nzstatistic.md) |
| 0.38 | 1 | [NzStep](ng-zorro-antd-nzstep.md) |
| 0.40 | 1 | [NzCard](ng-zorro-antd-nzcard.md) |
| 0.40 | 1 | [NzCronExpression](ng-zorro-antd-nzcronexpression.md) |
| 0.41 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.41 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.41 | 1 | [NzProgress](ng-zorro-antd-nzprogress.md) |
| 0.42 | 1 | [NzTableInnerScroll](ng-zorro-antd-nztableinnerscroll.md) |
| 0.42 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.43 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.43 | 1 | [NzTimeline](ng-zorro-antd-nztimeline.md) |
| 0.43 | 1 | [NzListItem](ng-zorro-antd-nzlistitem.md) |
| 0.43 | 1 | [NzFormControl](ng-zorro-antd-nzformcontrol.md) |
| 0.43 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.43 | 1 | [NzCheckboxGroup](ng-zorro-antd-nzcheckboxgroup.md) |
| 0.43 | 1 | [NzSkeleton](ng-zorro-antd-nzskeleton.md) |
| 0.43 | 1 | [NzTableInnerDefault](ng-zorro-antd-nztableinnerdefault.md) |
| 0.43 | 1 | [NzGraphEdge](ng-zorro-antd-nzgraphedge.md) |
| 0.43 | 1 | [NzTableSorters](ng-zorro-antd-nztablesorters.md) |
| 0.43 | 1 | [App](ng-zorro-antd-app.md) |
| 0.44 | 1 | [NzComment](ng-zorro-antd-nzcomment.md) |
| 0.44 | 1 | [NzDivider](ng-zorro-antd-nzdivider.md) |
| 0.44 | 1 | [NzBadgeSup](ng-zorro-antd-nzbadgesup.md) |
| 0.44 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.44 | 1 | [Tab](../tusen-ai-naive-ui/naive-ui-tab.md) |
| 0.44 | 1 | [TooltipDemoSkipDelay](../huntabyte-bits-ui/docs-tooltipdemoskipdelay.md) |
| 0.45 | 1 | [NzSelectArrow](ng-zorro-antd-nzselectarrow.md) |
| 0.45 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.45 | 1 | [Popover](../leboncoin-spark-web/spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.45 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.45 | 1 | [NzPageHeader](ng-zorro-antd-nzpageheader.md) |
| 0.45 | 1 | [NzListItemMeta](ng-zorro-antd-nzlistitemmeta.md) |
| 0.45 | 1 | [ScrollingList](../leboncoin-spark-web/spark-ui-components-scrollinglist.md) |
| 0.45 | 1 | [NzList](ng-zorro-antd-nzlist.md) |
| 0.45 | 1 | [NzResult](ng-zorro-antd-nzresult.md) |
| 0.45 | 1 | [NzTableContent](ng-zorro-antd-nztablecontent.md) |
| 0.45 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |

## Where these numbers came from

- Source: `components/descriptions/descriptions.component.ts`
- Read on 2026-12-02
- Fingerprint `58212c6805f5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
