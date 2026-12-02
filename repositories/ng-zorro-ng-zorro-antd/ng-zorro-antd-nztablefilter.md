---
component: NG-ZORRO/ng-zorro-antd#components/table/src/addon/filter.component.ts:NzTableFilter
name: NzTableFilter
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 22.2.1
score: 68.02
dimensions:
  accessibility: 1
  api-design: 0.8889
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0.8
  performance: 0.337
  resilience: 0.4
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 18
failing:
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
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - NG-ZORRO/ng-zorro-antd#components/pagination/pagination-simple.component.ts:NzPaginationSimple
  - NG-ZORRO/ng-zorro-antd#components/cron-expression/cron-expression-preview.component.ts:NzCronExpressionPreview
  - tailwindlabs/headlessui#playgrounds/vue/src/components/dialog/slide-over.vue:SlideOver
  - codesandbox/sandpack#dist/index.mjs:SandpackPreview
  - codesandbox/sandpack#dist/unstyled/index.mjs:SandpackPreview
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 03b6b52f60f7
---

# NzTableFilter

[← all components](../../README.md) · 68.0 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title NzTableFilter
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzTableFilter"]{1.000, 1.000, 0.889, 0.000, 0.000, 0.337, 0.938, 1.000, 0.800, 0.400, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 89% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 34%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 40%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: contentTemplate, customFilter, extraTemplate, filterMultiple, listOfFilter, onFilterChange. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 253224 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 37374 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 9 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Typed inputs | API Design | 67% | Every input declares its type. | Add types to every public input. Untyped: customFilter, filterMultiple. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

14 elements, nested 6 deep: 3 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-table-filter
├─ span
├─ nz-filter-trigger  when customFilter is false
│  └─ nz-icon
└─ nz-dropdown-menu   when customFilter is false
   └─ div
      ├─ ul
      │  └─ li
      │     ├─ label  when filterMultiple is false
      │     ├─ label  when filterMultiple is true
      │     └─ span   text from prop
      └─ div
         ├─ button    text from prop
         └─ button    text from prop
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-table-filter** — Rhodist could not tell what kind of element \<nz-table-filter> is.
- (~) **nz-filter-trigger** — Rhodist could not tell what kind of element \<nz-filter-trigger> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-dropdown-menu** — Rhodist could not tell what kind of element \<nz-dropdown-menu> is.
- (!) **li** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzTableFilter
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzTableFilter: [0.93, 0.50] radius: 8, color: #1a7f37
    NzPaginationSimple: [0.82, 0.65]
    NzCronExpressionPreview: [0.45, 0.51]
    SlideOver: [0.36, 0.48]
    SandpackPreview · codesandbox/sandpack-react +1 tied: [0.28, 0.10]
    NzTableSelection: [0.20, 0.49]
    NzTimePickerPanel: [0.15, 0.70]
    App: [0.11, 0.13]
    FixedWidgets: [0.08, 0.64]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.34 | 1 | [NzPaginationSimple](ng-zorro-antd-nzpaginationsimple.md) |
| 0.37 | 1 | [NzCronExpressionPreview](ng-zorro-antd-nzcronexpressionpreview.md) |
| 0.38 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.39 | 2 | [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackpreview.md), [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackpreview.md) |
| 0.40 | 1 | [NzTableSelection](ng-zorro-antd-nztableselection.md) |
| 0.40 | 1 | [NzTimePickerPanel](ng-zorro-antd-nztimepickerpanel.md) |
| 0.40 | 1 | [App](ng-zorro-antd-app.md) |
| 0.41 | 1 | [FixedWidgets](ng-zorro-antd-fixedwidgets.md) |
| 0.41 | 1 | [A11yReport](../leboncoin-spark-web/spark-a11yreport.md) |
| 0.41 | 1 | [NzPopconfirm](ng-zorro-antd-nzpopconfirm.md) |
| 0.41 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.41 | 1 | [NzCarousel](ng-zorro-antd-nzcarousel.md) |
| 0.41 | 1 | [NzPaginationItem](ng-zorro-antd-nzpaginationitem.md) |
| 0.41 | 1 | [NzUploadList](ng-zorro-antd-nzuploadlist.md) |
| 0.41 | 1 | [Popover](../tailwindlabs-headlessui/playground-vue-popover.md) |
| 0.42 | 1 | [NzTransferList](ng-zorro-antd-nztransferlist.md) |
| 0.42 | 1 | [Navigation](ng-zorro-antd-navigation.md) |
| 0.42 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.42 | 2 | [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackconsole.md), [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackconsole.md) |
| 0.42 | 1 | [CalendarFooter](ng-zorro-antd-calendarfooter.md) |
| 0.42 | 1 | [DialogTest](../sveltejs-kit/tests-dialogtest.md) |
| 0.42 | 1 | [Side](ng-zorro-antd-side.md) |
| 0.42 | 1 | [Listbox](../tailwindlabs-headlessui/playground-vue-listbox.md) |
| 0.42 | 1 | [AlertDialogTest](../sveltejs-kit/tests-alertdialogtest.md) |
| 0.42 | 1 | [TabsTest](../sveltejs-kit/tests-tabstest.md) |
| 0.42 | 2 | [AlertDialogForceMountTest](../sveltejs-kit/tests-alertdialogforcemounttest.md), [DialogForceMountTest](../sveltejs-kit/tests-dialogforcemounttest.md) |
| 0.43 | 1 | [NzCollapsePanel](ng-zorro-antd-nzcollapsepanel.md) |
| 0.43 | 1 | [NzTransfer](ng-zorro-antd-nztransfer.md) |
| 0.43 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.43 | 1 | [Radio](../ant-design-ant-design/antd-radio.md) |
| 0.43 | 1 | [Example](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-dialog-scrollable-dialog-example.md) |
| 0.43 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.43 | 1 | [NzCheckListContent](ng-zorro-antd-nzchecklistcontent.md) |
| 0.43 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.43 | 1 | [FocusTrap](../tailwindlabs-headlessui/playground-vue-focustrap.md) |
| 0.43 | 2 | [ComboboxCountries](../tailwindlabs-headlessui/playground-vue-comboboxcountries.md), [ComboboxOpenOnFocus](../tailwindlabs-headlessui/playground-vue-comboboxopenonfocus.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/table/src/addon/filter.component.ts`
- Read on 2026-12-02
- Fingerprint `03b6b52f60f7`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
