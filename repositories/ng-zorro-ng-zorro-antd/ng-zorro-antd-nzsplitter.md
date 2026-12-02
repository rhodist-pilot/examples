---
component: NG-ZORRO/ng-zorro-antd#components/splitter/splitter.component.ts:NzSplitter
name: NzSplitter
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@laffery"
ownerSource: codeowners
version: 22.2.1
score: 71.24
dimensions:
  accessibility: 1
  api-design: 1
  code-quality: 0.7939
  composition: 0.375
  dependencies: 1
  documentation: 0.0571
  i18n: 0
  performance: 0.5952
  resilience: 0.4
  security: 1
  testing: 0.5385
  token-compliance: 1
  versioning: 1
findings: 18
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - import-hygiene
  - input-documentation
  - loading-state-handling
  - pluralization
  - simple-functions
  - ssr-compatibility
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/resizable/resize-handle.component.ts:NzResizeHandle
  - NG-ZORRO/ng-zorro-antd#components/graph/graph.component.ts:NzGraph
  - NG-ZORRO/ng-zorro-antd#components/color-picker/src/components/picker.component.ts:Picker
  - angular/components#fesm2022/stepper.mjs:CdkStep
  - ant-design/ant-design#components/modal/useModal/HookModal.tsx:HookModal
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 4f62baece279
---

# NzSplitter

[← all components](../../README.md) · 71.2 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@laffery](https://github.com/laffery) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzSplitter
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzSplitter"]{1.000, 1.000, 1.000, 0.057, 0.538, 0.595, 0.794, 1.000, 0.000, 0.400, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 100% |
| Documentation | 0.10 | 70% | 0 of 6 | 6%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 54%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 79% |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 40%, below threshold |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input documentation | Documentation | 20% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzLazy, onNzResizeStart, onNzResize, onNzResizeEnd. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 8 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Complexity | Code Quality | 65% | No function in the component is too complex to follow. | The most complex function scores 17 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 16% | Raw bundle is 82522 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 2 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-splitter
├─ div
├─ div       when $last is false
└─ div       when movingIndex is provided  ·  aria-hidden=""
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-splitter** — Rhodist could not tell what kind of element \<nz-splitter> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzSplitter
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzSplitter: [0.93, 0.50] radius: 8, color: #1a7f37
    NzResizeHandle: [0.82, 0.51]
    NzGraph: [0.61, 0.33]
    Picker: [0.37, 0.36]
    CdkStep: [0.30, 0.10]
    HookModal: [0.15, 0.25]
    NzAutocomplete: [0.13, 0.53]
    PasswordToggleField: [0.12, 0.40]
    NzColorBlock: [0.08, 0.57]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.35 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.36 | 1 | [NzGraph](ng-zorro-antd-nzgraph.md) |
| 0.38 | 1 | [Picker](ng-zorro-antd-picker.md) |
| 0.38 | 1 | [CdkStep](../angular-components/angular-cdk-cdkstep.md) |
| 0.39 | 1 | [HookModal](../ant-design-ant-design/antd-hookmodal.md) |
| 0.39 | 1 | [NzAutocomplete](ng-zorro-antd-nzautocomplete.md) |
| 0.39 | 1 | [PasswordToggleField](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefield.md) |
| 0.39 | 1 | [NzColorBlock](ng-zorro-antd-nzcolorblock.md) |
| 0.39 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.40 | 1 | [NzCodeEditor](ng-zorro-antd-nzcodeeditor.md) |
| 0.40 | 1 | [NzCountdown](ng-zorro-antd-nzcountdown.md) |
| 0.40 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.40 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.40 | 1 | [Collapsible](../radix-ui-primitives/radix-ui-react-collapsible-collapsible.md) |
| 0.40 | 1 | [Popover](../leboncoin-spark-web/spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.40 | 1 | [NzTreeView](ng-zorro-antd-components-tree-view-tree-view-nztreeview.md) |
| 0.40 | 1 | [StatisticTimer](../ant-design-ant-design/antd-statistictimer.md) |
| 0.40 | 1 | [NzTreeNodeCheckbox](ng-zorro-antd-nztreenodecheckbox.md) |
| 0.40 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.40 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.40 | 1 | [Pagination](../leboncoin-spark-web/spark-ui-components-pagination.md) |
| 0.40 | 1 | [NzPagination](ng-zorro-antd-nzpagination.md) |
| 0.41 | 1 | [NgAntdColorPreset](ng-zorro-antd-ngantdcolorpreset.md) |
| 0.41 | 1 | [NzAnchor](ng-zorro-antd-nzanchor.md) |
| 0.41 | 1 | [NzLayout](ng-zorro-antd-nzlayout.md) |
| 0.41 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.41 | 1 | [Transition](../tailwindlabs-headlessui/headlessui-react-transition.md) |
| 0.41 | 1 | [Accordion](../radix-ui-primitives/radix-ui-react-accordion-accordion.md) |
| 0.41 | 1 | [ProgressTracker](../leboncoin-spark-web/spark-ui-components-progresstracker.md) |
| 0.41 | 1 | [NzGraphEdge](ng-zorro-antd-nzgraphedge.md) |
| 0.41 | 1 | [RadioGroupItem](../radix-ui-primitives/radix-ui-react-radio-group-radiogroupitem.md) |
| 0.41 | 1 | [RootCmp](../angular-angular/angular-router-rootcmp.md) |
| 0.41 | 1 | [FormField](../radix-ui-primitives/radix-ui-react-form-formfield.md) |
| 0.41 | 1 | [Card](../leboncoin-spark-web/spark-ui-components-card.md) |
| 0.41 | 1 | [NzAffix](ng-zorro-antd-nzaffix.md) |
| 0.41 | 1 | [ResizableTableContainer](../leboncoin-spark-web/spark-ui-components-resizabletablecontainer.md) |
| 0.41 | 1 | [Menu](../tailwindlabs-headlessui/headlessui-react-menu.md) |
| 0.41 | 1 | [Tabs](../radix-ui-primitives/radix-ui-react-tabs-tabs.md) |
| 0.41 | 1 | [Progress](../leboncoin-spark-web/spark-ui-components-progress.md) |
| 0.41 | 1 | [Body](../tusen-ai-naive-ui/naive-ui-body.md) |

## Where these numbers came from

- Source: `components/splitter/splitter.component.ts`
- Read on 2026-12-02
- Fingerprint `4f62baece279`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
