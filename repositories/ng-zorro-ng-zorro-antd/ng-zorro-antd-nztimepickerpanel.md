---
component: NG-ZORRO/ng-zorro-antd#components/time-picker/time-picker-panel.component.ts:NzTimePickerPanel
name: NzTimePickerPanel
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@wenqi73"
ownerSource: codeowners
version: 22.2.1
score: 74.51
dimensions:
  accessibility: 1
  api-design: 0.7363
  code-quality: 0.8438
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0.8571
  performance: 0.4349
  resilience: 0.0889
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 21
failing:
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
  - loading-state-handling
  - null-tolerance
  - pluralization
  - small-bundle
  - small-compressed-bundle
  - small-files
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/table/src/addon/filter.component.ts:NzTableFilter
  - NG-ZORRO/ng-zorro-antd#components/carousel/carousel.component.ts:NzCarousel
  - NG-ZORRO/ng-zorro-antd#components/cron-expression/cron-expression-preview.component.ts:NzCronExpressionPreview
  - NG-ZORRO/ng-zorro-antd#components/check-list/check-list-content.component.ts:NzCheckListContent
  - codesandbox/sandpack#dist/index.mjs:SandpackPreview
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: b92f668ddd4e
---

# NzTimePickerPanel

[← all components](../../README.md) · 74.5 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@wenqi73](https://github.com/wenqi73) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzTimePickerPanel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzTimePickerPanel"]{1.000, 1.000, 0.736, 0.000, 0.800, 0.435, 0.844, 1.000, 0.857, 0.089, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 74% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 2 of 5 | 43%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 7 | 84% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 2 of 3 | 86% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 4 | 9%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzInDatePicker, nzAddOn, nzHideDisabledOptions, nzClearText, nzNowText, nzOkText, nzPlaceHolder, nzUse12Hours, nzDefaultOpenValue, onClosePanel, nzAllowEmpty, nzDisabledHours, nzDisabledMinutes, nzDisabledSeconds, format, nzHourStep, nzMinuteStep, nzSecondStep. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 153044 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 18% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Input count | API Design | 20% | The component takes few enough inputs to be understood at a glance. | The component takes 18 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Missing optional inputs | Resilience & Error Handling | 22% | Every optional input can be left out without breaking the component. | Add defensive access for the 14 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Compressed bundle size | Performance | 32% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 24206 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 6 deep import(s) with imports from package entry points, which survive internal restructuring. |
| File size | Code Quality | 63% | The component is small enough to read in one sitting. | The component is 525 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/time-picker/time-picker-panel.component.ts:40` | `unicorn/no-new-array` | error | Do not use `new Array(singleArgument)`. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

23 elements, nested 5 deep: 6 interactive, 10 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-time-picker-panel
├─ div                when nzInDatePicker is true
│  └─ div             text from i18n
├─ div
│  ├─ ul              when hourEnabled is true
│  │  └─ li           when nzHideDisabledOptions is false or hour.disabled is false
│  │     └─ div       text from prop
│  ├─ ul              when minuteEnabled is true
│  │  └─ li           when nzHideDisabledOptions is false or minute.disabled is false
│  │     └─ div       text from prop
│  ├─ ul              when secondEnabled is true
│  │  └─ li           when nzHideDisabledOptions is false or second.disabled is false
│  │     └─ div       text from prop
│  └─ ul              when nzUse12Hours is true
│     └─ li
│        └─ div       text from prop
└─ div                when nzInDatePicker is false
   ├─ div             when nzAddOn is true
   └─ ul
      ├─ li
      │  └─ a         text from prop
      └─ li
         └─ button    text from prop
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-time-picker-panel** — Rhodist could not tell what kind of element \<nz-time-picker-panel> is.
- (!) **li** — Responds to pointer input but not to the keyboard.
- (!) **li** — Responds to pointer input but not to the keyboard.
- (!) **li** — Responds to pointer input but not to the keyboard.
- (!) **li** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzTimePickerPanel
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzTimePickerPanel: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTableFilter: [0.82, 0.37]
    NzCarousel: [0.52, 0.49]
    NzCronExpressionPreview: [0.35, 0.37]
    NzCheckListContent: [0.25, 0.42]
    SandpackPreview · codesandbox/sandpack-react +1 tied: [0.24, 0.10]
    NzHashCode: [0.19, 0.36]
    NzInputWrapper: [0.19, 0.52]
    CalendarFooter: [0.08, 0.65]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.40 | 1 | [NzTableFilter](ng-zorro-antd-nztablefilter.md) |
| 0.43 | 1 | [NzCarousel](ng-zorro-antd-nzcarousel.md) |
| 0.45 | 1 | [NzCronExpressionPreview](ng-zorro-antd-nzcronexpressionpreview.md) |
| 0.46 | 1 | [NzCheckListContent](ng-zorro-antd-nzchecklistcontent.md) |
| 0.46 | 2 | [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackpreview.md), [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackpreview.md) |
| 0.47 | 1 | [NzHashCode](ng-zorro-antd-nzhashcode.md) |
| 0.47 | 1 | [NzInputWrapper](ng-zorro-antd-nzinputwrapper.md) |
| 0.48 | 1 | [CalendarFooter](ng-zorro-antd-calendarfooter.md) |
| 0.48 | 1 | [NzTransferList](ng-zorro-antd-nztransferlist.md) |
| 0.48 | 1 | [NzTransfer](ng-zorro-antd-nztransfer.md) |
| 0.49 | 1 | [NzUploadList](ng-zorro-antd-nzuploadlist.md) |
| 0.49 | 1 | [NzTableSelection](ng-zorro-antd-nztableselection.md) |
| 0.49 | 1 | [NzColorFormat](ng-zorro-antd-nzcolorformat.md) |
| 0.49 | 1 | [Popover](../tailwindlabs-headlessui/playground-vue-popover.md) |
| 0.49 | 1 | [NzQRCode](ng-zorro-antd-nzqrcode.md) |
| 0.49 | 2 | [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackconsole.md), [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackconsole.md) |
| 0.50 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.50 | 1 | [ComboboxTest](../sveltejs-kit/tests-comboboxtest.md) |
| 0.50 | 1 | [NzPaginationSimple](ng-zorro-antd-nzpaginationsimple.md) |
| 0.50 | 1 | [FixedWidgets](ng-zorro-antd-fixedwidgets.md) |
| 0.50 | 1 | [NzInputOtp](ng-zorro-antd-nzinputotp.md) |
| 0.50 | 1 | [ComponentMeta](ng-zorro-antd-componentmeta.md) |
| 0.50 | 1 | [NzStep](ng-zorro-antd-nzstep.md) |
| 0.50 | 1 | [NzPaginationItem](ng-zorro-antd-nzpaginationitem.md) |
| 0.50 | 1 | [ComboboxForceMountTest](../sveltejs-kit/tests-comboboxforcemounttest.md) |
| 0.51 | 1 | [DateRangePickerTest](../sveltejs-kit/tests-daterangepickertest.md) |
| 0.51 | 1 | [SelectTest](../sveltejs-kit/tests-selecttest.md) |
| 0.51 | 1 | [NzTabNavOperation](ng-zorro-antd-nztabnavoperation.md) |
| 0.51 | 1 | [SelectForceMountTest](../sveltejs-kit/tests-selectforcemounttest.md) |
| 0.51 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.51 | 2 | [ContextMenuForceMountTest](../sveltejs-kit/tests-contextmenuforcemounttest.md), [DropdownMenuForceMountTest](../sveltejs-kit/tests-dropdownmenuforcemounttest.md) |
| 0.51 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.51 | 1 | [NavigationMenuTest](../sveltejs-kit/tests-navigationmenutest.md) |
| 0.51 | 1 | [Side](ng-zorro-antd-side.md) |
| 0.52 | 1 | [NzImagePreview](ng-zorro-antd-nzimagepreview.md) |
| 0.52 | 1 | [DropdownMenuMultipleTest](../sveltejs-kit/tests-dropdownmenumultipletest.md) |
| 0.52 | 1 | [NzCodeBox](ng-zorro-antd-nzcodebox.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/time-picker/time-picker-panel.component.ts`
- Read on 2026-12-02
- Fingerprint `b92f668ddd4e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
