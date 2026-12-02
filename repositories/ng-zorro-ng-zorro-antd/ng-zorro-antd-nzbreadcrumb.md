---
component: NG-ZORRO/ng-zorro-antd#components/breadcrumb/breadcrumb.component.ts:NzBreadCrumb
name: NzBreadCrumb
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@simplejason"
ownerSource: codeowners
version: 22.2.1
score: 77.33
dimensions:
  accessibility: 1
  api-design: 0.92
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: 0.8
  performance: 0.4978
  resilience: 0.6
  security: 0.8696
  testing: 0.5385
  token-compliance: 1
  versioning: 1
findings: 17
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - empty-state-handling
  - import-hygiene
  - input-documentation
  - loading-state-handling
  - pluralization
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - validated-urls
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/space/space.component.ts:NzSpace
  - NG-ZORRO/ng-zorro-antd#components/graph/graph-node.component.ts:NzGraphNode
  - NG-ZORRO/ng-zorro-antd#components/select/option.component.ts:NzOption
  - NG-ZORRO/ng-zorro-antd#components/anchor/anchor-link.component.ts:NzAnchorLink
  - NG-ZORRO/ng-zorro-antd#components/resizable/resize-handle.component.ts:NzResizeHandle
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: fe7759f855f8
---

# NzBreadCrumb

[← all components](../../README.md) · 77.3 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@simplejason](https://github.com/simplejason) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzBreadCrumb
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzBreadCrumb"]{1.000, 1.000, 0.920, 0.000, 0.538, 0.498, 0.938, 1.000, 0.800, 0.600, 1.000, 1.000, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 92% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 54%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 2 of 4 | 60% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzAutoGenerate, nzSeparator, nzRouteLabel, nzRouteLabelFn, nzRouteFn. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 131268 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Compressed bundle size | Performance | 55% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 19539 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 1 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
nz-breadcrumb
├─ ng-content          slot: default
└─ nz-breadcrumb-item  when nzAutoGenerate is true and breadcrumbs.length is true
   └─ a                text from prop
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-breadcrumb** — Rhodist could not tell what kind of element \<nz-breadcrumb> is.
- (~) **nz-breadcrumb-item** — Rhodist could not tell what kind of element \<nz-breadcrumb-item> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzBreadCrumb
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzBreadCrumb: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSpace: [0.82, 0.10]
    NzGraphNode: [0.73, 0.13]
    NzOption: [0.47, 0.25]
    NzAnchorLink: [0.38, 0.44]
    NzResizeHandle: [0.34, 0.30]
    NzGraphEdge: [0.26, 0.13]
    NzLayout: [0.26, 0.28]
    NzCheckboxGroup: [0.08, 0.48]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.29 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.31 | 1 | [NzOption](ng-zorro-antd-nzoption.md) |
| 0.31 | 1 | [NzAnchorLink](ng-zorro-antd-nzanchorlink.md) |
| 0.31 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.32 | 1 | [NzGraphEdge](ng-zorro-antd-nzgraphedge.md) |
| 0.32 | 1 | [NzLayout](ng-zorro-antd-nzlayout.md) |
| 0.33 | 1 | [NzCheckboxGroup](ng-zorro-antd-nzcheckboxgroup.md) |
| 0.33 | 1 | [NzSpaceCompact](ng-zorro-antd-nzspacecompact.md) |
| 0.33 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.34 | 1 | [NzListItemExtra](ng-zorro-antd-nzlistitemextra.md) |
| 0.34 | 1 | [NzFloatButton](ng-zorro-antd-nzfloatbutton.md) |
| 0.34 | 1 | [Form.List](../ant-design-ant-design/antd-form-list.md) |
| 0.34 | 1 | [InternalMenu](../ant-design-ant-design/antd-internalmenu.md) |
| 0.34 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.34 | 1 | [NzListItemMeta](ng-zorro-antd-nzlistitemmeta.md) |
| 0.34 | 1 | [CdkStep](../angular-components/angular-cdk-cdkstep.md) |
| 0.34 | 1 | [NzCollapse](ng-zorro-antd-nzcollapse.md) |
| 0.34 | 1 | [NzUploadBtn](ng-zorro-antd-nzuploadbtn.md) |
| 0.34 | 1 | [NzTextareaCount](ng-zorro-antd-nztextareacount.md) |
| 0.34 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.34 | 1 | [NzListItem](ng-zorro-antd-nzlistitem.md) |
| 0.35 | 1 | [FooterItem](ng-zorro-antd-footeritem.md) |
| 0.35 | 1 | [Menu](../tailwindlabs-headlessui/headlessui-react-menu.md) |
| 0.35 | 1 | [Pagination](../leboncoin-spark-web/spark-ui-components-pagination.md) |
| 0.35 | 1 | [PasswordToggleField](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefield.md) |
| 0.35 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.35 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.35 | 1 | [Tooltip](../tailwindlabs-headlessui/headlessui-react-tooltip.md) |
| 0.35 | 1 | [Accordion](../radix-ui-primitives/radix-ui-react-accordion-accordion.md) |
| 0.35 | 1 | [NzRadioGroup](ng-zorro-antd-nzradiogroup.md) |
| 0.35 | 2 | [RouterView · vue-router](../vuejs-router/vue-router-routerview.md), [RouterView · vue-router](../vuejs-router/vue-router-routerview.md) |
| 0.35 | 1 | [LoadingBarProvider](../tusen-ai-naive-ui/naive-ui-loadingbarprovider.md) |
| 0.35 | 1 | [TableRootWrapper](../leboncoin-spark-web/spark-ui-components-tablerootwrapper.md) |
| 0.35 | 1 | [NzTableTitleFooter](ng-zorro-antd-nztabletitlefooter.md) |
| 0.35 | 2 | [NzTabAddButton](ng-zorro-antd-nztabaddbutton.md), [NzTabCloseButton](ng-zorro-antd-nztabclosebutton.md) |
| 0.36 | 1 | [Popover](../leboncoin-spark-web/spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.36 | 1 | [NzMenuGroup](ng-zorro-antd-nzmenugroup.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/breadcrumb/breadcrumb.component.ts`
- Read on 2026-12-02
- Fingerprint `fe7759f855f8`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
