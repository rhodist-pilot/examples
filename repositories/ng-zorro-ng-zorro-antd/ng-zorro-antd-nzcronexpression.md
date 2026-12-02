---
component: NG-ZORRO/ng-zorro-antd#components/cron-expression/cron-expression.component.ts:NzCronExpression
name: NzCronExpression
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@OriginRing"
ownerSource: codeowners
version: 22.2.1
score: 66.24
dimensions:
  accessibility: null
  api-design: 0.9
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.2162
  resilience: 0.6
  security: 1
  testing: 0.4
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
  - import-hygiene
  - input-documentation
  - light-dependencies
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
  - NG-ZORRO/ng-zorro-antd#components/code-editor/code-editor.component.ts:NzCodeEditor
  - NG-ZORRO/ng-zorro-antd#components/auto-complete/autocomplete.component.ts:NzAutocomplete
  - NG-ZORRO/ng-zorro-antd#components/space/space.component.ts:NzSpace
  - NG-ZORRO/ng-zorro-antd#components/spin/spin.component.ts:NzSpin
  - tusen-ai/naive-ui#src/empty/src/Empty.tsx:Empty
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 30bdd85532e6
---

# NzCronExpression

[← all components](../../README.md) · 66.2 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@OriginRing](https://github.com/OriginRing) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzCronExpression
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzCronExpression"]{1.000, 0.900, 0.000, 0.400, 0.216, 0.938, 1.000, 0.000, 0.600, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 90% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
| Performance | 0.05 | 60% | 1 of 5 | 22%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 2 of 4 | 60% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzStatus, nzSize, nzType, nzCollapseDisable, nzExtra, nzSemantic, nzBorderless, nzDisabled. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 551034 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 60781 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Dependency weight | Performance | 22% | The component delivers little code from outside its own repository. | The component delivers 364.9 KB of code from outside its repository, most of it from luxon, cron-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 6 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

8 elements, nested 4 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ div
│  ├─ div
│  │  └─ nz-cron-expression-input
│  ├─ div
│  │  └─ nz-cron-expression-label
│  └─ nz-cron-expression-preview   when nzCollapseDisable is false
└─ div                             when nzExtra is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-cron-expression-input** — Rhodist could not tell what kind of element \<nz-cron-expression-input> is.
- (~) **nz-cron-expression-label** — Rhodist could not tell what kind of element \<nz-cron-expression-label> is.
- (~) **nz-cron-expression-preview** — Rhodist could not tell what kind of element \<nz-cron-expression-preview> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzCronExpression
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzCronExpression: [0.93, 0.50] radius: 8, color: #1a7f37
    NzCodeEditor: [0.82, 0.31]
    NzAutocomplete: [0.43, 0.82]
    NzSpace: [0.22, 0.63]
    NzSpin: [0.18, 0.80]
    Empty: [0.16, 0.44]
    TreeNode: [0.14, 0.10]
    CollapseItem: [0.09, 0.33]
    NzRadioGroup: [0.08, 0.78]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [NzCodeEditor](ng-zorro-antd-nzcodeeditor.md) |
| 0.29 | 1 | [NzAutocomplete](ng-zorro-antd-nzautocomplete.md) |
| 0.31 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.31 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.32 | 1 | [Empty](../tusen-ai-naive-ui/naive-ui-src-empty-src-empty-empty.md) |
| 0.32 | 1 | [TreeNode](../tusen-ai-naive-ui/naive-ui-treenode.md) |
| 0.32 | 1 | [CollapseItem](../tusen-ai-naive-ui/naive-ui-collapseitem.md) |
| 0.32 | 1 | [NzRadioGroup](ng-zorro-antd-nzradiogroup.md) |
| 0.33 | 1 | [NzModalTitle](ng-zorro-antd-nzmodaltitle.md) |
| 0.33 | 1 | [NzMessageContainer](ng-zorro-antd-nzmessagecontainer.md) |
| 0.33 | 1 | [UploadTrigger](../tusen-ai-naive-ui/naive-ui-uploadtrigger.md) |
| 0.33 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.33 | 1 | [Col · naive-ui](../tusen-ai-naive-ui/naive-ui-col.md) |
| 0.33 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.34 | 1 | [Result](../tusen-ai-naive-ui/naive-ui-result.md) |
| 0.34 | 1 | [Col · antd](../ant-design-ant-design/antd-col.md) |
| 0.34 | 1 | [Message](../tusen-ai-naive-ui/naive-ui-message.md) |
| 0.34 | 1 | [DropdownMenu](../tusen-ai-naive-ui/naive-ui-dropdownmenu.md) |
| 0.34 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.34 | 1 | [MainTable](../tusen-ai-naive-ui/naive-ui-maintable.md) |
| 0.34 | 1 | [NzSliderTrack](ng-zorro-antd-nzslidertrack.md) |
| 0.34 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.34 | 1 | [NzTableInnerDefault](ng-zorro-antd-nztableinnerdefault.md) |
| 0.34 | 1 | [NzNotificationContainer](ng-zorro-antd-nznotificationcontainer.md) |
| 0.35 | 1 | [NzOption](ng-zorro-antd-nzoption.md) |
| 0.35 | 1 | [NzTooltip](ng-zorro-antd-nztooltip.md) |
| 0.35 | 1 | [Tab](../tusen-ai-naive-ui/naive-ui-tab.md) |
| 0.35 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.35 | 1 | [Popover](../leboncoin-spark-web/spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.35 | 2 | [RouterLinkStub · @vue/test-utils](../vuejs-test-utils/vue-test-utils-routerlinkstub.md), [RouterLinkStub · @vue/test-utils](../vuejs-test-utils/vue-test-utils-routerlinkstub.md) |
| 0.35 | 1 | [NzCronExpressionLabel](ng-zorro-antd-nzcronexpressionlabel.md) |
| 0.35 | 1 | [CascaderSubmenu](../tusen-ai-naive-ui/naive-ui-cascadersubmenu.md) |
| 0.35 | 1 | [Space.Compact](../ant-design-ant-design/antd-space-compact.md) |
| 0.35 | 1 | [Month](../tusen-ai-naive-ui/naive-ui-month.md) |
| 0.35 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.35 | 1 | [TransferHeader](../tusen-ai-naive-ui/naive-ui-src-legacy-transfer-src-transferheader-transferheader.md) |
| 0.35 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.35 | 1 | [TimelineItem](../tusen-ai-naive-ui/naive-ui-timelineitem.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/cron-expression/cron-expression.component.ts`
- Read on 2026-12-02
- Fingerprint `30bdd85532e6`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
