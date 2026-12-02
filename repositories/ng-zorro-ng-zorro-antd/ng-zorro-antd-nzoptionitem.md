---
component: NG-ZORRO/ng-zorro-antd#components/select/option-item.component.ts:NzOptionItem
name: NzOptionItem
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@vthinkxie"
ownerSource: codeowners
version: 22.2.1
score: 64.43
dimensions:
  accessibility: null
  api-design: 0.6976
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.851
  resilience: 0.3714
  security: 1
  testing: 0.3692
  token-compliance: 1
  versioning: 1
findings: 19
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-inputs
  - import-hygiene
  - input-documentation
  - interaction-tests
  - loading-state-handling
  - pluralization
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/upload/upload.component.ts:NzUpload
  - NG-ZORRO/ng-zorro-antd#components/pagination/pagination.component.ts:NzPagination
  - NG-ZORRO/ng-zorro-antd#components/select/option-container.component.ts:NzOptionContainer
  - NG-ZORRO/ng-zorro-antd#components/check-list/check-list.component.ts:NzCheckList
  - NG-ZORRO/ng-zorro-antd#components/select/select-top-control.component.ts:NzSelectTopControl
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 405a9df475b6
---

# NzOptionItem

[← all components](../../README.md) · 64.4 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@vthinkxie](https://github.com/vthinkxie) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzOptionItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzOptionItem"]{1.000, 0.698, 0.000, 0.369, 0.851, 0.938, 1.000, 0.000, 0.371, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 70%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 37%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 85% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 37%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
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
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: grouped, customContent, template, templateContext, disabled, showState, title, label, value, activatedValue, listOfSelectedValue, icon, compareWith, onItemClick, onItemHover. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-option-item
├─ div
└─ div          when showState is true and selected is true
   └─ nz-icon   when icon is false
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-option-item** — Rhodist could not tell what kind of element \<nz-option-item> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzOptionItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzOptionItem: [0.93, 0.50] radius: 8, color: #1a7f37
    NzUpload: [0.82, 0.36]
    NzPagination: [0.73, 0.49]
    NzOptionContainer: [0.52, 0.53]
    NzCheckList: [0.37, 0.64]
    NzSelectTopControl: [0.23, 0.50]
    NzColorPicker: [0.22, 0.52]
    NzSlider: [0.20, 0.41]
    NzSteps: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.33 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.34 | 1 | [NzPagination](ng-zorro-antd-nzpagination.md) |
| 0.35 | 1 | [NzOptionContainer](ng-zorro-antd-nzoptioncontainer.md) |
| 0.36 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.37 | 1 | [NzSelectTopControl](ng-zorro-antd-nzselecttopcontrol.md) |
| 0.37 | 1 | [NzColorPicker](ng-zorro-antd-nzcolorpicker.md) |
| 0.37 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.38 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.39 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.39 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.40 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.40 | 1 | [NgAntdColorPreset](ng-zorro-antd-ngantdcolorpreset.md) |
| 0.40 | 1 | [NzSplitter](ng-zorro-antd-nzsplitter.md) |
| 0.40 | 1 | [NzAutocomplete](ng-zorro-antd-nzautocomplete.md) |
| 0.40 | 1 | [NzGraph](ng-zorro-antd-nzgraph.md) |
| 0.41 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.41 | 1 | [NzCronExpression](ng-zorro-antd-nzcronexpression.md) |
| 0.41 | 1 | [Slider](ng-zorro-antd-slider.md) |
| 0.41 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.42 | 1 | [NzCodeEditor](ng-zorro-antd-nzcodeeditor.md) |
| 0.42 | 1 | [NzAnchor](ng-zorro-antd-nzanchor.md) |
| 0.42 | 1 | [NzCalendar](ng-zorro-antd-nzcalendar.md) |
| 0.42 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.42 | 1 | [NzPaginationDefault](ng-zorro-antd-nzpaginationdefault.md) |
| 0.42 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.42 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.42 | 1 | [NzTableInnerDefault](ng-zorro-antd-nztableinnerdefault.md) |
| 0.42 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.43 | 1 | [NzTable](ng-zorro-antd-nztable.md) |
| 0.43 | 1 | [NzSliderHandle](ng-zorro-antd-nzsliderhandle.md) |
| 0.43 | 1 | [NgAntdColorPicker](ng-zorro-antd-ngantdcolorpicker.md) |
| 0.43 | 1 | [NzList](ng-zorro-antd-nzlist.md) |
| 0.43 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.43 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.43 | 1 | [NzOption](ng-zorro-antd-nzoption.md) |
| 0.43 | 1 | [NzGraphEdge](ng-zorro-antd-nzgraphedge.md) |
| 0.44 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.44 | 1 | [Picker](ng-zorro-antd-picker.md) |
| 0.44 | 1 | [NzStatistic](ng-zorro-antd-nzstatistic.md) |
| 0.44 | 1 | [NzListItem](ng-zorro-antd-nzlistitem.md) |

## Where these numbers came from

- Source: `components/select/option-item.component.ts`
- Read on 2026-12-02
- Fingerprint `405a9df475b6`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
