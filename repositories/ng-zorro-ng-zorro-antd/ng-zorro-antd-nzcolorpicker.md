---
component: NG-ZORRO/ng-zorro-antd#components/color-picker/color-picker.component.ts:NzColorPicker
name: NzColorPicker
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@OriginRing"
ownerSource: codeowners
version: 22.2.1
score: 65.12
dimensions:
  accessibility: 0.3333
  api-design: 0.9
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0.8
  performance: 0.2949
  resilience: 0.4
  security: 1
  testing: 0.6
  token-compliance: 1
  versioning: 1
findings: 21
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
  - keyboard-operability
  - loading-state-handling
  - pluralization
  - semantic-elements
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/select/option-item.component.ts:NzOptionItem
  - NG-ZORRO/ng-zorro-antd#components/slider/slider.component.ts:NzSlider
  - NG-ZORRO/ng-zorro-antd#components/check-list/check-list.component.ts:NzCheckList
  - NG-ZORRO/ng-zorro-antd#components/upload/upload.component.ts:NzUpload
  - NG-ZORRO/ng-zorro-antd#components/pagination/pagination.component.ts:NzPagination
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 1482f41cc440
---

# NzColorPicker

[← all components](../../README.md) · 65.1 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@OriginRing](https://github.com/OriginRing) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzColorPicker
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzColorPicker"]{0.333, 1.000, 0.900, 0.000, 0.600, 0.295, 0.938, 1.000, 0.800, 0.400, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 3 | 33%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 90% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 60% |
| Performance | 0.05 | 60% | 2 of 5 | 29%, below threshold |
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
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzFormat, nzValue, nzSize, nzDefaultValue, nzTrigger, nzTitle, nzFlipFlop, nzShowText, nzOpen, nzAllowClear, nzDisabled, nzDisabledAlpha, nzPresets, onNzOnChange, onNzOnFormatChange, onNzOnClear, onNzOnOpenChange. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 419341 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 60495 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input count | API Design | 30% | The component takes few enough inputs to be understood at a glance. | The component takes 17 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

9 elements, nested 3 deep: 1 interactive, 6 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-color-picker
├─ div
│  ├─ nz-color-block     when nzFlipFlop is false
│  └─ div                text from prop  ·  when nzShowText is true and showText is true and nzFlipFlop is false
├─ ng-antd-color-picker  conditionally
├─ div                   when nzTitle is true or nzAllowClear is true
│  ├─ div
│  └─ div                when nzAllowClear is true
└─ nz-color-format       conditionally
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-color-picker** — Rhodist could not tell what kind of element \<nz-color-picker> is.
- (~) **nz-color-block** — Rhodist could not tell what kind of element \<nz-color-block> is.
- (~) **ng-antd-color-picker** — Rhodist could not tell what kind of element \<ng-antd-color-picker> is.
- (!) **div** — Interactive, with no accessible name.
- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **div** — \<div> is made interactive but has no role. A built-in element such as a button tells assistive technology what it is without one.
- (~) **nz-color-format** — Rhodist could not tell what kind of element \<nz-color-format> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzColorPicker
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzColorPicker: [0.93, 0.50] radius: 8, color: #1a7f37
    NzOptionItem: [0.82, 0.45]
    NzSlider: [0.78, 0.23]
    NzCheckList: [0.48, 0.79]
    NzUpload: [0.46, 0.10]
    NzPagination: [0.32, 0.43]
    NgAntdColorPicker: [0.13, 0.81]
    Slider: [0.13, 0.18]
    NzCronExpression: [0.08, 0.59]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.37 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.38 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.40 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.40 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.42 | 1 | [NzPagination](ng-zorro-antd-nzpagination.md) |
| 0.44 | 1 | [NgAntdColorPicker](ng-zorro-antd-ngantdcolorpicker.md) |
| 0.44 | 1 | [Slider](ng-zorro-antd-slider.md) |
| 0.44 | 1 | [NzCronExpression](ng-zorro-antd-nzcronexpression.md) |
| 0.44 | 1 | [NzCalendar](ng-zorro-antd-nzcalendar.md) |
| 0.45 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.45 | 1 | [NzColorFormat](ng-zorro-antd-nzcolorformat.md) |
| 0.45 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.45 | 1 | [NzSelect](ng-zorro-antd-nzselect.md) |
| 0.45 | 1 | [NzTable](ng-zorro-antd-nztable.md) |
| 0.45 | 1 | [NzOptionContainer](ng-zorro-antd-nzoptioncontainer.md) |
| 0.45 | 1 | [NzSplitter](ng-zorro-antd-nzsplitter.md) |
| 0.46 | 1 | [NzCodeEditor](ng-zorro-antd-nzcodeeditor.md) |
| 0.46 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.46 | 1 | [NzGraph](ng-zorro-antd-nzgraph.md) |
| 0.46 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.46 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.46 | 1 | [Picker](ng-zorro-antd-picker.md) |
| 0.46 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.46 | 1 | [NzAnchor](ng-zorro-antd-nzanchor.md) |
| 0.46 | 1 | [NzSelectTopControl](ng-zorro-antd-nzselecttopcontrol.md) |
| 0.47 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.47 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.47 | 1 | [NzAutocomplete](ng-zorro-antd-nzautocomplete.md) |
| 0.47 | 1 | [NzTransfer](ng-zorro-antd-nztransfer.md) |
| 0.48 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.48 | 1 | [NzCarousel](ng-zorro-antd-nzcarousel.md) |
| 0.48 | 1 | [NzRate](ng-zorro-antd-nzrate.md) |
| 0.48 | 1 | [NzSegmented](ng-zorro-antd-nzsegmented.md) |
| 0.48 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.48 | 1 | [NzPaginationDefault](ng-zorro-antd-nzpaginationdefault.md) |
| 0.49 | 1 | [NzCalendarHeader](ng-zorro-antd-nzcalendarheader.md) |
| 0.49 | 1 | [NzList](ng-zorro-antd-nzlist.md) |
| 0.49 | 1 | [NzDrawer](ng-zorro-antd-nzdrawer.md) |
| 0.49 | 1 | [NzListItem](ng-zorro-antd-nzlistitem.md) |
| 0.49 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |

## Where these numbers came from

- Source: `components/color-picker/color-picker.component.ts`
- Read on 2026-12-02
- Fingerprint `1482f41cc440`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
