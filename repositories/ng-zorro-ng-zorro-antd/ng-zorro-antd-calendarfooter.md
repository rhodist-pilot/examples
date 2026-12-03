---
component: NG-ZORRO/ng-zorro-antd#components/date-picker/calendar-footer.component.ts:CalendarFooter
name: CalendarFooter
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@wenqi73"
ownerSource: codeowners
version: 22.2.1
score: 82.17
dimensions:
  accessibility: 1
  api-design: 0.9143
  code-quality: 0.9167
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 1
  performance: 0.5952
  resilience: 0.8
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - import-hygiene
  - input-documentation
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/cron-expression/cron-expression-preview.component.ts:NzCronExpressionPreview
  - NG-ZORRO/ng-zorro-antd#components/pagination/pagination-item.component.ts:NzPaginationItem
  - NG-ZORRO/ng-zorro-antd#components/pagination/pagination-simple.component.ts:NzPaginationSimple
  - NG-ZORRO/ng-zorro-antd#components/table/src/addon/filter.component.ts:NzTableFilter
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/fixed-widgets/fixed-widgets.component.ts:FixedWidgets
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: e80bf71a831b
---

# CalendarFooter

[← all components](../../README.md) · 82.2 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@wenqi73](https://github.com/wenqi73) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title CalendarFooter
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["CalendarFooter"]{1.000, 1.000, 0.914, 0.000, 0.831, 0.595, 0.917, 1.000, 1.000, 0.800, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 6 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 6 of 6 | 91% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 4 of 4 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 80% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: locale, showToday, showNow, hasTimePicker, isRange, okDisabled, disabledDate, extraFooter, rangeQuickSelector, onClickOk, onClickToday. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 113356 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

8 elements, nested 4 deep: 3 interactive, 5 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ div           when extraFooter is true
├─ a             text from prop  ·  when showToday is true  ·  role="button"
└─ ul            when hasTimePicker is true or rangeQuickSelector is true
   ├─ li         when showNow is true
   │  └─ a       text from prop
   └─ li         when hasTimePicker is true
      └─ button  text from prop
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title CalendarFooter
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CalendarFooter: [0.93, 0.50] radius: 8, color: #1a7f37
    NzCronExpressionPreview: [0.82, 0.22]
    NzPaginationItem: [0.50, 0.42]
    NzPaginationSimple: [0.43, 0.30]
    NzTableFilter: [0.43, 0.26]
    FixedWidgets: [0.31, 0.32]
    NzTabNavOperation: [0.23, 0.30]
    FocusTrap: [0.18, 0.10]
    NzModalFooter: [0.08, 0.45]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.39 | 1 | [NzCronExpressionPreview](ng-zorro-antd-nzcronexpressionpreview.md) |
| 0.41 | 1 | [NzPaginationItem](ng-zorro-antd-nzpaginationitem.md) |
| 0.42 | 1 | [NzPaginationSimple](ng-zorro-antd-nzpaginationsimple.md) |
| 0.42 | 1 | [NzTableFilter](ng-zorro-antd-nztablefilter.md) |
| 0.43 | 1 | [FixedWidgets](ng-zorro-antd-fixedwidgets.md) |
| 0.44 | 1 | [NzTabNavOperation](ng-zorro-antd-nztabnavoperation.md) |
| 0.44 | 1 | [FocusTrap](../tailwindlabs-headlessui/playground-vue-focustrap.md) |
| 0.45 | 1 | [NzModalFooter](ng-zorro-antd-nzmodalfooter.md) |
| 0.45 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.45 | 1 | [NzAlert](ng-zorro-antd-nzalert.md) |
| 0.46 | 1 | [DropdownMenuMultipleTest](../sveltejs-kit/tests-dropdownmenumultipletest.md) |
| 0.46 | 1 | [CarouselArrow](../tusen-ai-naive-ui/naive-ui-carouselarrow.md) |
| 0.46 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.46 | 1 | [NzRateItem](ng-zorro-antd-nzrateitem.md) |
| 0.46 | 1 | [NzCarousel](ng-zorro-antd-nzcarousel.md) |
| 0.46 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) |
| 0.47 | 1 | [ColorInput](../ant-design-ant-design/antd-colorinput.md) |
| 0.47 | 1 | [NzCollapsePanel](ng-zorro-antd-nzcollapsepanel.md) |
| 0.47 | 1 | [NzSplitterBar](ng-zorro-antd-nzsplitterbar.md) |
| 0.47 | 1 | [Tabs.List](../leboncoin-spark-web/spark-ui-components-tabs-list.md) |
| 0.47 | 1 | [PropCopy](../huntabyte-bits-ui/docs-propcopy.md) |
| 0.47 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.47 | 1 | [Banner](../acme-design-system/fixture-feature-rhodist-ignore-banner.md) |
| 0.47 | 2 | [ContextMenuForceMountTest](../sveltejs-kit/tests-contextmenuforcemounttest.md), [DropdownMenuForceMountTest](../sveltejs-kit/tests-dropdownmenuforcemounttest.md) |
| 0.48 | 1 | [AccordionMultiTestControlled](../sveltejs-kit/tests-accordionmultitestcontrolled.md) |
| 0.48 | 1 | [DropdownMenu](../tusen-ai-naive-ui/naive-ui-dropdownmenu.md) |
| 0.48 | 1 | [Example](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-both-apis-example.md) |
| 0.48 | 1 | [NzCheckListContent](ng-zorro-antd-nzchecklistcontent.md) |
| 0.48 | 1 | [NzCronExpressionInput](ng-zorro-antd-nzcronexpressioninput.md) |
| 0.48 | 1 | [NzPaginationOptions](ng-zorro-antd-nzpaginationoptions.md) |
| 0.48 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) |
| 0.48 | 1 | [NzTimePickerPanel](ng-zorro-antd-nztimepickerpanel.md) |
| 0.48 | 1 | [Popover](../tailwindlabs-headlessui/playground-vue-popover.md) |
| 0.48 | 1 | [NzFloatButton](ng-zorro-antd-nzfloatbutton.md) |
| 0.48 | 5 | [DateHeader](ng-zorro-antd-dateheader.md), [DecadeHeader](ng-zorro-antd-decadeheader.md), [MonthHeader](ng-zorro-antd-monthheader.md), [QuarterHeader](ng-zorro-antd-quarterheader.md), [YearHeader](ng-zorro-antd-yearheader.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/date-picker/calendar-footer.component.ts`
- Read on 2026-12-02
- Fingerprint `e80bf71a831b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
