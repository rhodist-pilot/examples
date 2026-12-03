---
component: NG-ZORRO/ng-zorro-antd#components/color-picker/src/ng-antd-color-preset.component.ts:NgAntdColorPreset
name: NgAntdColorPreset
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 22.2.1
score: 68.19
dimensions:
  accessibility: null
  api-design: 0.8571
  code-quality: 0.9167
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.5952
  resilience: 0.5
  security: 1
  testing: 0.5692
  token-compliance: 1
  versioning: 1
findings: 16
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - import-hygiene
  - input-documentation
  - pluralization
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/table/src/addon/sorters.component.ts:NzTableSorters
  - NG-ZORRO/ng-zorro-antd#components/table/src/table/table-inner-default.component.ts:NzTableInnerDefault
  - NG-ZORRO/ng-zorro-antd#components/resizable/resize-handles.component.ts:NzResizeHandles
  - NG-ZORRO/ng-zorro-antd#components/graph/graph-minimap.component.ts:NzGraphMinimap
  - NG-ZORRO/ng-zorro-antd#components/empty/partial/simple.ts:NzEmptySimple
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 504f6a1cb2d9
---

# NgAntdColorPreset

[← all components](../../README.md) · 68.2 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title NgAntdColorPreset
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NgAntdColorPreset"]{1.000, 0.857, 0.000, 0.569, 0.595, 0.917, 1.000, 0.000, 0.500, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 86% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 57%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 4 of 4 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: presets, value, onPresetSelect. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 49% | Raw bundle is 62054 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 6 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ng-antd-color-preset
└─ div
   └─ nz-collapse
      └─ nz-collapse-panel
         └─ div
            └─ ng-antd-color-block
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **ng-antd-color-preset** — Rhodist could not tell what kind of element \<ng-antd-color-preset> is.
- (~) **nz-collapse** — Rhodist could not tell what kind of element \<nz-collapse> is.
- (~) **nz-collapse-panel** — Rhodist could not tell what kind of element \<nz-collapse-panel> is.
- (~) **ng-antd-color-block** — Rhodist could not tell what kind of element \<ng-antd-color-block> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NgAntdColorPreset
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NgAntdColorPreset: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTableSorters: [0.82, 0.31]
    NzTableInnerDefault: [0.72, 0.52]
    NzResizeHandles: [0.71, 0.55]
    NzGraphMinimap: [0.30, 0.65]
    NzEmptySimple: [0.25, 0.50]
    NzEmptyDefault: [0.20, 0.50]
    NzTreeIndent: [0.17, 0.58]
    Typography.Paragraph: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [NzTableSorters](ng-zorro-antd-nztablesorters.md) |
| 0.28 | 1 | [NzTableInnerDefault](ng-zorro-antd-nztableinnerdefault.md) |
| 0.28 | 1 | [NzResizeHandles](ng-zorro-antd-nzresizehandles.md) |
| 0.29 | 1 | [NzGraphMinimap](ng-zorro-antd-nzgraphminimap.md) |
| 0.30 | 1 | [NzEmptySimple](ng-zorro-antd-nzemptysimple.md) |
| 0.30 | 1 | [NzEmptyDefault](ng-zorro-antd-nzemptydefault.md) |
| 0.30 | 1 | [NzTreeIndent](ng-zorro-antd-nztreeindent.md) |
| 0.30 | 1 | [Typography.Paragraph](../ant-design-ant-design/antd-typography-paragraph.md) |
| 0.31 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.31 | 1 | [Rate](../ant-design-ant-design/antd-rate.md) |
| 0.31 | 1 | [Typography.Link](../ant-design-ant-design/antd-typography-link.md) |
| 0.31 | 1 | [Equation](../tusen-ai-naive-ui/naive-ui-equation.md) |
| 0.31 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-primitive-merge-page-page.md) |
| 0.31 | 1 | [SliderInAccordionTest](../sveltejs-kit/tests-sliderinaccordiontest.md) |
| 0.31 | 1 | [NzFormItemFeedbackIcon](ng-zorro-antd-nzformitemfeedbackicon.md) |
| 0.31 | 1 | [NzMessageContainer](ng-zorro-antd-nzmessagecontainer.md) |
| 0.31 | 1 | [NzTreeVirtualScrollView](ng-zorro-antd-nztreevirtualscrollview.md) |
| 0.31 | 1 | [NzTreeNodeIndents](ng-zorro-antd-nztreenodeindents.md) |
| 0.31 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.31 | 6 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md), [PreviewCardPortal](../mui-base-ui/base-ui-react-previewcardportal.md), [TooltipPortal](../mui-base-ui/base-ui-react-tooltipportal.md) |
| 0.31 | 1 | [ComboboxDemoTransition](../huntabyte-bits-ui/docs-comboboxdemotransition.md) |
| 0.31 | 1 | [DatePickerDemo](../huntabyte-bits-ui/docs-datepickerdemo.md) |
| 0.31 | 1 | [PurePanel](../ant-design-ant-design/antd-components-float-button-purepanel-purepanel.md) |
| 0.31 | 1 | [NzGraphDefs](ng-zorro-antd-nzgraphdefs.md) |
| 0.31 | 1 | [RadioButton](../ant-design-ant-design/antd-radiobutton.md) |
| 0.31 | 4 | [Menu.Group](../leboncoin-spark-web/spark-ui-components-menu-group.md), [Menu.Portal](../leboncoin-spark-web/spark-ui-components-menu-portal.md), [Menu.Positioner](../leboncoin-spark-web/spark-ui-components-menu-positioner.md), [Menu.RadioGroup](../leboncoin-spark-web/spark-ui-components-menu-radiogroup.md) |
| 0.31 | 1 | [NzSubmenuInlineChild](ng-zorro-antd-nzsubmenuinlinechild.md) |
| 0.31 | 1 | [NzColorBlock](ng-zorro-antd-nzcolorblock.md) |
| 0.32 | 1 | [SelectViewportTest](../sveltejs-kit/tests-selectviewporttest.md) |
| 0.32 | 1 | [Group](../framer-motion/framer-motion-group.md) |
| 0.32 | 1 | [TooltipDemoCustom](../huntabyte-bits-ui/docs-tooltipdemocustom.md) |
| 0.32 | 1 | [Carousel.NextButton](../leboncoin-spark-web/spark-ui-components-carousel-nextbutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/color-picker/src/ng-antd-color-preset.component.ts`
- Read on 2026-12-02
- Fingerprint `504f6a1cb2d9`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
