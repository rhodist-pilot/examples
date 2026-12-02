---
component: NG-ZORRO/ng-zorro-antd#components/select/select.component.ts:NzSelect
name: NzSelect
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@vthinkxie"
ownerSource: codeowners
version: 22.2.1
score: 58.71
dimensions:
  accessibility: null
  api-design: 0.7197
  code-quality: 0.674
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.2264
  resilience: 0.4
  security: 1
  testing: 0.3692
  token-compliance: 1
  versioning: 1
findings: 24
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
  - interaction-tests
  - light-dependencies
  - loading-state-handling
  - pluralization
  - simple-functions
  - small-bundle
  - small-compressed-bundle
  - small-files
  - state-coverage
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/upload/upload.component.ts:NzUpload
  - NG-ZORRO/ng-zorro-antd#components/color-picker/color-picker.component.ts:NzColorPicker
  - NG-ZORRO/ng-zorro-antd#components/pagination/pagination.component.ts:NzPagination
  - NG-ZORRO/ng-zorro-antd#components/slider/slider.component.ts:NzSlider
  - NG-ZORRO/ng-zorro-antd#components/select/option-item.component.ts:NzOptionItem
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 731cd57644c7
---

# NzSelect

[← all components](../../README.md) · 58.7 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@vthinkxie](https://github.com/vthinkxie) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzSelect
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzSelect"]{1.000, 0.720, 0.000, 0.369, 0.226, 0.674, 1.000, 0.000, 0.400, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 72% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 37%, below threshold |
| Performance | 0.05 | 60% | 1 of 5 | 23%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 7 | 67%, below threshold |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 40%, below threshold |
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
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 44 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzId, nzSize, nzStatus, nzVariant, nzOptionHeightPx, nzOptionOverflowSize, nzDropdownClassName, nzDropdownMatchSelectWidth, nzDropdownStyle, nzNotFoundContent, nzPlaceHolder, nzPlacement, nzMaxTagCount, nzDropdownRender, nzCustomTemplate, nzPrefix, nzSuffixIcon, nzClearIcon, nzRemoveIcon, nzMenuItemSelectedIcon, nzTokenSeparators, nzMaxTagPlaceholder, nzMaxMultipleCount, nzMode, nzFilterOption, compareWith, nzAllowClear, nzShowSearch, nzLoading, nzAutoFocus, nzAutoClearSearchValue, nzServerSearch, nzDisabled, nzOpen, nzSelectOnTab, nzBackdrop, nzOptions, nzShowArrow, onNzOnSearch, onNzScrollToBottom, onNzOpenChange, onNzBlur, onNzFocus, onNzOnClear. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 233773 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 35289 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| File size | Code Quality | 17% | The component is small enough to read in one sitting. | The component is 800 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Dependency weight | Performance | 28% | The component delivers little code from outside its own repository. | The component delivers 255.3 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Complexity | Code Quality | 35% | No function in the component is too complex to follow. | The most complex function scores 23 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 15 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Typed inputs | API Design | 66% | Every input declares its type. | Add types to every public input. Untyped: nzOptionHeightPx, nzOptionOverflowSize, nzDropdownMatchSelectWidth, nzMaxTagCount, nzMaxMultipleCount, nzAllowClear, nzShowSearch, nzLoading, nzAutoFocus, nzAutoClearSearchValue, nzServerSearch, nzDisabled, nzOpen, nzSelectOnTab, nzBackdrop. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/select/select.component.ts:816` | `unicorn/no-useless-spread` | error | Using a spread operator here creates a new array unnecessarily. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 3 deep: 0 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-select
├─ nz-select-top-control          onKeydown
├─ nz-select-arrow                when showArrow is true, or hasFeedback is true and status is true, or isMaxMultipleCountSet is true
│  └─ nz-form-item-feedback-icon  when hasFeedback is true and status is true
├─ nz-select-clear                when nzAllowClear is true and nzDisabled is false and listOfValue.length is true
└─ nz-option-container            conditionally  ·  onKeydown
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-select** — Rhodist could not tell what kind of element \<nz-select> is.
- (~) **nz-select-top-control** — Rhodist could not tell what kind of element \<nz-select-top-control> is.
- (~) **nz-select-arrow** — Rhodist could not tell what kind of element \<nz-select-arrow> is.
- (~) **nz-form-item-feedback-icon** — Rhodist could not tell what kind of element \<nz-form-item-feedback-icon> is.
- (~) **nz-select-clear** — Rhodist could not tell what kind of element \<nz-select-clear> is.
- (~) **nz-option-container** — Rhodist could not tell what kind of element \<nz-option-container> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzSelect
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzSelect: [0.93, 0.50] radius: 8, color: #1a7f37
    NzUpload: [0.82, 0.53]
    NzColorPicker: [0.81, 0.67]
    NzPagination: [0.78, 0.65]
    NzSlider: [0.72, 0.58]
    NzOptionItem: [0.69, 0.65]
    NzOptionContainer: [0.44, 0.68]
    NzSubMenu: [0.38, 0.90]
    NzTreeSelect: [0.08, 0.67]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.45 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.45 | 1 | [NzColorPicker](ng-zorro-antd-nzcolorpicker.md) |
| 0.45 | 1 | [NzPagination](ng-zorro-antd-nzpagination.md) |
| 0.45 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.46 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.47 | 1 | [NzOptionContainer](ng-zorro-antd-nzoptioncontainer.md) |
| 0.48 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.49 | 1 | [NzTreeSelect](ng-zorro-antd-nztreeselect.md) |
| 0.51 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.52 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.52 | 1 | [NzTimePicker](ng-zorro-antd-nztimepicker.md) |
| 0.52 | 1 | [NzTable](ng-zorro-antd-nztable.md) |
| 0.52 | 1 | [NzGraph](ng-zorro-antd-nzgraph.md) |
| 0.52 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.52 | 1 | [NzCronExpression](ng-zorro-antd-nzcronexpression.md) |
| 0.53 | 1 | [NzCodeEditor](ng-zorro-antd-nzcodeeditor.md) |
| 0.53 | 1 | [NzCalendar](ng-zorro-antd-nzcalendar.md) |
| 0.54 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.54 | 1 | [NzCheckbox](ng-zorro-antd-nzcheckbox.md) |
| 0.54 | 1 | [NzSelectTopControl](ng-zorro-antd-nzselecttopcontrol.md) |
| 0.54 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.54 | 1 | [Slider](ng-zorro-antd-slider.md) |
| 0.54 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.54 | 1 | [NzPaginationDefault](ng-zorro-antd-nzpaginationdefault.md) |
| 0.55 | 1 | [NzSplitter](ng-zorro-antd-nzsplitter.md) |
| 0.55 | 1 | [Composite](../floating-ui-floating-ui/floating-ui-react-composite.md) |
| 0.55 | 1 | [NzAnchor](ng-zorro-antd-nzanchor.md) |
| 0.55 | 1 | [NzOption](ng-zorro-antd-nzoption.md) |
| 0.55 | 1 | [NzAutocomplete](ng-zorro-antd-nzautocomplete.md) |
| 0.55 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.55 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.55 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.55 | 1 | [Select](../ant-design-ant-design/antd-select.md) |
| 0.55 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.55 | 1 | [NzRate](ng-zorro-antd-nzrate.md) |
| 0.56 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.56 | 1 | [NzInputOtp](ng-zorro-antd-nzinputotp.md) |
| 0.56 | 1 | [Actions](../ant-design-x/ant-design-x-actions.md) |
| 0.56 | 1 | [NzMention](ng-zorro-antd-nzmention.md) |
| 0.56 | 1 | [Cascader](../ant-design-ant-design/antd-cascader.md) |

## Where these numbers came from

- Source: `components/select/select.component.ts`
- Read on 2026-12-02
- Fingerprint `731cd57644c7`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
