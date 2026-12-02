---
component: NG-ZORRO/ng-zorro-antd#components/resizable/resize-handles.component.ts:NzResizeHandles
name: NzResizeHandles
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@hsuanxyz"
ownerSource: codeowners
version: 22.2.1
score: 71.71
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.8712
  resilience: 0.5
  security: 1
  testing: 0.44
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - input-documentation
  - pluralization
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - ant-design/ant-design#components/rate/index.tsx:Rate
  - ant-design/ant-design#components/float-button/PurePanel.tsx:PurePanel
  - NG-ZORRO/ng-zorro-antd#components/tree/tree-indent.component.ts:NzTreeIndent
  - tusen-ai/naive-ui#themes/tusimple/src/TsConfigProvider.tsx:TsConfigProvider
  - tusen-ai/naive-ui#src/form/src/FormItemCol.ts:FormItemCol
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3d25bdcf9c84
---

# NzResizeHandles

[← all components](../../README.md) · 71.7 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@hsuanxyz](https://github.com/hsuanxyz) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzResizeHandles
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzResizeHandles"]{1.000, 1.000, 0.000, 0.440, 0.871, 1.000, 1.000, 0.000, 0.500, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 44%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 87% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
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
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzDirections. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-resize-handle
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-resize-handle** — Rhodist could not tell what kind of element \<nz-resize-handle> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzResizeHandles
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzResizeHandles: [0.93, 0.50] radius: 8, color: #1a7f37
    Rate: [0.82, 0.35]
    PurePanel · antd: [0.25, 0.37]
    NzTreeIndent: [0.20, 0.51]
    TsConfigProvider: [0.14, 0.25]
    FormItemCol +3 tied: [0.14, 0.34]
    ImageIcon: [0.11, 0.10]
    FilterButton: [0.10, 0.13]
    ToastPositioner: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.14 | 1 | [Rate](../ant-design-ant-design/antd-rate.md) |
| 0.17 | 1 | [PurePanel · antd](../ant-design-ant-design/antd-components-float-button-purepanel-purepanel.md) |
| 0.17 | 1 | [NzTreeIndent](ng-zorro-antd-nztreeindent.md) |
| 0.17 | 1 | [TsConfigProvider](../tusen-ai-naive-ui/naive-ui-tusimple-theme-tsconfigprovider.md) |
| 0.17 | 4 | [FormItemCol](../tusen-ai-naive-ui/naive-ui-formitemcol.md), [FormItemGridItem](../tusen-ai-naive-ui/naive-ui-formitemgriditem.md), [FormItemRow](../tusen-ai-naive-ui/naive-ui-formitemrow.md), [Tooltip](../tusen-ai-naive-ui/naive-ui-tooltip.md) |
| 0.17 | 1 | [ImageIcon](../ant-design-x/ant-design-x-imageicon.md) |
| 0.17 | 1 | [FilterButton](../tusen-ai-naive-ui/naive-ui-filterbutton.md) |
| 0.17 | 1 | [ToastPositioner](../mui-base-ui/base-ui-react-toastpositioner.md) |
| 0.18 | 6 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md), [PreviewCardPortal](../mui-base-ui/base-ui-react-previewcardportal.md), [TooltipPortal](../mui-base-ui/base-ui-react-tooltipportal.md) |
| 0.18 | 1 | [NzGraphDefs](ng-zorro-antd-nzgraphdefs.md) |
| 0.18 | 1 | [RadioButton](../ant-design-ant-design/antd-radiobutton.md) |
| 0.18 | 1 | [AnchorAdapter](../tusen-ai-naive-ui/naive-ui-anchoradapter.md) |
| 0.18 | 1 | [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) |
| 0.18 | 1 | [NzFormItemFeedbackIcon](ng-zorro-antd-nzformitemfeedbackicon.md) |
| 0.18 | 1 | [SelectionMenu](../tusen-ai-naive-ui/naive-ui-selectionmenu.md) |
| 0.18 | 1 | [NzTreeNodeIndents](ng-zorro-antd-nztreenodeindents.md) |
| 0.19 | 1 | [DropdownGroup](../tusen-ai-naive-ui/naive-ui-dropdowngroup.md) |
| 0.19 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.19 | 1 | [NzTableSorters](ng-zorro-antd-nztablesorters.md) |
| 0.19 | 1 | [Menu.Separator](../leboncoin-spark-web/spark-ui-components-menu-separator.md) |
| 0.19 | 1 | [PurePanel · antd](../ant-design-ant-design/antd-components-tour-purepanel-purepanel.md) |
| 0.19 | 1 | [CheckboxLabel](../leboncoin-spark-web/spark-ui-components-checkboxlabel.md) |
| 0.19 | 1 | [RatingGroupDemoCustom](../huntabyte-bits-ui/docs-ratinggroupdemocustom.md) |
| 0.19 | 1 | [BaseAnchor](../tusen-ai-naive-ui/naive-ui-baseanchor.md) |
| 0.20 | 1 | [NzEmptySimple](ng-zorro-antd-nzemptysimple.md) |
| 0.20 | 1 | [UploadProgress](../tusen-ai-naive-ui/naive-ui-uploadprogress.md) |
| 0.20 | 2 | [DatePickerSpreadPropsTest](../sveltejs-kit/tests-datepickerspreadpropstest.md), [TimeFieldSpreadPropsTest](../sveltejs-kit/tests-timefieldspreadpropstest.md) |
| 0.20 | 3 | [DateRangeFieldSpreadPropsTest](../sveltejs-kit/tests-daterangefieldspreadpropstest.md), [DateRangePickerSpreadPropsTest](../sveltejs-kit/tests-daterangepickerspreadpropstest.md), [TimeRangeFieldSpreadPropsTest](../sveltejs-kit/tests-timerangefieldspreadpropstest.md) |
| 0.20 | 1 | [AlertDialog.Portal](../leboncoin-spark-web/spark-ui-components-alertdialog-portal.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/resizable/resize-handles.component.ts`
- Read on 2026-12-02
- Fingerprint `3d25bdcf9c84`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
