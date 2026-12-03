---
component: NG-ZORRO/ng-zorro-antd#components/date-picker/lib/date-table.component.ts:DateTable
name: DateTable
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 22.2.1
score: 67.15
dimensions:
  accessibility: 0.8333
  api-design: 0.8
  code-quality: 0.8792
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0.8
  performance: 0.5952
  resilience: 0
  security: 1
  testing: 0.3077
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
  - import-hygiene
  - input-defaults
  - input-documentation
  - interaction-tests
  - labels-from-page
  - null-tolerance
  - pluralization
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/date-picker/lib/decade-table.component.ts:DecadeTable
  - NG-ZORRO/ng-zorro-antd#components/date-picker/lib/month-table.component.ts:MonthTable
  - NG-ZORRO/ng-zorro-antd#components/date-picker/lib/quarter-table.component.ts:QuarterTable
  - NG-ZORRO/ng-zorro-antd#components/date-picker/lib/year-table.component.ts:YearTable
  - tailwindlabs/headlessui#playgrounds/vue/src/components/tabs/tabs.vue:Tabs
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 90a5c48791a1
---

# DateTable

[← all components](../../README.md) · 67.2 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title DateTable
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["DateTable"]{0.833, 1.000, 0.800, 0.000, 0.308, 0.595, 0.879, 1.000, 0.800, 0.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 | 83% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 31%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 88% |
| Dependencies | 0.07 | 70% | 4 of 4 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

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
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: format. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put what the page passes — its attributes on the web, the modifier in Jetpack Compose — on the element that carries the component's role, or accept a label and a description as inputs and set them there. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 9% | Raw bundle is 86916 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

13 elements, nested 6 deep: 1 interactive, 7 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
table               role="grid"
├─ thead            when headRow is true and headRow has items
│  └─ tr            role="row"
│     ├─ th         when showWeek is true  ·  role="columnheader"
│     └─ th         text from prop  ·  role="columnheader"
└─ tbody
   └─ tr            role="row"
      ├─ td         text from prop  ·  when row.weekNum is true  ·  role="gridcell"
      └─ td         role="gridcell"  ·  aria-selected="(dynamic)"  ·  aria-disabled="(dynamic)"
         ├─ div     text from prop  ·  when cell.cellRender is false
         └─ div     when prefixCls is not 'ant-picker' and prefixCls is 'ant-picker-calendar'
            ├─ div  text from prop  ·  when cell.fullCellRender is false
            └─ div  when cell.fullCellRender is false
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **td** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title DateTable
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DateTable: [0.93, 0.50] radius: 8, color: #1a7f37
    DecadeTable +3 tied: [0.82, 0.56]
    Tabs: [0.11, 0.24]
    SimpleTabs: [0.10, 0.26]
    MobileNav: [0.09, 0.10]
    AccordionDemoHorizontalCards: [0.09, 0.27]
    DateRangePickerDemo: [0.09, 0.26]
    PropsTable: [0.08, 0.32]
    TooltipDemoSkipDelay: [0.08, 0.12]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.06 | 4 | [DecadeTable](ng-zorro-antd-decadetable.md), [MonthTable](ng-zorro-antd-monthtable.md), [QuarterTable](ng-zorro-antd-quartertable.md), [YearTable](ng-zorro-antd-yeartable.md) |
| 0.43 | 1 | [Tabs](../tailwindlabs-headlessui/playground-vue-tabs.md) |
| 0.44 | 1 | [SimpleTabs](../tailwindlabs-headlessui/playground-vue-simpletabs.md) |
| 0.44 | 1 | [MobileNav](../huntabyte-bits-ui/docs-mobilenav.md) |
| 0.44 | 1 | [AccordionDemoHorizontalCards](../huntabyte-bits-ui/docs-accordiondemohorizontalcards.md) |
| 0.44 | 1 | [DateRangePickerDemo](../huntabyte-bits-ui/docs-daterangepickerdemo.md) |
| 0.44 | 1 | [PropsTable](../huntabyte-bits-ui/docs-propstable.md) |
| 0.44 | 1 | [TooltipDemoSkipDelay](../huntabyte-bits-ui/docs-tooltipdemoskipdelay.md) |
| 0.45 | 1 | [DropdownMenuScrollPaddingTest](../sveltejs-kit/tests-dropdownmenuscrollpaddingtest.md) |
| 0.45 | 2 | [DateRangeFieldDemo](../huntabyte-bits-ui/docs-daterangefielddemo.md), [TimeRangeFieldDemo](../huntabyte-bits-ui/docs-timerangefielddemo.md) |
| 0.45 | 1 | [A11yInputOTP](../leboncoin-spark-web/spark-a11yinputotp.md) |
| 0.45 | 5 | [DateHeader](ng-zorro-antd-dateheader.md), [DecadeHeader](ng-zorro-antd-decadeheader.md), [MonthHeader](ng-zorro-antd-monthheader.md), [QuarterHeader](ng-zorro-antd-quarterheader.md), [YearHeader](ng-zorro-antd-yearheader.md) |
| 0.45 | 1 | [ContextMenuDemoNested](../huntabyte-bits-ui/docs-contextmenudemonested.md) |
| 0.45 | 3 | [ComboboxCountries](../tailwindlabs-headlessui/playground-vue-comboboxcountries.md), [ComboboxOpenOnFocus](../tailwindlabs-headlessui/playground-vue-comboboxopenonfocus.md), [ComboboxWithPureTailwind](../tailwindlabs-headlessui/playground-vue-comboboxwithpuretailwind.md) |
| 0.45 | 1 | [MenubarDemo](../huntabyte-bits-ui/docs-menubardemo.md) |
| 0.45 | 1 | [AccordionDemo](../huntabyte-bits-ui/docs-accordiondemo.md) |
| 0.45 | 1 | [Disclosure](../tailwindlabs-headlessui/playground-vue-disclosure.md) |
| 0.45 | 1 | [Popover](../tailwindlabs-headlessui/playground-vue-popover.md) |
| 0.46 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.46 | 1 | [DropdownWithinDialog](../leboncoin-spark-web/spark-dropdownwithindialog.md) |
| 0.46 | 1 | [Listbox](../tailwindlabs-headlessui/playground-vue-listbox.md) |
| 0.46 | 1 | [DropdownMenuDemo](../huntabyte-bits-ui/docs-dropdownmenudemo.md) |
| 0.46 | 1 | [ContextMenuDemo](../huntabyte-bits-ui/docs-contextmenudemo.md) |
| 0.46 | 1 | [A11yMeter](../leboncoin-spark-web/spark-a11ymeter.md) |
| 0.46 | 1 | [Menu](../tailwindlabs-headlessui/playground-vue-menu.md) |
| 0.46 | 1 | [TooltipDemoDelayDuration](../huntabyte-bits-ui/docs-tooltipdemodelayduration.md) |
| 0.46 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.46 | 1 | [A11yCircularMeter](../leboncoin-spark-web/spark-a11ycircularmeter.md) |
| 0.46 | 1 | [MenuWithTransition](../tailwindlabs-headlessui/playground-vue-menuwithtransition.md) |
| 0.46 | 1 | [A11yRadioGroup](../leboncoin-spark-web/spark-a11yradiogroup.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/date-picker/lib/date-table.component.ts`
- Read on 2026-12-02
- Fingerprint `90a5c48791a1`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
