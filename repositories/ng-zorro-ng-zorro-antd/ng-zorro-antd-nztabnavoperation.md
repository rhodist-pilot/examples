---
component: NG-ZORRO/ng-zorro-antd#components/tabs/tab-nav-operation.component.ts:NzTabNavOperation
name: NzTabNavOperation
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@hsuanxyz"
ownerSource: codeowners
version: 22.2.1
score: 71.32
dimensions:
  accessibility: 0.7895
  api-design: 1
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.5065
  resilience: 0.5
  security: 1
  testing: 0.6
  token-compliance: 1
  versioning: 1
findings: 18
failing:
  - accessibility-tests
  - button-name
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - import-hygiene
  - input-documentation
  - pluralization
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/cron-expression/cron-expression-preview.component.ts:NzCronExpressionPreview
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/fixed-widgets/fixed-widgets.component.ts:FixedWidgets
  - NG-ZORRO/ng-zorro-antd#components/table/src/addon/selection.component.ts:NzTableSelection
  - NG-ZORRO/ng-zorro-antd#components/pagination/pagination-simple.component.ts:NzPaginationSimple
  - NG-ZORRO/ng-zorro-antd#components/pagination/pagination-default.component.ts:NzPaginationDefault
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: fc3bbf733942
---

# NzTabNavOperation

[← all components](../../README.md) · 71.3 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@hsuanxyz](https://github.com/hsuanxyz) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzTabNavOperation
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzTabNavOperation"]{0.789, 1.000, 1.000, 0.000, 0.600, 0.506, 0.938, 1.000, 0.000, 0.500, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 | 79%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 100% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 60% |
| Performance | 0.05 | 60% | 2 of 5 | 51%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Button names | Accessibility | 0% | Every button has a name assistive technology can announce. | Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: items, addable, addIcon, onAddClicked, onSelected. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 129433 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Compressed bundle size | Performance | 55% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 19436 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 4 deep: 3 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-tab-nav-operation
├─ button             aria-hidden="true"
│  └─ nz-icon
├─ nz-dropdown-menu
│  └─ ul              when menuOpened is true
│     └─ li
└─ button             when addable is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-tab-nav-operation** — Rhodist could not tell what kind of element \<nz-tab-nav-operation> is.
- (!) **button** — Interactive, with no accessible name.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-dropdown-menu** — Rhodist could not tell what kind of element \<nz-dropdown-menu> is.
- (!) **li** — Interactive, with no accessible name.
- (!) **li** — Responds to pointer input but not to the keyboard.
- (!) **button** — Interactive, with no accessible name.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzTabNavOperation
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzTabNavOperation: [0.93, 0.50] radius: 8, color: #1a7f37
    NzCronExpressionPreview: [0.82, 0.39]
    FixedWidgets: [0.55, 0.54]
    NzTableSelection: [0.28, 0.37]
    NzPaginationSimple: [0.19, 0.56]
    NzPaginationDefault: [0.17, 0.29]
    CalendarFooter: [0.16, 0.90]
    NzSelectItem: [0.14, 0.41]
    InternalMenu: [0.08, 0.45]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.38 | 1 | [NzCronExpressionPreview](ng-zorro-antd-nzcronexpressionpreview.md) |
| 0.40 | 1 | [FixedWidgets](ng-zorro-antd-fixedwidgets.md) |
| 0.43 | 1 | [NzTableSelection](ng-zorro-antd-nztableselection.md) |
| 0.43 | 1 | [NzPaginationSimple](ng-zorro-antd-nzpaginationsimple.md) |
| 0.44 | 1 | [NzPaginationDefault](ng-zorro-antd-nzpaginationdefault.md) |
| 0.44 | 1 | [CalendarFooter](ng-zorro-antd-calendarfooter.md) |
| 0.44 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.44 | 1 | [InternalMenu](../ant-design-ant-design/antd-internalmenu.md) |
| 0.44 | 1 | [NzTableFilter](ng-zorro-antd-nztablefilter.md) |
| 0.45 | 1 | [NzSelectClear](ng-zorro-antd-nzselectclear.md) |
| 0.45 | 1 | [NgAntdColorPreset](ng-zorro-antd-ngantdcolorpreset.md) |
| 0.45 | 1 | [NzTreeIndent](ng-zorro-antd-nztreeindent.md) |
| 0.46 | 1 | [NzFloatButton](ng-zorro-antd-nzfloatbutton.md) |
| 0.46 | 1 | [NzCheckListContent](ng-zorro-antd-nzchecklistcontent.md) |
| 0.46 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.46 | 1 | [Chip](../acme-design-system/fixture-feature-vue-indirection-chip.md) |
| 0.46 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.47 | 1 | [FocusTrap](../tailwindlabs-headlessui/playground-vue-focustrap.md) |
| 0.47 | 1 | [NzResizeHandles](ng-zorro-antd-nzresizehandles.md) |
| 0.47 | 1 | [NzTableSorters](ng-zorro-antd-nztablesorters.md) |
| 0.47 | 1 | [NzPaginationOptions](ng-zorro-antd-nzpaginationoptions.md) |
| 0.47 | 2 | [ToggleGroupMultiTest](../sveltejs-kit/tests-togglegroupmultitest.md), [ToggleGroupTest](../sveltejs-kit/tests-togglegrouptest.md) |
| 0.47 | 1 | [Form.List](../ant-design-ant-design/antd-form-list.md) |
| 0.47 | 1 | [Picker](ng-zorro-antd-picker.md) |
| 0.47 | 1 | [MenubarTest](../sveltejs-kit/tests-menubartest.md) |
| 0.47 | 1 | [NgAntdColorBlock](ng-zorro-antd-ngantdcolorblock.md) |
| 0.47 | 1 | [ContributorsList](ng-zorro-antd-contributorslist.md) |
| 0.47 | 1 | [CarouselArrow](../tusen-ai-naive-ui/naive-ui-carouselarrow.md) |
| 0.47 | 1 | [RatingGroupTest](../sveltejs-kit/tests-ratinggrouptest.md) |
| 0.47 | 1 | [NzColorBlock](ng-zorro-antd-nzcolorblock.md) |
| 0.47 | 1 | [TooltipTrigger](../radix-ui-primitives/radix-ui-react-tooltip-tooltiptrigger.md) |
| 0.47 | 1 | [TocTree](../huntabyte-bits-ui/docs-toctree.md) |
| 0.47 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.47 | 1 | [HookModal](../ant-design-ant-design/antd-hookmodal.md) |
| 0.47 | 1 | [GithubButton](ng-zorro-antd-githubbutton.md) |
| 0.47 | 1 | [Banner](../acme-design-system/fixture-feature-rhodist-ignore-banner.md) |
| 0.47 | 1 | [NzCountdown](ng-zorro-antd-nzcountdown.md) |
| 0.47 | 1 | [NzImagePreview](ng-zorro-antd-nzimagepreview.md) |
| 0.47 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/tabs/tab-nav-operation.component.ts`
- Read on 2026-12-02
- Fingerprint `fc3bbf733942`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
