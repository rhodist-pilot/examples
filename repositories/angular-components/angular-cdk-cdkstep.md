---
component: angular/components#fesm2022/stepper.mjs:CdkStep
name: CdkStep
repository: angular/components
origin: installed
owner: null
ownerSource: null
version: 22.3.0
score: 57.22
dimensions:
  accessibility: null
  api-design: 0.5667
  code-quality: 0.7131
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.9525
  resilience: 0.1
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 15
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - input-defaults
  - input-documentation
  - loading-state-handling
  - null-tolerance
  - small-files
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - NG-ZORRO/ng-zorro-antd#components/list/list-item-cell.ts:NzListItemAction
  - NG-ZORRO/ng-zorro-antd#components/select/option.component.ts:NzOption
  - NG-ZORRO/ng-zorro-antd#components/resizable/resize-handle.component.ts:NzResizeHandle
  - NG-ZORRO/ng-zorro-antd#components/comment/comment-cells.ts:NzCommentAction
  - NG-ZORRO/ng-zorro-antd#components/layout/layout.component.ts:NzLayout
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3073c041ef93
---

# CdkStep

[← all components](../../README.md) · 57.2 · angular · angular/components

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title CdkStep
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["CdkStep"]{1.000, 0.567, 0.000, 0.000, 0.953, 0.713, 1.000, 0.100, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 57%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 5 of 5 | 95% |
| Code Quality | 0.08 | 70% | 4 of 6 · 2 could not be checked | 71% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 10%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: stepControl, label, errorMessage, state, onInteracted. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| File size | Code Quality | 15% | The component is small enough to read in one sitting. | The component is 808 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Missing optional inputs | Resilience & Error Handling | 20% | Every optional input can be left out without breaking the component. | Add defensive access for the 4 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Typed inputs | API Design | 20% | Every input declares its type. | Add types to every public input. Untyped: stepControl, label, errorMessage, state. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the code its authors wrote.** The only code available is what a build produced, not the code its authors wrote, which is usual for an installed package. The checks on how code is written are left out, because nobody chose the code a build generates and nobody can fix it there. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
ng-content  slot: default  ·  conditionally
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title CdkStep
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CdkStep: [0.93, 0.50] radius: 8, color: #1a7f37
    NzListItemAction: [0.82, 0.81]
    NzOption: [0.73, 0.81]
    NzResizeHandle: [0.59, 0.82]
    NzCommentAction: [0.52, 0.88]
    NzLayout: [0.34, 0.82]
    NzCardTab: [0.23, 0.90]
    NzListItemExtra: [0.10, 0.81]
    NzThead: [0.08, 0.74]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [NzListItemAction](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemaction.md) |
| 0.24 | 1 | [NzOption](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzoption.md) |
| 0.24 | 1 | [NzResizeHandle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzresizehandle.md) |
| 0.25 | 1 | [NzCommentAction](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcommentaction.md) |
| 0.26 | 1 | [NzLayout](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlayout.md) |
| 0.26 | 1 | [NzCardTab](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcardtab.md) |
| 0.27 | 1 | [NzListItemExtra](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemextra.md) |
| 0.27 | 1 | [NzThead](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzthead.md) |
| 0.27 | 1 | [NzImageGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzimagegroup.md) |
| 0.27 | 1 | [Focusable](../adobe-react-spectrum/react-aria-interactions-focusable.md) |
| 0.28 | 1 | [ComponentAnatomy](../shoelace-style-webawesome/awesome-me-webawesome-componentanatomy.md) |
| 0.28 | 1 | [NzDescriptionsItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdescriptionsitem.md) |
| 0.28 | 1 | [ScrollArea](../huntabyte-bits-ui/docs-scrollarea.md) |
| 0.28 | 1 | [NzOptionGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzoptiongroup.md) |
| 0.28 | 1 | [NzSpaceCompact](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzspacecompact.md) |
| 0.28 | 1 | [RefResizeObserver](../react-component-resize-observer/rc-component-resize-observer-refresizeobserver.md) |
| 0.29 | 2 | [Dist · @vitejs/plugin-vue](../vitejs-vite-plugin-vue/vitejs-plugin-vue-dist.md), [Dist · @vitejs/plugin-vue](../vitejs-vite-plugin-vue/vitejs-plugin-vue-dist.md) |
| 0.29 | 1 | [CdkTree](angular-cdk-cdktree.md) |
| 0.29 | 1 | [Portal](../huntabyte-bits-ui/bits-ui-portal.md) |
| 0.29 | 1 | [RootCmp](../angular-angular/angular-router-rootcmp.md) |
| 0.29 | 1 | [LoadingBar](../tusen-ai-naive-ui/naive-ui-loadingbar.md) |
| 0.29 | 1 | [MenubarMenu](../huntabyte-bits-ui/bits-ui-menubarmenu.md) |
| 0.29 | 1 | [RefForm](../react-component-field-form/rc-component-form-refform.md) |
| 0.29 | 1 | [IconContext](../haruaki07-phosphor-svelte/i/phosphor-svelte-iconcontext.md) |
| 0.29 | 1 | [NzSplitterPanel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsplitterpanel.md) |
| 0.29 | 1 | [NzAffix](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzaffix.md) |
| 0.29 | 1 | [FileUploadPreviewImageViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewimageviewer.md) |
| 0.29 | 1 | [NzGraphNode](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzgraphnode.md) |
| 0.29 | 1 | [HOC](../storybookjs-storybook/storybook-addon-docs-hoc.md) |
| 0.29 | 3 | [ScrollAreaScrollbarAuto](../huntabyte-bits-ui/bits-ui-scrollareascrollbarauto.md), [ScrollAreaScrollbarHover](../huntabyte-bits-ui/bits-ui-scrollareascrollbarhover.md), [ScrollAreaScrollbarScroll](../huntabyte-bits-ui/bits-ui-scrollareascrollbarscroll.md) |
| 0.29 | 6 | [CheckboxInput](../huntabyte-bits-ui/bits-ui-checkboxinput.md), [DateFieldHiddenInput](../huntabyte-bits-ui/bits-ui-datefieldhiddeninput.md), [RadioGroupInput](../huntabyte-bits-ui/bits-ui-radiogroupinput.md), [RatingGroupInput](../huntabyte-bits-ui/bits-ui-ratinggroupinput.md), [SwitchInput](../huntabyte-bits-ui/bits-ui-switchinput.md), [TimeFieldHiddenInput](../huntabyte-bits-ui/bits-ui-timefieldhiddeninput.md) |
| 0.29 | 1 | [ScrollAreaScrollbarX](../huntabyte-bits-ui/bits-ui-scrollareascrollbarx.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `fesm2022/stepper.mjs`
- Read on 2026-12-02
- Fingerprint `3073c041ef93`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
