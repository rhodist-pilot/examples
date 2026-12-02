---
component: NG-ZORRO/ng-zorro-antd#components/modal/modal.component.ts:NzModal
name: NzModal
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@hsuanxyz"
ownerSource: codeowners
version: 22.2.1
score: 70.24
dimensions:
  accessibility: null
  api-design: 0.7734
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.2158
  resilience: 0.3195
  security: 1
  testing: 0.7692
  token-compliance: 1
  versioning: 1
findings: 18
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - few-inputs
  - import-hygiene
  - input-defaults
  - input-documentation
  - light-dependencies
  - loading-state-handling
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - ant-design/ant-design#components/select/index.tsx:Select
  - NG-ZORRO/ng-zorro-antd#components/steps/steps.component.ts:NzSteps
  - NG-ZORRO/ng-zorro-antd#components/tree-view/tree.ts:NzTreeView
  - NG-ZORRO/ng-zorro-antd#components/float-button/float-button-top.component.ts:NzFloatButtonTop
  - ant-design/ant-design#components/tree-select/index.tsx:TreeSelect
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 8c39f29d4a03
---

# NzModal

[← all components](../../README.md) · 70.2 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@hsuanxyz](https://github.com/hsuanxyz) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzModal
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzModal"]{1.000, 0.773, 0.000, 0.769, 0.216, 0.938, 1.000, 0.320, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 77% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 1 of 5 | 22%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 32%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 36 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzMask, nzMaskClosable, nzCloseOnNavigation, nzVisible, nzClosable, nzOkLoading, nzOkDisabled, nzCancelDisabled, nzCancelLoading, nzKeyboard, nzNoAnimation, nzCentered, nzDraggable, nzContent, nzFooter, nzZIndex, nzWidth, nzWrapClassName, nzClassName, nzStyle, nzTitle, nzCloseIcon, nzMaskStyle, nzBodyStyle, nzOkText, nzCancelText, nzOkType, nzOkDanger, nzIconType, nzModalType, nzAutofocus, onNzOnOk, onNzOnCancel, onNzAfterOpen, onNzAfterClose, onNzVisibleChange. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 204746 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 31461 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Dependency weight | Performance | 21% | The component delivers little code from outside its own repository. | The component delivers 371.4 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input defaults | API Design | 58% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

No elements. Rhodist read the component, and it renders nothing itself, like a provider or a component that only adds behavior.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzModal
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzModal: [0.93, 0.50] radius: 8, color: #1a7f37
    Select: [0.82, 0.60]
    NzSteps: [0.46, 0.63]
    NzTreeView: [0.27, 0.59]
    NzFloatButtonTop: [0.25, 0.42]
    TreeSelect: [0.24, 0.57]
    NzSlider: [0.14, 0.34]
    Collapse: [0.10, 0.62]
    Chip: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.45 | 1 | [Select](../ant-design-ant-design/antd-select.md) |
| 0.47 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.48 | 1 | [NzTreeView](ng-zorro-antd-components-tree-view-tree-nztreeview.md) |
| 0.48 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.48 | 1 | [TreeSelect](../ant-design-ant-design/antd-treeselect.md) |
| 0.49 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.49 | 1 | [Collapse](../ant-design-ant-design/antd-collapse.md) |
| 0.49 | 1 | [Chip](../leboncoin-spark-android/spark-chip.md) |
| 0.50 | 1 | [NzPagination](ng-zorro-antd-nzpagination.md) |
| 0.50 | 1 | [FileUploadButton](../leboncoin-spark-android/spark-fileuploadbutton.md) |
| 0.50 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.50 | 1 | [Form](../ant-design-ant-design/antd-form.md) |
| 0.50 | 1 | [ChipSelectable](../leboncoin-spark-android/spark-chipselectable.md) |
| 0.50 | 1 | [FileUploadSingleButton](../leboncoin-spark-android/spark-fileuploadsinglebutton.md) |
| 0.50 | 1 | [WaPagination](../shoelace-style-webawesome/awesome-me-webawesome-wapagination.md) |
| 0.50 | 1 | [NzWatermark](ng-zorro-antd-nzwatermark.md) |
| 0.51 | 1 | [NzOption](ng-zorro-antd-nzoption.md) |
| 0.51 | 1 | [NzBadge](ng-zorro-antd-nzbadge.md) |
| 0.51 | 1 | [ProgressTracker](../leboncoin-spark-android/spark-progresstracker.md) |
| 0.51 | 1 | [NzImageView](ng-zorro-antd-nzimageview.md) |
| 0.51 | 1 | [Segmented](../ant-design-ant-design/antd-segmented.md) |
| 0.51 | 1 | [ComponentItem](../leboncoin-spark-android/spark-catalog-componentitem.md) |
| 0.51 | 1 | [TransitionChild](../tailwindlabs-headlessui/headlessui-vue-transitionchild.md) |
| 0.52 | 1 | [CdkStep](../angular-components/angular-cdk-cdkstep.md) |
| 0.52 | 1 | [ConfiguredRebrandedButton](../leboncoin-spark-android/spark-catalog-configuredrebrandedbutton.md) |
| 0.52 | 1 | [WaFormatNumber](../shoelace-style-webawesome/awesome-me-webawesome-waformatnumber.md) |
| 0.52 | 1 | [Highlight](../tusen-ai-naive-ui/naive-ui-highlight.md) |
| 0.52 | 1 | [Button](../leboncoin-spark-android/spark-com-adevinta-spark-components-fileupload-fileupload-49784061-button.md) |
| 0.52 | 1 | [WebAwesomeElement](../shoelace-style-webawesome/awesome-me-webawesome-webawesomeelement.md) |
| 0.52 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.52 | 1 | [Skeleton](../ant-design-ant-design/antd-skeleton.md) |
| 0.52 | 1 | [NumberAnimation](../tusen-ai-naive-ui/naive-ui-numberanimation.md) |
| 0.52 | 1 | [WaCounter](../shoelace-style-webawesome/awesome-me-webawesome-wacounter.md) |
| 0.52 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.52 | 1 | [Cascader](../ant-design-ant-design/antd-cascader.md) |
| 0.52 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.52 | 1 | [Anchor](../ant-design-ant-design/antd-anchor.md) |
| 0.52 | 1 | [Base](../ant-design-ant-design/antd-base.md) |
| 0.53 | 1 | [StepperForm](../leboncoin-spark-android/spark-stepperform.md) |
| 0.53 | 1 | [ProgressTrackerColumn](../leboncoin-spark-android/spark-progresstrackercolumn.md) |

## Where these numbers came from

- Source: `components/modal/modal.component.ts`
- Read on 2026-12-02
- Fingerprint `8c39f29d4a03`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
