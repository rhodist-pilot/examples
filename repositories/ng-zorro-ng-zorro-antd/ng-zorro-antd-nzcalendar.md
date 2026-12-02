---
component: NG-ZORRO/ng-zorro-antd#components/calendar/calendar.component.ts:NzCalendar
name: NzCalendar
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@wenqi73"
ownerSource: codeowners
version: 22.2.1
score: 63.97
dimensions:
  accessibility: null
  api-design: 0.7947
  code-quality: 0.925
  composition: 0.75
  dependencies: 1
  documentation: 0.022
  i18n: null
  performance: 0.3298
  resilience: 0.2308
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
  - error-containment
  - import-hygiene
  - input-defaults
  - input-documentation
  - interaction-tests
  - loading-state-handling
  - null-tolerance
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/code-editor/code-editor.component.ts:NzCodeEditor
  - NG-ZORRO/ng-zorro-antd#components/slider/slider.component.ts:NzSlider
  - NG-ZORRO/ng-zorro-antd#components/select/option-item.component.ts:NzOptionItem
  - NG-ZORRO/ng-zorro-antd#components/anchor/anchor.component.ts:NzAnchor
  - NG-ZORRO/ng-zorro-antd#components/resizable/resize-handle.component.ts:NzResizeHandle
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 7cbdeb7f1959
---

# NzCalendar

[← all components](../../README.md) · 64.0 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@wenqi73](https://github.com/wenqi73) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzCalendar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzCalendar"]{1.000, 0.795, 0.022, 0.308, 0.330, 0.925, 1.000, 0.231, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 79% |
| Documentation | 0.10 | 70% | 0 of 6 | 2%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 31%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 93% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 23%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 475784 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 67028 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input documentation | Documentation | 8% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzMode, nzValue, nzDisabledDate, onNzModeChange, onNzPanelChange, onNzSelectChange, onNzValueChange, nzDateFullCell, nzMonthCell, nzMonthFullCell, nzCustomHeader, nzFullscreen. |
| Input defaults | API Design | 22% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Missing optional inputs | Resilience & Error Handling | 46% | Every optional input can be left out without breaking the component. | Add defensive access for the 7 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 5 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-calendar
├─ nz-calendar-header
└─ div
   └─ div
      └─ div
         ├─ date-table   when nzMode is 'month'
         └─ month-table  when nzMode is not 'month'
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-calendar** — Rhodist could not tell what kind of element \<nz-calendar> is.
- (~) **nz-calendar-header** — Rhodist could not tell what kind of element \<nz-calendar-header> is.
- (~) **date-table** — Rhodist could not tell what kind of element \<date-table> is.
- (~) **month-table** — Rhodist could not tell what kind of element \<month-table> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzCalendar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzCalendar: [0.93, 0.50] radius: 8, color: #1a7f37
    NzCodeEditor: [0.82, 0.43]
    NzSlider: [0.48, 0.43]
    NzOptionItem: [0.35, 0.51]
    NzAnchor: [0.33, 0.73]
    NzResizeHandle: [0.31, 0.78]
    NzSteps: [0.19, 0.90]
    NzSplitter: [0.16, 0.74]
    NzGraph: [0.08, 0.49]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.40 | 1 | [NzCodeEditor](ng-zorro-antd-nzcodeeditor.md) |
| 0.41 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.42 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.42 | 1 | [NzAnchor](ng-zorro-antd-nzanchor.md) |
| 0.42 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.42 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.42 | 1 | [NzSplitter](ng-zorro-antd-nzsplitter.md) |
| 0.43 | 1 | [NzGraph](ng-zorro-antd-nzgraph.md) |
| 0.43 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.43 | 1 | [NzGraphEdge](ng-zorro-antd-nzgraphedge.md) |
| 0.44 | 1 | [Picker](ng-zorro-antd-picker.md) |
| 0.44 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.44 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.44 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.44 | 1 | [NzStatistic](ng-zorro-antd-nzstatistic.md) |
| 0.44 | 1 | [NzCronExpression](ng-zorro-antd-nzcronexpression.md) |
| 0.44 | 1 | [NzColorPicker](ng-zorro-antd-nzcolorpicker.md) |
| 0.45 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.45 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.45 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.45 | 1 | [NzAutocomplete](ng-zorro-antd-nzautocomplete.md) |
| 0.45 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.45 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.45 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.46 | 1 | [NzPagination](ng-zorro-antd-nzpagination.md) |
| 0.46 | 1 | [NzAffix](ng-zorro-antd-nzaffix.md) |
| 0.46 | 1 | [CdkStep](../angular-components/angular-cdk-cdkstep.md) |
| 0.46 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.46 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.46 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.46 | 1 | [NzColorBlock](ng-zorro-antd-nzcolorblock.md) |
| 0.46 | 1 | [HookModal](../ant-design-ant-design/antd-hookmodal.md) |
| 0.46 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.46 | 1 | [NzColorFormat](ng-zorro-antd-nzcolorformat.md) |
| 0.46 | 1 | [NzEmpty](ng-zorro-antd-nzempty.md) |
| 0.46 | 1 | [PasswordToggleField](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefield.md) |
| 0.46 | 1 | [Popover](../leboncoin-spark-web/spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.46 | 1 | [NzSegmented](ng-zorro-antd-nzsegmented.md) |
| 0.46 | 1 | [NzFormControl](ng-zorro-antd-nzformcontrol.md) |
| 0.47 | 1 | [NzOption](ng-zorro-antd-nzoption.md) |

## Where these numbers came from

- Source: `components/calendar/calendar.component.ts`
- Read on 2026-12-02
- Fingerprint `7cbdeb7f1959`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
