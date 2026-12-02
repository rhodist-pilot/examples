---
component: NG-ZORRO/ng-zorro-antd#components/graph/graph.component.ts:NzGraph
name: NzGraph
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 22.2.1
score: 63.75
dimensions:
  accessibility: null
  api-design: 0.8968
  code-quality: 0.9092
  composition: 1
  dependencies: 1
  documentation: 0.0408
  i18n: 0
  performance: 0.2355
  resilience: 0.3333
  security: 1
  testing: 0.3077
  token-compliance: 1
  versioning: 1
findings: 20
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - import-hygiene
  - input-defaults
  - input-documentation
  - interaction-tests
  - light-dependencies
  - loading-state-handling
  - pluralization
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/resizable/resize-handle.component.ts:NzResizeHandle
  - NG-ZORRO/ng-zorro-antd#components/splitter/splitter.component.ts:NzSplitter
  - NG-ZORRO/ng-zorro-antd#components/steps/steps.component.ts:NzSteps
  - NG-ZORRO/ng-zorro-antd#components/auto-complete/autocomplete.component.ts:NzAutocomplete
  - angular/components#fesm2022/stepper.mjs:CdkStep
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: a3ed724b64e7
---

# NzGraph

[← all components](../../README.md) · 63.8 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title NzGraph
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzGraph"]{1.000, 0.897, 0.041, 0.308, 0.235, 0.909, 1.000, 0.000, 0.333, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 90% |
| Documentation | 0.10 | 70% | 0 of 6 | 4%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 31%, below threshold |
| Performance | 0.05 | 60% | 1 of 5 | 24%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 91% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 33%, below threshold |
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
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 271978 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 53246 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input documentation | Documentation | 14% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzRankDirection, nzGraphLayoutConfig, nzAutoSize, onNzGraphInitialized, onNzGraphRendered, onNzNodeClick. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Dependency weight | Performance | 34% | The component delivers little code from outside its own repository. | The component delivers 193.9 KB of code from outside its repository, most of it from dagre-compound, d3-selection, d3-transition. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input defaults | API Design | 67% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

14 elements, nested 5 deep: 0 interactive, 4 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
nz-graph
├─ ng-content                  slot: default
├─ :svg:svg
│  ├─ :svg:defs
│  └─ :svg:g
│     └─ :svg:ng-container
└─ :svg:g                      conditionally
   └─ :svg:g
      ├─ :svg:g
      │  └─ :svg:g
      └─ :svg:g
         ├─ :svg:g             when node.type is 1
         ├─ :svg:g             when node.type is 0
         └─ :svg:ng-container  when node.expanded is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-graph** — Rhodist could not tell what kind of element \<nz-graph> is.
- (~) **:svg:svg** — Rhodist could not tell what kind of element <:svg:svg> is.
- (~) **:svg:defs** — Rhodist could not tell what kind of element <:svg:defs> is.
- (~) **:svg:g** — Rhodist could not tell what kind of element <:svg:g> is.
- (~) **:svg:ng-container** — Rhodist could not tell what kind of element <:svg:ng-container> is.
- (~) **:svg:g** — Rhodist could not tell what kind of element <:svg:g> is.
- (~) **:svg:g** — Rhodist could not tell what kind of element <:svg:g> is.
- (~) **:svg:g** — Rhodist could not tell what kind of element <:svg:g> is.
- (~) **:svg:g** — Rhodist could not tell what kind of element <:svg:g> is.
- (~) **:svg:g** — Rhodist could not tell what kind of element <:svg:g> is.
- (~) **:svg:g** — Rhodist could not tell what kind of element <:svg:g> is.
- (~) **:svg:g** — Rhodist could not tell what kind of element <:svg:g> is.
- (~) **:svg:ng-container** — Rhodist could not tell what kind of element <:svg:ng-container> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzGraph
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzGraph: [0.93, 0.50] radius: 8, color: #1a7f37
    NzResizeHandle: [0.82, 0.78]
    NzSplitter: [0.39, 0.74]
    NzSteps: [0.23, 0.90]
    NzAutocomplete: [0.23, 0.80]
    CdkStep: [0.22, 0.31]
    NzPagination: [0.13, 0.51]
    NzAvatar: [0.12, 0.80]
    NzBreadCrumb: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.36 | 1 | [NzSplitter](ng-zorro-antd-nzsplitter.md) |
| 0.38 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.38 | 1 | [NzAutocomplete](ng-zorro-antd-nzautocomplete.md) |
| 0.38 | 1 | [CdkStep](../angular-components/angular-cdk-cdkstep.md) |
| 0.39 | 1 | [NzPagination](ng-zorro-antd-nzpagination.md) |
| 0.39 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.39 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.39 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.40 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.40 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.40 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.41 | 1 | [Picker](ng-zorro-antd-picker.md) |
| 0.41 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.41 | 1 | [NzAnchor](ng-zorro-antd-nzanchor.md) |
| 0.41 | 1 | [NzLayout](ng-zorro-antd-nzlayout.md) |
| 0.41 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.41 | 1 | [NzSpaceCompact](ng-zorro-antd-nzspacecompact.md) |
| 0.41 | 1 | [NzCodeEditor](ng-zorro-antd-nzcodeeditor.md) |
| 0.41 | 1 | [NzGraphEdge](ng-zorro-antd-nzgraphedge.md) |
| 0.41 | 1 | [NzColorBlock](ng-zorro-antd-nzcolorblock.md) |
| 0.42 | 1 | [HookModal](../ant-design-ant-design/antd-hookmodal.md) |
| 0.42 | 1 | [NzCronExpression](ng-zorro-antd-nzcronexpression.md) |
| 0.42 | 1 | [NzOption](ng-zorro-antd-nzoption.md) |
| 0.42 | 1 | [NzTreeNodeOption](ng-zorro-antd-nztreenodeoption.md) |
| 0.42 | 1 | [NzRadioGroup](ng-zorro-antd-nzradiogroup.md) |
| 0.43 | 1 | [NzColorFormat](ng-zorro-antd-nzcolorformat.md) |
| 0.43 | 1 | [Tooltip](../tailwindlabs-headlessui/headlessui-react-tooltip.md) |
| 0.43 | 1 | [NzListItemExtra](ng-zorro-antd-nzlistitemextra.md) |
| 0.43 | 1 | [NzFilterTrigger](ng-zorro-antd-nzfiltertrigger.md) |
| 0.43 | 1 | [NzCalendar](ng-zorro-antd-nzcalendar.md) |
| 0.43 | 1 | [StatisticTimer](../ant-design-ant-design/antd-statistictimer.md) |
| 0.43 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.43 | 1 | [NzCollapse](ng-zorro-antd-nzcollapse.md) |
| 0.43 | 1 | [NgAntdColorPreset](ng-zorro-antd-ngantdcolorpreset.md) |
| 0.43 | 1 | [NzTag](ng-zorro-antd-nztag.md) |
| 0.43 | 1 | [Accordion](../radix-ui-primitives/radix-ui-react-accordion-accordion.md) |
| 0.43 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.43 | 1 | [NzThead](ng-zorro-antd-nzthead.md) |
| 0.43 | 1 | [Popover](../tailwindlabs-headlessui/headlessui-react-popover.md) |

## Where these numbers came from

- Source: `components/graph/graph.component.ts`
- Read on 2026-12-02
- Fingerprint `a3ed724b64e7`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
