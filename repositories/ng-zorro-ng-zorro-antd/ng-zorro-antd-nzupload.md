---
component: NG-ZORRO/ng-zorro-antd#components/upload/upload.component.ts:NzUpload
name: NzUpload
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@cipchk"
ownerSource: codeowners
version: 22.2.1
score: 59.86
dimensions:
  accessibility: null
  api-design: 0.6563
  code-quality: 0.916
  composition: 0.625
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.3203
  resilience: 0.2125
  security: 1
  testing: 0.6
  token-compliance: 1
  versioning: 0.3333
findings: 21
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-inputs
  - import-hygiene
  - input-defaults
  - input-documentation
  - loading-state-handling
  - pluralization
  - semver-compliance
  - small-bundle
  - small-compressed-bundle
  - ssr-compatibility
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/select/option-item.component.ts:NzOptionItem
  - NG-ZORRO/ng-zorro-antd#components/menu/submenu.component.ts:NzSubMenu
  - NG-ZORRO/ng-zorro-antd#components/anchor/anchor.component.ts:NzAnchor
  - NG-ZORRO/ng-zorro-antd#components/pagination/pagination.component.ts:NzPagination
  - NG-ZORRO/ng-zorro-antd#components/slider/slider.component.ts:NzSlider
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 6f1b2e4d2081
---

# NzUpload

[← all components](../../README.md) · 59.9 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@cipchk](https://github.com/cipchk) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzUpload
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzUpload"]{1.000, 0.656, 0.000, 0.600, 0.320, 0.916, 1.000, 0.000, 0.212, 0.625, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 66%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 60% |
| Performance | 0.05 | 60% | 2 of 5 | 32%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 92% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 21%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 32 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzId, nzType, nzLimit, nzSize, nzFileType, nzAccept, nzAction, nzDirectory, nzOpenFileDialogOnClick, nzBeforeUpload, nzCustomRequest, nzData, nzFilter, nzFileList, nzDisabled, nzHeaders, nzListType, nzMultiple, nzName, nzShowUploadList, nzShowButton, nzWithCredentials, nzRemove, nzPreview, nzPreviewFile, nzPreviewIsImage, nzDownload, nzIconRender, nzFileListRender, nzMaxCount, onNzChange, onNzFileListChange. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: slot 'default' was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 223757 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 34677 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 7 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

8 elements, nested 4 deep: 0 interactive, 4 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
nz-upload
├─ nz-upload-list  when locale is true and nzFileListRender is false
├─ ng-content      slot: default  ·  conditionally
├─ div             conditionally
│  └─ div
└─ div             when nzType is 'drag'
   └─ div
      └─ div
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-upload** — Rhodist could not tell what kind of element \<nz-upload> is.
- (~) **nz-upload-list** — Rhodist could not tell what kind of element \<nz-upload-list> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzUpload
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzUpload: [0.93, 0.50] radius: 8, color: #1a7f37
    NzOptionItem: [0.82, 0.61]
    NzSubMenu: [0.73, 0.82]
    NzAnchor: [0.57, 0.77]
    NzPagination: [0.47, 0.60]
    NzSlider: [0.23, 0.54]
    NzCheckList: [0.15, 0.71]
    NzSteps: [0.13, 0.90]
    NzTable: [0.08, 0.55]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.33 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.34 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.35 | 1 | [NzAnchor](ng-zorro-antd-nzanchor.md) |
| 0.36 | 1 | [NzPagination](ng-zorro-antd-nzpagination.md) |
| 0.39 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.39 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.39 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.40 | 1 | [NzTable](ng-zorro-antd-nztable.md) |
| 0.40 | 1 | [NzAutocomplete](ng-zorro-antd-nzautocomplete.md) |
| 0.40 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.40 | 1 | [NzList](ng-zorro-antd-nzlist.md) |
| 0.40 | 1 | [NzColorPicker](ng-zorro-antd-nzcolorpicker.md) |
| 0.41 | 1 | [NzGraph](ng-zorro-antd-nzgraph.md) |
| 0.41 | 1 | [NzSelectTopControl](ng-zorro-antd-nzselecttopcontrol.md) |
| 0.41 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.41 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.42 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.42 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.42 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.42 | 1 | [NzOptionContainer](ng-zorro-antd-nzoptioncontainer.md) |
| 0.42 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.42 | 1 | [NzListItem](ng-zorro-antd-nzlistitem.md) |
| 0.43 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.43 | 1 | [NzBadge](ng-zorro-antd-nzbadge.md) |
| 0.44 | 1 | [NzAffix](ng-zorro-antd-nzaffix.md) |
| 0.44 | 1 | [NzCronExpression](ng-zorro-antd-nzcronexpression.md) |
| 0.44 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.44 | 1 | [NzTransfer](ng-zorro-antd-nztransfer.md) |
| 0.44 | 1 | [NzOption](ng-zorro-antd-nzoption.md) |
| 0.44 | 1 | [Anchor](../ant-design-ant-design/antd-anchor.md) |
| 0.45 | 1 | [NzTypography](ng-zorro-antd-nztypography.md) |
| 0.45 | 1 | [NzSelect](ng-zorro-antd-nzselect.md) |
| 0.45 | 1 | [NzCodeEditor](ng-zorro-antd-nzcodeeditor.md) |
| 0.45 | 1 | [NzSplitter](ng-zorro-antd-nzsplitter.md) |
| 0.45 | 1 | [NzTableInnerScroll](ng-zorro-antd-nztableinnerscroll.md) |
| 0.45 | 1 | [NzCalendar](ng-zorro-antd-nzcalendar.md) |
| 0.46 | 1 | [Slider](ng-zorro-antd-slider.md) |
| 0.46 | 1 | [NzCard](ng-zorro-antd-nzcard.md) |
| 0.46 | 1 | [NzPaginationDefault](ng-zorro-antd-nzpaginationdefault.md) |
| 0.46 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |

## Where these numbers came from

- Source: `components/upload/upload.component.ts`
- Read on 2026-12-02
- Fingerprint `6f1b2e4d2081`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
