---
component: NG-ZORRO/ng-zorro-antd#components/anchor/anchor.component.ts:NzAnchor
name: NzAnchor
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@cipchk"
ownerSource: codeowners
version: 22.2.1
score: 70.44
dimensions:
  accessibility: null
  api-design: 0.9114
  code-quality: 0.9167
  composition: 0.625
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.5952
  resilience: 0.4091
  security: 1
  testing: 0.5385
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - input-documentation
  - loading-state-handling
  - ssr-compatibility
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/affix/affix.component.ts:NzAffix
  - NG-ZORRO/ng-zorro-antd#components/upload/upload.component.ts:NzUpload
  - NG-ZORRO/ng-zorro-antd#components/menu/submenu.component.ts:NzSubMenu
  - NG-ZORRO/ng-zorro-antd#components/auto-complete/autocomplete.component.ts:NzAutocomplete
  - NG-ZORRO/ng-zorro-antd#components/resizable/resize-handle.component.ts:NzResizeHandle
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 0cfbff9840bb
---

# NzAnchor

[← all components](../../README.md) · 70.4 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@cipchk](https://github.com/cipchk) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzAnchor
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzAnchor"]{1.000, 0.911, 0.000, 0.538, 0.595, 0.917, 1.000, 0.409, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 91% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 54%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 41%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzAffix, nzShowInkInFixed, nzBounds, nzOffsetTop, nzTargetOffset, nzContainer, nzCurrentAnchor, nzDirection, onNzClick, onNzChange, onNzScroll. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 7 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 50% | Raw bundle is 61625 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 4 deep: 0 interactive, 2 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
nz-affix          when nzAffix is true
div               conditionally
└─ div
   ├─ div
   │  └─ div
   └─ ng-content  slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-affix** — Rhodist could not tell what kind of element \<nz-affix> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzAnchor
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzAnchor: [0.93, 0.50] radius: 8, color: #1a7f37
    NzAffix: [0.82, 0.21]
    NzUpload: [0.62, 0.10]
    NzSubMenu: [0.49, 0.65]
    NzAutocomplete: [0.37, 0.58]
    NzResizeHandle: [0.18, 0.54]
    NzSteps: [0.13, 0.75]
    NzTab: [0.11, 0.79]
    NzCheckList: [0.08, 0.49]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.34 | 1 | [NzAffix](ng-zorro-antd-nzaffix.md) |
| 0.35 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.36 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.37 | 1 | [NzAutocomplete](ng-zorro-antd-nzautocomplete.md) |
| 0.38 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.39 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.39 | 1 | [NzTab](ng-zorro-antd-nztab.md) |
| 0.39 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.39 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.40 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.40 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.41 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.41 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.41 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.41 | 1 | [NzSplitter](ng-zorro-antd-nzsplitter.md) |
| 0.41 | 1 | [NzGraph](ng-zorro-antd-nzgraph.md) |
| 0.41 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.41 | 1 | [NzCodeEditor](ng-zorro-antd-nzcodeeditor.md) |
| 0.41 | 1 | [CdkStep](../angular-components/angular-cdk-cdkstep.md) |
| 0.42 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.42 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.42 | 1 | [NzTreeNodeOption](ng-zorro-antd-nztreenodeoption.md) |
| 0.42 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.42 | 1 | [NzCalendar](ng-zorro-antd-nzcalendar.md) |
| 0.42 | 1 | [NzTreeNodeCheckbox](ng-zorro-antd-nztreenodecheckbox.md) |
| 0.42 | 1 | [ProgressTracker](../leboncoin-spark-web/spark-ui-components-progresstracker.md) |
| 0.42 | 1 | [NzSubMenuTitle](ng-zorro-antd-nzsubmenutitle.md) |
| 0.42 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.42 | 1 | [NzOption](ng-zorro-antd-nzoption.md) |
| 0.42 | 1 | [Picker](ng-zorro-antd-picker.md) |
| 0.43 | 1 | [NzFormControl](ng-zorro-antd-nzformcontrol.md) |
| 0.43 | 1 | [NzBadge](ng-zorro-antd-nzbadge.md) |
| 0.43 | 1 | [NzSliderHandle](ng-zorro-antd-nzsliderhandle.md) |
| 0.43 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.43 | 1 | [NzListItemMeta](ng-zorro-antd-nzlistitemmeta.md) |
| 0.43 | 1 | [NzGraphEdge](ng-zorro-antd-nzgraphedge.md) |
| 0.44 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.44 | 1 | [NzTextareaCount](ng-zorro-antd-nztextareacount.md) |
| 0.44 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.44 | 1 | [NzColorFormat](ng-zorro-antd-nzcolorformat.md) |

## Where these numbers came from

- Source: `components/anchor/anchor.component.ts`
- Read on 2026-12-02
- Fingerprint `0cfbff9840bb`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
