---
component: NG-ZORRO/ng-zorro-antd#components/float-button/float-button-top.component.ts:NzFloatButtonTop
name: NzFloatButtonTop
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@OriginRing"
ownerSource: codeowners
version: 22.2.1
score: 66.04
dimensions:
  accessibility: null
  api-design: 0.9667
  code-quality: 0.9375
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.4962
  resilience: 0.4546
  security: 1
  testing: 0.3077
  token-compliance: 1
  versioning: 1
findings: 18
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - input-documentation
  - interaction-tests
  - loading-state-handling
  - small-bundle
  - small-compressed-bundle
  - ssr-compatibility
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/layout/sider-trigger.component.ts:NzSiderTrigger
  - NG-ZORRO/ng-zorro-antd#components/color-picker/color-block.component.ts:NzColorBlock
  - NG-ZORRO/ng-zorro-antd#components/slider/handle.component.ts:NzSliderHandle
  - NG-ZORRO/ng-zorro-antd#components/tree/tree-drop-indicator.component.ts:NzTreeDropIndicator
  - NG-ZORRO/ng-zorro-antd#components/layout/sider.component.ts:NzSider
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: f6cb25452231
---

# NzFloatButtonTop

[← all components](../../README.md) · 66.0 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@OriginRing](https://github.com/OriginRing) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzFloatButtonTop
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzFloatButtonTop"]{1.000, 0.967, 0.000, 0.308, 0.496, 0.938, 1.000, 0.455, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 97% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 31%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 45%, below threshold |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzVisibilityHeight, nzHref, nzType, nzShape, nzIcon, nzDescription, nzTemplate, nzTarget, nzDuration, nzBadge, onNzOnClick. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 119955 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 9 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Compressed bundle size | Performance | 56% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 19238 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-float-button-top
└─ nz-float-button   when visible is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-float-button-top** — Rhodist could not tell what kind of element \<nz-float-button-top> is.
- (~) **nz-float-button** — Rhodist could not tell what kind of element \<nz-float-button> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzFloatButtonTop
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzFloatButtonTop: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSiderTrigger: [0.82, 0.87]
    NzColorBlock: [0.51, 0.85]
    NzSliderHandle: [0.42, 0.62]
    NzTreeDropIndicator: [0.25, 0.90]
    NzSider: [0.16, 0.51]
    NzRadioGroup: [0.16, 0.81]
    NzCascaderOption: [0.09, 0.85]
    NotificationProvider: [0.08, 0.40]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.28 | 1 | [NzColorBlock](ng-zorro-antd-nzcolorblock.md) |
| 0.29 | 1 | [NzSliderHandle](ng-zorro-antd-nzsliderhandle.md) |
| 0.30 | 1 | [NzTreeDropIndicator](ng-zorro-antd-nztreedropindicator.md) |
| 0.31 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.31 | 1 | [NzRadioGroup](ng-zorro-antd-nzradiogroup.md) |
| 0.31 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.31 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.32 | 1 | [NzTextareaCount](ng-zorro-antd-nztextareacount.md) |
| 0.32 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.32 | 1 | [NzTableTitleFooter](ng-zorro-antd-nztabletitlefooter.md) |
| 0.32 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.32 | 1 | [Badge](../leboncoin-spark-android/spark-badge.md) |
| 0.32 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.32 | 1 | [Time](../tusen-ai-naive-ui/naive-ui-time.md) |
| 0.33 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.33 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.33 | 1 | [UploadProgress](../tusen-ai-naive-ui/naive-ui-uploadprogress.md) |
| 0.33 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.33 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.33 | 1 | [TabPanel](../tailwindlabs-headlessui/headlessui-vue-tabpanel.md) |
| 0.33 | 1 | [NzOptionItemGroup](ng-zorro-antd-nzoptionitemgroup.md) |
| 0.33 | 2 | [NzTabAddButton](ng-zorro-antd-nztabaddbutton.md), [NzTabCloseButton](ng-zorro-antd-nztabclosebutton.md) |
| 0.33 | 1 | [Illustration](../leboncoin-spark-android/spark-illustration.md) |
| 0.33 | 1 | [InfiniteScroll](../tusen-ai-naive-ui/naive-ui-infinitescroll.md) |
| 0.33 | 2 | [RouterView · vue-router](../vuejs-router/vue-router-routerview.md), [RouterView · vue-router](../vuejs-router/vue-router-routerview.md) |
| 0.33 | 1 | [Skeleton.Rectangle](../leboncoin-spark-web/spark-ui-components-skeleton-rectangle.md) |
| 0.34 | 1 | [NzFormItemFeedbackIcon](ng-zorro-antd-nzformitemfeedbackicon.md) |
| 0.34 | 1 | [Skeleton](../tusen-ai-naive-ui/naive-ui-skeleton.md) |
| 0.34 | 1 | [MotionWrapper](../tusen-ai-naive-ui/naive-ui-motionwrapper.md) |
| 0.34 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.34 | 1 | [NotificationEnvironment](../tusen-ai-naive-ui/naive-ui-notificationenvironment.md) |
| 0.34 | 1 | [RootCmp](../angular-angular/angular-router-rootcmp.md) |
| 0.34 | 1 | [DropdownGroup](../tusen-ai-naive-ui/naive-ui-dropdowngroup.md) |
| 0.34 | 1 | [NzTabBody](ng-zorro-antd-nztabbody.md) |
| 0.34 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.34 | 1 | [NScrollbar](../tusen-ai-naive-ui/naive-ui-nscrollbar.md) |
| 0.34 | 1 | [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/float-button/float-button-top.component.ts`
- Read on 2026-12-02
- Fingerprint `f6cb25452231`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
