---
component: NG-ZORRO/ng-zorro-antd#components/progress/progress.component.ts:NzProgress
name: NzProgress
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@simplejason"
ownerSource: codeowners
version: 22.2.1
score: 63.98
dimensions:
  accessibility: null
  api-design: 0.82
  code-quality: 0.7873
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.5014
  resilience: 0.3215
  security: 1
  testing: 0.4
  token-compliance: 1
  versioning: 1
findings: 20
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-inputs
  - import-hygiene
  - input-defaults
  - input-documentation
  - pluralization
  - simple-functions
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/scrolling-list/ScrollingList.tsx:ScrollingList
  - NG-ZORRO/ng-zorro-antd#components/divider/divider.component.ts:NzDivider
  - NG-ZORRO/ng-zorro-antd#components/statistic/statistic.component.ts:NzStatistic
  - NG-ZORRO/ng-zorro-antd#components/cron-expression/cron-expression.component.ts:NzCronExpression
  - NG-ZORRO/ng-zorro-antd#components/spin/spin.component.ts:NzSpin
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 21049c560544
---

# NzProgress

[← all components](../../README.md) · 64.0 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@simplejason](https://github.com/simplejason) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzProgress
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzProgress"]{1.000, 0.820, 0.000, 0.400, 0.501, 0.787, 1.000, 0.000, 0.322, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 82% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 7 | 79% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 32%, below threshold |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzShowInfo, nzWidth, nzStrokeColor, nzSize, nzFormat, nzSuccessPercent, nzPercent, nzStrokeWidth, nzGapDegree, nzStatus, nzType, nzGapPosition, nzStrokeLinecap, nzSteps. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 51562 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Complexity | Code Quality | 25% | No function in the component is too complex to follow. | The most complex function scores 25 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 6 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Compressed bundle size | Performance | 56% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 9650 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Input count | API Design | 60% | The component takes few enough inputs to be understood at a glance. | The component takes 14 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input defaults | API Design | 64% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

17 elements, nested 6 deep: 0 interactive, 8 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
span                             when nzShowInfo is true
└─ nz-icon                       when nzFormat is false
div
├─ div                           when nzType is 'line'
│  ├─ div                        when isSteps is true
│  │  └─ div
│  └─ div                        when isSteps is false
│     └─ div
│        ├─ div
│        └─ div                  when nzSuccessPercent is true or nzSuccessPercent is 0
└─ div                           when isCircleStyle is true
   └─ :svg:svg
      ├─ :svg:defs               when isGradient is true
      │  └─ :svg:linearGradient
      │     └─ :svg:stop
      ├─ :svg:path
      └─ :svg:path
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **:svg:svg** — Rhodist could not tell what kind of element <:svg:svg> is.
- (~) **:svg:defs** — Rhodist could not tell what kind of element <:svg:defs> is.
- (~) **:svg:linearGradient** — Rhodist could not tell what kind of element <:svg:linearGradient> is.
- (~) **:svg:stop** — Rhodist could not tell what kind of element <:svg:stop> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzProgress
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzProgress: [0.93, 0.50] radius: 8, color: #1a7f37
    ScrollingList: [0.82, 0.90]
    NzDivider: [0.67, 0.69]
    NzStatistic: [0.56, 0.63]
    NzCronExpression: [0.48, 0.55]
    NzSpin: [0.47, 0.69]
    NzAutocomplete: [0.08, 0.70]
    NzFloatButtonContent: [0.08, 0.71]
    NzSiderTrigger: [0.08, 0.70]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.36 | 1 | [ScrollingList](../leboncoin-spark-web/spark-ui-components-scrollinglist.md) |
| 0.37 | 1 | [NzDivider](ng-zorro-antd-nzdivider.md) |
| 0.37 | 1 | [NzStatistic](ng-zorro-antd-nzstatistic.md) |
| 0.38 | 1 | [NzCronExpression](ng-zorro-antd-nzcronexpression.md) |
| 0.38 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.39 | 1 | [NzAutocomplete](ng-zorro-antd-nzautocomplete.md) |
| 0.39 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.39 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.40 | 1 | [NzCard](ng-zorro-antd-nzcard.md) |
| 0.40 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.40 | 1 | [NzTableSorters](ng-zorro-antd-nztablesorters.md) |
| 0.40 | 1 | [NzTreeNodeTitle](ng-zorro-antd-nztreenodetitle.md) |
| 0.40 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.40 | 1 | [NzStep](ng-zorro-antd-nzstep.md) |
| 0.40 | 2 | [NzSliderMarks](ng-zorro-antd-nzslidermarks.md), [NzSliderStep](ng-zorro-antd-nzsliderstep.md) |
| 0.41 | 1 | [NzBadge](ng-zorro-antd-nzbadge.md) |
| 0.41 | 1 | [NzBreadCrumbItem](ng-zorro-antd-nzbreadcrumbitem.md) |
| 0.41 | 1 | [WaQrCode](../shoelace-style-webawesome/awesome-me-webawesome-waqrcode.md) |
| 0.41 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.41 | 1 | [Combobox](../huntabyte-bits-ui/docs-combobox.md) |
| 0.41 | 1 | [NzAlert](ng-zorro-antd-nzalert.md) |
| 0.41 | 1 | [NzBadgeSup](ng-zorro-antd-nzbadgesup.md) |
| 0.41 | 1 | [NzDescriptions](ng-zorro-antd-nzdescriptions.md) |
| 0.42 | 1 | [ProgressTracker](../leboncoin-spark-web/spark-ui-components-progresstracker.md) |
| 0.42 | 1 | [NzCollapse](ng-zorro-antd-nzcollapse.md) |
| 0.42 | 1 | [Popover](../leboncoin-spark-web/spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.42 | 1 | [Code](../tusen-ai-naive-ui/naive-ui-code.md) |
| 0.42 | 1 | [TooltipDemoSkipDelay](../huntabyte-bits-ui/docs-tooltipdemoskipdelay.md) |
| 0.42 | 1 | [NzQRCode](ng-zorro-antd-nzqrcode.md) |
| 0.42 | 1 | [NzSpaceCompact](ng-zorro-antd-nzspacecompact.md) |
| 0.42 | 1 | [NzTableInnerDefault](ng-zorro-antd-nztableinnerdefault.md) |
| 0.42 | 1 | [NzList](ng-zorro-antd-nzlist.md) |
| 0.42 | 1 | [SlotMachineNumber](../tusen-ai-naive-ui/naive-ui-slotmachinenumber.md) |
| 0.42 | 1 | [NzTreeNodeSwitcher](ng-zorro-antd-nztreenodeswitcher.md) |
| 0.43 | 1 | [Layout](../ant-design-ant-design/antd-layout.md) |
| 0.43 | 1 | [SlotMachine](../tusen-ai-naive-ui/naive-ui-slotmachine.md) |
| 0.43 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.43 | 1 | [NzStatisticContentValue](ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.43 | 1 | [Cell](../tusen-ai-naive-ui/naive-ui-cell.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/progress/progress.component.ts`
- Read on 2026-12-02
- Fingerprint `21049c560544`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
