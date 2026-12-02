---
component: angular/components#fesm2022/table.mjs:CdkHeaderRow
name: CdkHeaderRow
repository: angular/components
origin: installed
owner: null
ownerSource: null
version: 22.3.0
score: 60.29
dimensions:
  accessibility: 0.75
  api-design: 1
  code-quality: 0.65
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.4615
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 16
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - loading-state-handling
  - semantic-elements
  - simple-functions
  - small-bundle
  - small-compressed-bundle
  - small-files
  - state-coverage
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - angular/components#fesm2022/table.mjs:CdkFooterRow
  - angular/components#fesm2022/table.mjs:CdkRow
  - tusen-ai/naive-ui#src/table/src/Tr.tsx:Tr
  - huntabyte/bits-ui#docs/src/lib/components/ui/table/table-row.svelte:TableRow
  - huntabyte/bits-ui#docs/src/lib/components/markdown/tr.svelte:Tr
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 570f03ec2705
---

# CdkHeaderRow

[← all components](../../README.md) · 60.3 · angular · angular/components

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title CdkHeaderRow
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["CdkHeaderRow"]{0.750, 1.000, 1.000, 0.000, 0.000, 0.462, 0.650, 1.000, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 3 of 4 | 75%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 5 | 46%, below threshold |
| Code Quality | 0.08 | 70% | 3 of 6 · 2 could not be checked | 65%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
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
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 151177 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 20168 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 2597 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Complexity | Code Quality | 60% | No function in the component is too complex to follow. | The most complex function scores 18 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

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
cdk-header-row  role="row"
```

## What it is built on

This component renders no other component.

## Measures the same as

Rhodist measured this component as identical to 2 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [CdkFooterRow](angular-cdk-cdkfooterrow.md) | identical |
| [CdkRow](angular-cdk-cdkrow.md) | identical |

## How it compares

```mermaid
quadrantChart
    title CdkHeaderRow
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CdkHeaderRow +2 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    Tr · naive-ui: [0.82, 0.76]
    TableRow +1 tied: [0.37, 0.31]
    ComponentAnatomy: [0.33, 0.62]
    NzListItemAction: [0.31, 0.80]
    RootCmp: [0.26, 0.52]
    Dist · vitejs/plugin-vue +1 tied: [0.18, 0.42]
    FileUploadPreviewImageViewer: [0.10, 0.90]
    ScrollAreaScrollbarX +1 tied: [0.08, 0.59]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 2 | [CdkFooterRow](angular-cdk-cdkfooterrow.md), [CdkRow](angular-cdk-cdkrow.md) |
| 0.16 | 1 | [Tr · naive-ui](../tusen-ai-naive-ui/naive-ui-tr.md) |
| 0.20 | 2 | [TableRow](../huntabyte-bits-ui/docs-tablerow.md), [Tr · docs](../huntabyte-bits-ui/docs-tr.md) |
| 0.20 | 1 | [ComponentAnatomy](../shoelace-style-webawesome/awesome-me-webawesome-componentanatomy.md) |
| 0.21 | 1 | [NzListItemAction](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemaction.md) |
| 0.21 | 1 | [RootCmp](../angular-angular/angular-router-rootcmp.md) |
| 0.22 | 2 | [Dist · @vitejs/plugin-vue](../vitejs-vite-plugin-vue/vitejs-plugin-vue-dist.md), [Dist · @vitejs/plugin-vue](../vitejs-vite-plugin-vue/vitejs-plugin-vue-dist.md) |
| 0.23 | 1 | [FileUploadPreviewImageViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewimageviewer.md) |
| 0.23 | 2 | [ScrollAreaScrollbarX](../huntabyte-bits-ui/bits-ui-scrollareascrollbarx.md), [ScrollAreaScrollbarY](../huntabyte-bits-ui/bits-ui-scrollareascrollbary.md) |
| 0.23 | 1 | [LoadingBar](../tusen-ai-naive-ui/naive-ui-loadingbar.md) |
| 0.23 | 6 | [CheckboxInput](../huntabyte-bits-ui/bits-ui-checkboxinput.md), [DateFieldHiddenInput](../huntabyte-bits-ui/bits-ui-datefieldhiddeninput.md), [RadioGroupInput](../huntabyte-bits-ui/bits-ui-radiogroupinput.md), [RatingGroupInput](../huntabyte-bits-ui/bits-ui-ratinggroupinput.md), [SwitchInput](../huntabyte-bits-ui/bits-ui-switchinput.md), [TimeFieldHiddenInput](../huntabyte-bits-ui/bits-ui-timefieldhiddeninput.md) |
| 0.23 | 1 | [HOC](../storybookjs-storybook/storybook-addon-docs-hoc.md) |
| 0.23 | 3 | [ScrollAreaScrollbarAuto](../huntabyte-bits-ui/bits-ui-scrollareascrollbarauto.md), [ScrollAreaScrollbarHover](../huntabyte-bits-ui/bits-ui-scrollareascrollbarhover.md), [ScrollAreaScrollbarScroll](../huntabyte-bits-ui/bits-ui-scrollareascrollbarscroll.md) |
| 0.23 | 1 | [MenubarMenu](../huntabyte-bits-ui/bits-ui-menubarmenu.md) |
| 0.23 | 1 | [RangeCalendarSpreadPropsTest](../sveltejs-kit/tests-rangecalendarspreadpropstest.md) |
| 0.23 | 1 | [CodeHighlighter](../ant-design-x/ant-design-x-codehighlighter.md) |
| 0.24 | 1 | [PopoverContent](../huntabyte-bits-ui/docs-popovercontent.md) |
| 0.24 | 1 | [CompositeItem](../floating-ui-floating-ui/floating-ui-react-compositeitem.md) |
| 0.24 | 2 | [PropsBindableBadge](../huntabyte-bits-ui/docs-propsbindablebadge.md), [PropsRequiredBadge](../huntabyte-bits-ui/docs-propsrequiredbadge.md) |
| 0.24 | 1 | [NzListItemExtra](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemextra.md) |
| 0.24 | 1 | [AcmeElement](../acme-design-system/fixture-feature-lit-base-class-acmeelement.md) |
| 0.24 | 1 | [Spacer](../leboncoin-spark-android/spark-core-spacer.md) |
| 0.24 | 1 | [NzCardTab](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcardtab.md) |
| 0.24 | 1 | [MyCustomElement](../tailwindlabs-headlessui/playground-react-mycustomelement.md) |
| 0.24 | 4 | [FormItemCol](../tusen-ai-naive-ui/naive-ui-formitemcol.md), [FormItemGridItem](../tusen-ai-naive-ui/naive-ui-formitemgriditem.md), [FormItemRow](../tusen-ai-naive-ui/naive-ui-formitemrow.md), [Tooltip](../tusen-ai-naive-ui/naive-ui-tooltip.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `fesm2022/table.mjs`
- Read on 2026-12-02
- Fingerprint `570f03ec2705`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
