---
component: NG-ZORRO/ng-zorro-antd#components/auto-complete/autocomplete.component.ts:NzAutocomplete
name: NzAutocomplete
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@hsuanxyz"
ownerSource: codeowners
version: 22.2.1
score: 73.78
dimensions:
  accessibility: null
  api-design: 0.8102
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: 0.8
  performance: 0.8313
  resilience: 0.3111
  security: 1
  testing: 0.6
  token-compliance: 1
  versioning: 1
findings: 16
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - import-hygiene
  - input-documentation
  - loading-state-handling
  - pluralization
  - state-coverage
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/code-editor/code-editor.component.ts:NzCodeEditor
  - NG-ZORRO/ng-zorro-antd#components/cron-expression/cron-expression.component.ts:NzCronExpression
  - NG-ZORRO/ng-zorro-antd#components/affix/affix.component.ts:NzAffix
  - NG-ZORRO/ng-zorro-antd#components/space/space.component.ts:NzSpace
  - NG-ZORRO/ng-zorro-antd#components/resizable/resize-handle.component.ts:NzResizeHandle
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 153b648b917f
---

# NzAutocomplete

[← all components](../../README.md) · 73.8 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@hsuanxyz](https://github.com/hsuanxyz) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzAutocomplete
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzAutocomplete"]{1.000, 0.810, 0.000, 0.600, 0.831, 0.938, 1.000, 0.800, 0.311, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 81% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 60% |
| Performance | 0.05 | 60% | 4 of 5 | 83% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 31%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzWidth, nzOverlayClassName, nzOverlayStyle, nzDefaultActiveFirstOption, nzBackfill, nzDropdownMatchSelectWidth, compareWith, nzDataSource, onSelectionChange. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 6 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Typed inputs | API Design | 56% | Every input declares its type. | Add types to every public input. Untyped: nzOverlayClassName, nzDefaultActiveFirstOption, nzBackfill, nzDropdownMatchSelectWidth. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 3 deep: 0 interactive, 3 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div             conditionally
└─ div
   └─ div
ng-content      slot: default  ·  conditionally
nz-auto-option  text from prop  ·  conditionally
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-auto-option** — Rhodist could not tell what kind of element \<nz-auto-option> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzAutocomplete
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzAutocomplete: [0.93, 0.50] radius: 8, color: #1a7f37
    NzCodeEditor: [0.82, 0.10]
    NzCronExpression: [0.80, 0.25]
    NzAffix: [0.36, 0.22]
    NzSpace: [0.24, 0.35]
    NzResizeHandle: [0.22, 0.49]
    NzSpin: [0.15, 0.49]
    UploadTrigger: [0.09, 0.32]
    NzNotificationContainer: [0.08, 0.21]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 1 | [NzCodeEditor](ng-zorro-antd-nzcodeeditor.md) |
| 0.29 | 1 | [NzCronExpression](ng-zorro-antd-nzcronexpression.md) |
| 0.33 | 1 | [NzAffix](ng-zorro-antd-nzaffix.md) |
| 0.34 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.34 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.35 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.36 | 1 | [UploadTrigger](../tusen-ai-naive-ui/naive-ui-uploadtrigger.md) |
| 0.36 | 1 | [NzNotificationContainer](ng-zorro-antd-nznotificationcontainer.md) |
| 0.36 | 1 | [WaMarkdown](../shoelace-style-webawesome/awesome-me-webawesome-wamarkdown.md) |
| 0.36 | 1 | [GridItem](../tusen-ai-naive-ui/naive-ui-griditem.md) |
| 0.36 | 1 | [CdkStep](../angular-components/angular-cdk-cdkstep.md) |
| 0.36 | 1 | [NzOption](ng-zorro-antd-nzoption.md) |
| 0.37 | 1 | [Affix](../tusen-ai-naive-ui/naive-ui-affix.md) |
| 0.37 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.37 | 1 | [NzModalTitle](ng-zorro-antd-nzmodaltitle.md) |
| 0.37 | 1 | [NzSliderTrack](ng-zorro-antd-nzslidertrack.md) |
| 0.37 | 1 | [Timeline](../tusen-ai-naive-ui/naive-ui-timeline.md) |
| 0.37 | 1 | [Tabs](../acme-design-system/fixture-feature-vue-compound-tabs.md) |
| 0.37 | 1 | [TreeNode](../tusen-ai-naive-ui/naive-ui-treenode.md) |
| 0.37 | 1 | [NzAnchor](ng-zorro-antd-nzanchor.md) |
| 0.37 | 1 | [NzMessageContainer](ng-zorro-antd-nzmessagecontainer.md) |
| 0.38 | 1 | [Col · antd](../ant-design-ant-design/antd-col.md) |
| 0.38 | 1 | [MessageProvider](../tusen-ai-naive-ui/naive-ui-messageprovider.md) |
| 0.38 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.38 | 1 | [SparkAdaptiveUIStackView](../leboncoin-spark-ios/spark-sparkadaptiveuistackview.md) |
| 0.38 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.38 | 1 | [NzListItemMetaAvatar](ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.38 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.38 | 1 | [PasswordToggleField](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefield.md) |
| 0.38 | 1 | [Empty](../tusen-ai-naive-ui/naive-ui-src-empty-src-empty-empty.md) |
| 0.38 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.38 | 1 | [CascaderSubmenu](../tusen-ai-naive-ui/naive-ui-cascadersubmenu.md) |
| 0.38 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.38 | 1 | [WaResizeObserver](../shoelace-style-webawesome/awesome-me-webawesome-waresizeobserver.md) |
| 0.38 | 1 | [NzGraph](ng-zorro-antd-nzgraph.md) |
| 0.38 | 1 | [NzSpaceCompact](ng-zorro-antd-nzspacecompact.md) |
| 0.38 | 1 | [NzTimeline](ng-zorro-antd-nztimeline.md) |
| 0.38 | 1 | [Col · naive-ui](../tusen-ai-naive-ui/naive-ui-col.md) |
| 0.38 | 1 | [UploadFileList](../tusen-ai-naive-ui/naive-ui-uploadfilelist.md) |
| 0.38 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |

## Where these numbers came from

- Source: `components/auto-complete/autocomplete.component.ts`
- Read on 2026-12-02
- Fingerprint `153b648b917f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
