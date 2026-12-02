---
component: NG-ZORRO/ng-zorro-antd#components/resizable/resize-handle.component.ts:NzResizeHandle
name: NzResizeHandle
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@hsuanxyz"
ownerSource: codeowners
version: 22.2.1
score: 73.36
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.8712
  resilience: 0.5
  security: 1
  testing: 0.3385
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
  - interaction-tests
  - loading-state-handling
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/layout/layout.component.ts:NzLayout
  - NG-ZORRO/ng-zorro-antd#components/graph/graph-node.component.ts:NzGraphNode
  - angular/components#fesm2022/stepper.mjs:CdkStep
  - NG-ZORRO/ng-zorro-antd#components/list/list-item-cell.ts:NzListItemExtra
  - NG-ZORRO/ng-zorro-antd#components/space/space-compact.component.ts:NzSpaceCompact
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 15283006bcfc
---

# NzResizeHandle

[← all components](../../README.md) · 73.4 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@hsuanxyz](https://github.com/hsuanxyz) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzResizeHandle
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzResizeHandle"]{1.000, 1.000, 0.000, 0.339, 0.871, 0.938, 1.000, 0.500, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 100% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 34%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 87% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzDirection, nzCursorType, onNzMouseDown. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
nz-resize-handle
└─ ng-content     slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-resize-handle** — Rhodist could not tell what kind of element \<nz-resize-handle> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzResizeHandle
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzResizeHandle: [0.93, 0.50] radius: 8, color: #1a7f37
    NzLayout: [0.82, 0.49]
    NzGraphNode: [0.66, 0.42]
    CdkStep: [0.58, 0.10]
    NzListItemExtra: [0.51, 0.48]
    NzSpaceCompact: [0.41, 0.58]
    NzRadioGroup: [0.22, 0.49]
    NzOption: [0.15, 0.48]
    NzFormItem: [0.08, 0.43]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [NzLayout](ng-zorro-antd-nzlayout.md) |
| 0.24 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.24 | 1 | [CdkStep](../angular-components/angular-cdk-cdkstep.md) |
| 0.25 | 1 | [NzListItemExtra](ng-zorro-antd-nzlistitemextra.md) |
| 0.25 | 1 | [NzSpaceCompact](ng-zorro-antd-nzspacecompact.md) |
| 0.26 | 1 | [NzRadioGroup](ng-zorro-antd-nzradiogroup.md) |
| 0.26 | 1 | [NzOption](ng-zorro-antd-nzoption.md) |
| 0.27 | 1 | [NzFormItem](ng-zorro-antd-nzformitem.md) |
| 0.27 | 1 | [RootCmp](../angular-angular/angular-router-rootcmp.md) |
| 0.27 | 2 | [RouterView · vue-router](../vuejs-router/vue-router-routerview.md), [RouterView · vue-router](../vuejs-router/vue-router-routerview.md) |
| 0.27 | 11 | [NzAvatarGroup](ng-zorro-antd-nzavatargroup.md), [NzBreadCrumbSeparator](ng-zorro-antd-nzbreadcrumbseparator.md), [NzCheckListButton](ng-zorro-antd-nzchecklistbutton.md), [NzContent](ng-zorro-antd-nzcontent.md), [NzFooter](ng-zorro-antd-nzfooter.md), [NzFormSplit](ng-zorro-antd-nzformsplit.md) and 5 more |
| 0.27 | 1 | [NzGraphEdge](ng-zorro-antd-nzgraphedge.md) |
| 0.28 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.28 | 1 | [ThemeEditor](../tusen-ai-naive-ui/naive-ui-themeeditor.md) |
| 0.28 | 1 | [PasswordToggleField](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefield.md) |
| 0.28 | 1 | [RadioGroupItem](../radix-ui-primitives/radix-ui-react-radio-group-radiogroupitem.md) |
| 0.28 | 1 | [Accordion](../radix-ui-primitives/radix-ui-react-accordion-accordion.md) |
| 0.28 | 1 | [NzCollapse](ng-zorro-antd-nzcollapse.md) |
| 0.28 | 1 | [NzListItemAction](ng-zorro-antd-nzlistitemaction.md) |
| 0.28 | 1 | [Form](../ant-design-compatible/ant-design-compatible-form.md) |
| 0.28 | 1 | [InfiniteScroll](../tusen-ai-naive-ui/naive-ui-infinitescroll.md) |
| 0.28 | 1 | [Tooltip](../tailwindlabs-headlessui/headlessui-react-tooltip.md) |
| 0.29 | 1 | [NzFormItemFeedbackIcon](ng-zorro-antd-nzformitemfeedbackicon.md) |
| 0.29 | 1 | [Menu](../tailwindlabs-headlessui/headlessui-react-menu.md) |
| 0.29 | 1 | [LoadingBarProvider](../tusen-ai-naive-ui/naive-ui-loadingbarprovider.md) |
| 0.29 | 1 | [NotificationEnvironment](../tusen-ai-naive-ui/naive-ui-notificationenvironment.md) |
| 0.29 | 1 | [FormLabel](../radix-ui-primitives/radix-ui-react-form-formlabel.md) |
| 0.29 | 1 | [Transition](../tailwindlabs-headlessui/headlessui-react-transition.md) |
| 0.29 | 1 | [AlertDialog](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialog.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 11. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/resizable/resize-handle.component.ts`
- Read on 2026-12-02
- Fingerprint `15283006bcfc`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
