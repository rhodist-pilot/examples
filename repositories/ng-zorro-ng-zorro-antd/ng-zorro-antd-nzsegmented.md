---
component: NG-ZORRO/ng-zorro-antd#components/segmented/segmented.component.ts:NzSegmented
name: NzSegmented
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@simplejason"
ownerSource: codeowners
version: 22.2.1
score: 73.18
dimensions:
  accessibility: 0.8333
  api-design: 0.9439
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0.0357
  i18n: 0.8
  performance: 0.6738
  resilience: 0.35
  security: 1
  testing: 0.3385
  token-compliance: 1
  versioning: 1
findings: 19
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - import-hygiene
  - input-documentation
  - interaction-tests
  - light-dependencies
  - loading-state-handling
  - pluralization
  - semantic-elements
  - small-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/space/space.component.ts:NzSpace
  - NG-ZORRO/ng-zorro-antd#components/spin/spin.component.ts:NzSpin
  - NG-ZORRO/ng-zorro-antd#components/cron-expression/cron-expression.component.ts:NzCronExpression
  - NG-ZORRO/ng-zorro-antd#components/checkbox/checkbox-group.component.ts:NzCheckboxGroup
  - NG-ZORRO/ng-zorro-antd#components/avatar/avatar.component.ts:NzAvatar
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: fc50d13a1132
---

# NzSegmented

[← all components](../../README.md) · 73.2 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@simplejason](https://github.com/simplejason) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzSegmented
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzSegmented"]{0.833, 1.000, 0.944, 0.036, 0.339, 0.674, 0.938, 1.000, 0.800, 0.350, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 | 83% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 6 of 6 | 94% |
| Documentation | 0.10 | 70% | 0 of 6 | 4%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 34%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 67% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 35%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input documentation | Documentation | 13% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzBlock, nzDisabled, nzOptions, nzVertical, nzShape, nzSize, onNzValueChange. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Bundle size | Performance | 48% | The component's built code stays within the organization's budget for its category. | Raw bundle is 62478 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 10 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Dependency weight | Performance | 54% | The component delivers little code from outside its own repository. | The component delivers 86.0 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 4 deep: 0 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
nz-segmented      name "segmented control"  ·  role="radiogroup"  ·  aria-label="segmented control"
└─ div
   ├─ div         when showThumb is true
   └─ ng-content  slot: default
      └─ label    text from prop
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzSegmented
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzSegmented: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSpace: [0.82, 0.37]
    NzSpin: [0.82, 0.51]
    NzCronExpression: [0.64, 0.26]
    NzCheckboxGroup: [0.31, 0.63]
    NzAvatar: [0.23, 0.52]
    NzAutocomplete: [0.11, 0.52]
    NzCodeEditor: [0.08, 0.10]
    NzSteps: [0.08, 0.64]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.36 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.36 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.37 | 1 | [NzCronExpression](ng-zorro-antd-nzcronexpression.md) |
| 0.40 | 1 | [NzCheckboxGroup](ng-zorro-antd-nzcheckboxgroup.md) |
| 0.40 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.41 | 1 | [NzAutocomplete](ng-zorro-antd-nzautocomplete.md) |
| 0.41 | 1 | [NzCodeEditor](ng-zorro-antd-nzcodeeditor.md) |
| 0.41 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.41 | 1 | [NzCollapse](ng-zorro-antd-nzcollapse.md) |
| 0.42 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.42 | 1 | [NzSpaceCompact](ng-zorro-antd-nzspacecompact.md) |
| 0.42 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.42 | 1 | [NzCheckbox](ng-zorro-antd-nzcheckbox.md) |
| 0.42 | 1 | [NzRadio](ng-zorro-antd-nzradio.md) |
| 0.43 | 1 | [NzRadioGroup](ng-zorro-antd-nzradiogroup.md) |
| 0.43 | 1 | [NzOption](ng-zorro-antd-nzoption.md) |
| 0.43 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.43 | 1 | [ScrollingList](../leboncoin-spark-web/spark-ui-components-scrollinglist.md) |
| 0.43 | 1 | [Layout](../ant-design-ant-design/antd-layout.md) |
| 0.43 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.43 | 1 | [NzFilterTrigger](ng-zorro-antd-nzfiltertrigger.md) |
| 0.43 | 1 | [Badge](../acme-design-system/fixture-feature-react-wrapper-badge.md) |
| 0.43 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.43 | 1 | [CdkStep](../angular-components/angular-cdk-cdkstep.md) |
| 0.43 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.44 | 1 | [NzDivider](ng-zorro-antd-nzdivider.md) |
| 0.44 | 1 | [NzEmpty](ng-zorro-antd-nzempty.md) |
| 0.44 | 1 | [WaAccordionItem](../shoelace-style-webawesome/awesome-me-webawesome-waaccordionitem.md) |
| 0.44 | 1 | [NzProgress](ng-zorro-antd-nzprogress.md) |
| 0.44 | 1 | [WaTimeline](../shoelace-style-webawesome/awesome-me-webawesome-watimeline.md) |
| 0.44 | 1 | [NzStatistic](ng-zorro-antd-nzstatistic.md) |
| 0.44 | 1 | [NzTreeNodeCheckbox](ng-zorro-antd-nztreenodecheckbox.md) |
| 0.44 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.44 | 1 | [NzTreeNodeOption](ng-zorro-antd-nztreenodeoption.md) |
| 0.44 | 1 | [Combobox](../huntabyte-bits-ui/docs-combobox.md) |
| 0.44 | 1 | [WaTimelineItem](../shoelace-style-webawesome/awesome-me-webawesome-watimelineitem.md) |
| 0.44 | 1 | [SparkUIBadge](../leboncoin-spark-ios/spark-sparkuibadge.md) |
| 0.44 | 1 | [NzListItem](ng-zorro-antd-nzlistitem.md) |
| 0.44 | 1 | [ProgressTracker](../leboncoin-spark-web/spark-ui-components-progresstracker.md) |
| 0.45 | 1 | [WaDivider](../shoelace-style-webawesome/awesome-me-webawesome-wadivider.md) |

## Where these numbers came from

- Source: `components/segmented/segmented.component.ts`
- Read on 2026-12-02
- Fingerprint `fc50d13a1132`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
