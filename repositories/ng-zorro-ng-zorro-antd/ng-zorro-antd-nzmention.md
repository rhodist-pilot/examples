---
component: NG-ZORRO/ng-zorro-antd#components/mention/mention.component.ts:NzMention
name: NzMention
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@hsuanxyz"
ownerSource: codeowners
version: 22.2.1
score: 67.52
dimensions:
  accessibility: 0.7143
  api-design: 0.8987
  code-quality: 0.8619
  composition: 0.625
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.3206
  resilience: 0.6
  security: 1
  testing: 0.6
  token-compliance: 1
  versioning: 1
findings: 21
failing:
  - accessibility-tests
  - button-name
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - focus-management
  - import-hygiene
  - input-documentation
  - light-dependencies
  - loading-state-handling
  - pluralization
  - small-bundle
  - small-compressed-bundle
  - small-files
  - ssr-compatibility
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/upload/upload.component.ts:NzUpload
  - NG-ZORRO/ng-zorro-antd#components/carousel/carousel.component.ts:NzCarousel
  - NG-ZORRO/ng-zorro-antd#components/transfer/transfer.component.ts:NzTransfer
  - NG-ZORRO/ng-zorro-antd#components/page-header/page-header.component.ts:NzPageHeader
  - NG-ZORRO/ng-zorro-antd#components/select/select-top-control.component.ts:NzSelectTopControl
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 7d00f73114d5
---

# NzMention

[← all components](../../README.md) · 67.5 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@hsuanxyz](https://github.com/hsuanxyz) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzMention
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzMention"]{0.714, 1.000, 0.899, 0.000, 0.600, 0.321, 0.862, 1.000, 0.000, 0.600, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 7 | 71%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 90% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 60% |
| Performance | 0.05 | 60% | 1 of 5 | 32%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 7 | 86% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 2 of 4 | 60% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Button names | Accessibility | 0% | Every button has a name assistive technology can announce. | Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Focus management | Accessibility | 0% | A component that shows and hides content moves focus into it when it opens, keeps focus inside while it is open, and returns focus when it closes. | Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzValueWith, nzPrefix, nzLoading, nzNotFoundContent, nzPlacement, nzSuggestions, nzStatus, nzVariant, nzAllowClear, nzClearIcon, onNzOnSelect, onNzOnSearchChange, onNzOnClear. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 147803 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Compressed bundle size | Performance | 27% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 25200 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Dependency weight | Performance | 35% | The component delivers little code from outside its own repository. | The component delivers 181.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 13 deep import(s) with imports from package entry points, which survive internal restructuring. |
| File size | Code Quality | 70% | The component is small enough to read in one sitting. | The component is 483 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

14 elements, nested 6 deep: 2 interactive, 7 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
nz-mention
├─ ng-content                  slot: default
├─ div                         conditionally
│  └─ ul                       role="menu"
│     ├─ li                    role="menuitem"
│     └─ li                    when filteredSuggestions is empty
│        ├─ span               when nzLoading is true
│        │  └─ nz-icon
│        └─ span               when nzLoading is false
│           └─ nz-embed-empty
├─ nz-form-item-feedback-icon  when hasFeedback is true and status is true
└─ span                        when nzAllowClear is true and hasValue is true
   └─ button
      └─ nz-icon               conditionally
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-mention** — Rhodist could not tell what kind of element \<nz-mention> is.
- (!) **li** — Interactive, with no accessible name.
- (!) **li** — Responds to pointer input but not to the keyboard.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-embed-empty** — Rhodist could not tell what kind of element \<nz-embed-empty> is.
- (~) **nz-form-item-feedback-icon** — Rhodist could not tell what kind of element \<nz-form-item-feedback-icon> is.
- (!) **button** — Interactive, with no accessible name.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzMention
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzMention: [0.93, 0.50] radius: 8, color: #1a7f37
    NzUpload: [0.82, 0.10]
    NzCarousel: [0.78, 0.85]
    NzTransfer: [0.45, 0.79]
    NzPageHeader: [0.39, 0.60]
    NzSelectTopControl: [0.23, 0.34]
    NzColorPicker: [0.17, 0.37]
    NzSubMenu: [0.11, 0.82]
    NzOptionItem: [0.08, 0.34]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.47 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.47 | 1 | [NzCarousel](ng-zorro-antd-nzcarousel.md) |
| 0.49 | 1 | [NzTransfer](ng-zorro-antd-nztransfer.md) |
| 0.49 | 1 | [NzPageHeader](ng-zorro-antd-nzpageheader.md) |
| 0.49 | 1 | [NzSelectTopControl](ng-zorro-antd-nzselecttopcontrol.md) |
| 0.50 | 1 | [NzColorPicker](ng-zorro-antd-nzcolorpicker.md) |
| 0.50 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.50 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.51 | 1 | [NzCascader](ng-zorro-antd-nzcascader.md) |
| 0.51 | 1 | [NzOptionContainer](ng-zorro-antd-nzoptioncontainer.md) |
| 0.51 | 1 | [NzDrawer](ng-zorro-antd-nzdrawer.md) |
| 0.51 | 1 | [NzCard](ng-zorro-antd-nzcard.md) |
| 0.52 | 1 | [NzTableFilter](ng-zorro-antd-nztablefilter.md) |
| 0.52 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.52 | 1 | [NzList](ng-zorro-antd-nzlist.md) |
| 0.52 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.53 | 1 | [NzGraph](ng-zorro-antd-nzgraph.md) |
| 0.53 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.54 | 1 | [NzEmpty](ng-zorro-antd-nzempty.md) |
| 0.54 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.54 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.54 | 1 | [NzCheckListContent](ng-zorro-antd-nzchecklistcontent.md) |
| 0.54 | 1 | [NzPagination](ng-zorro-antd-nzpagination.md) |
| 0.54 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.55 | 1 | [NzCollapsePanel](ng-zorro-antd-nzcollapsepanel.md) |
| 0.55 | 1 | [NzSegmented](ng-zorro-antd-nzsegmented.md) |
| 0.55 | 1 | [NzAlert](ng-zorro-antd-nzalert.md) |
| 0.55 | 1 | [NzFloatButton](ng-zorro-antd-nzfloatbutton.md) |
| 0.55 | 1 | [NzTransferList](ng-zorro-antd-nztransferlist.md) |
| 0.55 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.55 | 1 | [NzInputWrapper](ng-zorro-antd-nzinputwrapper.md) |
| 0.55 | 1 | [NzTreeSelect](ng-zorro-antd-nztreeselect.md) |
| 0.55 | 1 | [NzTableSelection](ng-zorro-antd-nztableselection.md) |
| 0.55 | 1 | [NzAnchor](ng-zorro-antd-nzanchor.md) |
| 0.55 | 1 | [NzListItem](ng-zorro-antd-nzlistitem.md) |
| 0.55 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.55 | 1 | [NzTabNavOperation](ng-zorro-antd-nztabnavoperation.md) |
| 0.55 | 1 | [NzTypography](ng-zorro-antd-nztypography.md) |
| 0.55 | 1 | [NzTable](ng-zorro-antd-nztable.md) |
| 0.55 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |

## Where these numbers came from

- Source: `components/mention/mention.component.ts`
- Read on 2026-12-02
- Fingerprint `7d00f73114d5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
