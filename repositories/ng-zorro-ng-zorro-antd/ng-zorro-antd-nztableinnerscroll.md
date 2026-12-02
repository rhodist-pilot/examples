---
component: NG-ZORRO/ng-zorro-antd#components/table/src/table/table-inner-scroll.component.ts:NzTableInnerScroll
name: NzTableInnerScroll
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 22.2.1
score: 63.36
dimensions:
  accessibility: null
  api-design: 0.7306
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.2767
  resilience: 0.3765
  security: 1
  testing: 0.4
  token-compliance: 1
  versioning: 1
findings: 19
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
  - NG-ZORRO/ng-zorro-antd#components/table/src/table/table-inner-default.component.ts:NzTableInnerDefault
  - NG-ZORRO/ng-zorro-antd#components/table/src/table/table-content.component.ts:NzTableContent
  - NG-ZORRO/ng-zorro-antd#components/badge/badge-sup.component.ts:NzBadgeSup
  - NG-ZORRO/ng-zorro-antd#components/layout/sider-trigger.component.ts:NzSiderTrigger
  - NG-ZORRO/ng-zorro-antd#components/table/src/addon/sorters.component.ts:NzTableSorters
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 0d83afce7070
---

# NzTableInnerScroll

[← all components](../../README.md) · 63.4 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title NzTableInnerScroll
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzTableInnerScroll"]{1.000, 0.731, 0.000, 0.400, 0.277, 0.938, 1.000, 0.000, 0.377, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 73% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 28%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 38%, below threshold |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: data, scrollX, scrollY, contentTemplate, widthConfig, listOfColWidth, theadTemplate, tfootTemplate, tfootFixed, virtualTemplate, virtualItemSize, virtualMaxBufferPx, virtualMinBufferPx, tableMainElement, virtualForTrackBy, verticalScrollBarWidth, noDataVirtualHeight. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 143404 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 23210 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input count | API Design | 30% | The component takes few enough inputs to be understood at a glance. | The component takes 17 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 7 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

12 elements, nested 4 deep: 0 interactive, 5 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-table-inner-scroll
├─ div                          when scrollY is true
│  └─ table
├─ div                          when virtualTemplate is false
│  └─ table
├─ cdk-virtual-scroll-viewport  when virtualTemplate is true
│  └─ table
│     └─ tbody
├─ div                          when tfootFixed is 'bottom'
│  └─ table
└─ div                          when scrollY is false
   └─ table
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-table-inner-scroll** — Rhodist could not tell what kind of element \<nz-table-inner-scroll> is.
- (~) **cdk-virtual-scroll-viewport** — Rhodist could not tell what kind of element \<cdk-virtual-scroll-viewport> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzTableInnerScroll
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzTableInnerScroll: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTableInnerDefault: [0.82, 0.77]
    NzTableContent: [0.71, 0.80]
    NzBadgeSup: [0.40, 0.84]
    NzSiderTrigger: [0.20, 0.90]
    NzTableSorters: [0.13, 0.46]
    NzCronExpression: [0.11, 0.61]
    NzSpin: [0.11, 0.87]
    FormField: [0.08, 0.80]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.33 | 1 | [NzTableInnerDefault](ng-zorro-antd-nztableinnerdefault.md) |
| 0.34 | 1 | [NzTableContent](ng-zorro-antd-nztablecontent.md) |
| 0.37 | 1 | [NzBadgeSup](ng-zorro-antd-nzbadgesup.md) |
| 0.39 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.40 | 1 | [NzTableSorters](ng-zorro-antd-nztablesorters.md) |
| 0.40 | 1 | [NzCronExpression](ng-zorro-antd-nzcronexpression.md) |
| 0.40 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.41 | 1 | [FormField](../radix-ui-primitives/radix-ui-react-form-formfield.md) |
| 0.41 | 1 | [NzTreeVirtualScrollView](ng-zorro-antd-nztreevirtualscrollview.md) |
| 0.42 | 1 | [Segmented](../ant-design-ant-design/antd-segmented.md) |
| 0.42 | 1 | [NzDescriptions](ng-zorro-antd-nzdescriptions.md) |
| 0.42 | 2 | [NzSliderMarks](ng-zorro-antd-nzslidermarks.md), [NzSliderStep](ng-zorro-antd-nzsliderstep.md) |
| 0.42 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.42 | 1 | [NzTreeIndent](ng-zorro-antd-nztreeindent.md) |
| 0.42 | 1 | [Listy](../ant-design-ant-design/antd-listy.md) |
| 0.42 | 1 | [Time](../tusen-ai-naive-ui/naive-ui-time.md) |
| 0.43 | 1 | [NzRadioGroup](ng-zorro-antd-nzradiogroup.md) |
| 0.43 | 1 | [NzTreeNodeIndents](ng-zorro-antd-nztreenodeindents.md) |
| 0.43 | 1 | [NzSelectArrow](ng-zorro-antd-nzselectarrow.md) |
| 0.43 | 1 | [Masonry](../ant-design-ant-design/antd-masonry.md) |
| 0.43 | 1 | [PopoverPanel](../tailwindlabs-headlessui/headlessui-react-popoverpanel.md) |
| 0.43 | 1 | [ListboxOptions](../tailwindlabs-headlessui/headlessui-react-listboxoptions.md) |
| 0.43 | 1 | [TimelineItem](../tusen-ai-naive-ui/naive-ui-timelineitem.md) |
| 0.43 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.43 | 1 | [Result](../tusen-ai-naive-ui/naive-ui-result.md) |
| 0.43 | 1 | [NoCompactStyle](../ant-design-ant-design/antd-nocompactstyle.md) |
| 0.43 | 1 | [Pagination](../ant-design-ant-design/antd-pagination.md) |
| 0.43 | 1 | [NzStep](ng-zorro-antd-nzstep.md) |
| 0.43 | 1 | [NzFormControl](ng-zorro-antd-nzformcontrol.md) |
| 0.43 | 1 | [MenuItems](../tailwindlabs-headlessui/headlessui-react-menuitems.md) |
| 0.43 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.43 | 1 | [FormItem](../tusen-ai-naive-ui/naive-ui-formitem.md) |
| 0.43 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.43 | 1 | [NzSliderHandle](ng-zorro-antd-nzsliderhandle.md) |
| 0.43 | 1 | [Rate](../ant-design-ant-design/antd-rate.md) |
| 0.43 | 1 | [PureList](../ant-design-ant-design/antd-components-notification-purelist-purelist.md) |
| 0.43 | 1 | [StatusProvider](../ant-design-ant-design/antd-statusprovider.md) |
| 0.43 | 1 | [Empty](../tusen-ai-naive-ui/naive-ui-src-empty-src-empty-empty.md) |
| 0.43 | 1 | [NoFormStyle](../ant-design-ant-design/antd-noformstyle.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/table/src/table/table-inner-scroll.component.ts`
- Read on 2026-12-02
- Fingerprint `0d83afce7070`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
