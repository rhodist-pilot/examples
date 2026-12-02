---
component: vercel/next.js#dist/esm/client/form.js:Form
name: Form
repository: vercel/next.js
origin: installed
owner: null
ownerSource: null
version: 16.2.11
score: 58.55
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.8458
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.8315
  resilience: 0.3333
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 15
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - few-todos
  - import-hygiene
  - input-documentation
  - required-input-defaults
  - state-coverage
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - storybookjs/storybook#svelte/HOC.svelte:HOC
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/menubar/components/menubar-menu.svelte:MenubarMenu
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/scroll-area/components/scroll-area-scrollbar-auto.svelte:ScrollAreaScrollbarAuto
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/scroll-area/components/scroll-area-scrollbar-hover.svelte:ScrollAreaScrollbarHover
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/scroll-area/components/scroll-area-scrollbar-scroll.svelte:ScrollAreaScrollbarScroll
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: a447627e5bb2
---

# Form

[← all components](../../README.md) · 58.5 · react · vercel/next.js

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Form
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Form"]{1.000, 0.500, 0.000, 0.000, 0.832, 0.846, 1.000, 0.333, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 3 | 50%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 5 | 83% |
| Code Quality | 0.08 | 70% | 4 of 6 · 2 could not be checked | 85% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 33%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: replace, scroll, prefetch. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: replace, scroll, prefetch. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing required inputs | Resilience & Error Handling | 33% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'scroll', 'prefetch', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |
| Deferred work | Code Quality | 60% | The component's source records little deferred work in comments. | Resolve or file issues for the 2 TODO/FIXME/HACK comment(s). Deferred work belongs in the issue tracker, not the source. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the code its authors wrote.** The only code available is what a build produced, not the code its authors wrote, which is usual for an installed package. The checks on how code is written are left out, because nobody chose the code a build generates and nobody can fix it there. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
form  onSubmit
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Form
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Form: [0.93, 0.50] radius: 8, color: #1a7f37
    HOC: [0.82, 0.45]
    MenubarMenu: [0.76, 0.53]
    ScrollAreaScrollbarAuto +2 tied: [0.66, 0.63]
    ScrollAreaScrollbarX +1 tied: [0.52, 0.62]
    CheckboxInput +5 tied: [0.48, 0.61]
    RangeCalendarSpreadPropsTest: [0.27, 0.90]
    PopoverContent: [0.14, 0.37]
    PropsBindableBadge +1 tied: [0.08, 0.31]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [HOC](../storybookjs-storybook/storybook-addon-docs-hoc.md) |
| 0.22 | 1 | [MenubarMenu](../huntabyte-bits-ui/bits-ui-menubarmenu.md) |
| 0.22 | 3 | [ScrollAreaScrollbarAuto](../huntabyte-bits-ui/bits-ui-scrollareascrollbarauto.md), [ScrollAreaScrollbarHover](../huntabyte-bits-ui/bits-ui-scrollareascrollbarhover.md), [ScrollAreaScrollbarScroll](../huntabyte-bits-ui/bits-ui-scrollareascrollbarscroll.md) |
| 0.23 | 2 | [ScrollAreaScrollbarX](../huntabyte-bits-ui/bits-ui-scrollareascrollbarx.md), [ScrollAreaScrollbarY](../huntabyte-bits-ui/bits-ui-scrollareascrollbary.md) |
| 0.23 | 6 | [CheckboxInput](../huntabyte-bits-ui/bits-ui-checkboxinput.md), [DateFieldHiddenInput](../huntabyte-bits-ui/bits-ui-datefieldhiddeninput.md), [RadioGroupInput](../huntabyte-bits-ui/bits-ui-radiogroupinput.md), [RatingGroupInput](../huntabyte-bits-ui/bits-ui-ratinggroupinput.md), [SwitchInput](../huntabyte-bits-ui/bits-ui-switchinput.md), [TimeFieldHiddenInput](../huntabyte-bits-ui/bits-ui-timefieldhiddeninput.md) |
| 0.23 | 1 | [RangeCalendarSpreadPropsTest](../sveltejs-kit/tests-rangecalendarspreadpropstest.md) |
| 0.23 | 1 | [PopoverContent](../huntabyte-bits-ui/docs-popovercontent.md) |
| 0.23 | 2 | [PropsBindableBadge](../huntabyte-bits-ui/docs-propsbindablebadge.md), [PropsRequiredBadge](../huntabyte-bits-ui/docs-propsrequiredbadge.md) |
| 0.23 | 1 | [AcmeElement](../acme-design-system/fixture-feature-lit-base-class-acmeelement.md) |
| 0.24 | 1 | [MyCustomElement](../tailwindlabs-headlessui/playground-react-mycustomelement.md) |
| 0.24 | 1 | [FilterButton](../tusen-ai-naive-ui/naive-ui-filterbutton.md) |
| 0.24 | 1 | [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) |
| 0.24 | 1 | [ImageIcon](../ant-design-x/ant-design-x-imageicon.md) |
| 0.24 | 1 | [Spacer](../leboncoin-spark-android/spark-core-spacer.md) |
| 0.24 | 1 | [AcmeFormElement](../acme-design-system/fixture-feature-lit-base-class-acmeformelement.md) |
| 0.24 | 1 | [ToastPositioner](../mui-base-ui/base-ui-react-toastpositioner.md) |
| 0.24 | 1 | [NzCardTab](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcardtab.md) |
| 0.24 | 1 | [RadioButton](../ant-design-ant-design/antd-radiobutton.md) |
| 0.24 | 1 | [TsConfigProvider](../tusen-ai-naive-ui/naive-ui-tusimple-theme-tsconfigprovider.md) |
| 0.24 | 1 | [DropdownGroup](../tusen-ai-naive-ui/naive-ui-dropdowngroup.md) |
| 0.24 | 6 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md), [PreviewCardPortal](../mui-base-ui/base-ui-react-previewcardportal.md), [TooltipPortal](../mui-base-ui/base-ui-react-tooltipportal.md) |
| 0.24 | 4 | [FormItemCol](../tusen-ai-naive-ui/naive-ui-formitemcol.md), [FormItemGridItem](../tusen-ai-naive-ui/naive-ui-formitemgriditem.md), [FormItemRow](../tusen-ai-naive-ui/naive-ui-formitemrow.md), [Tooltip](../tusen-ai-naive-ui/naive-ui-tooltip.md) |
| 0.24 | 1 | [RenderSorter](../tusen-ai-naive-ui/naive-ui-rendersorter.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Other versions in this audit

This page describes version 16.2.11 (installed). The organization also uses these versions of the same component. Each is scored separately and not compared with this one, because they are the same component at different points in time.

| Version | Where | Score |
| :--- | :--- | ---: |
| 16.2.2 | installed from vercel/next.js | 58.5 |

## Where these numbers came from

- Source: `dist/esm/client/form.js`
- Read on 2026-12-02
- Fingerprint `a447627e5bb2`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
