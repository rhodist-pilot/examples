---
component: NG-ZORRO/ng-zorro-antd#components/slider/marks.component.ts:NzSliderMarks
name: NzSliderMarks
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@simplejason"
ownerSource: codeowners
version: 22.2.1
score: 70.56
dimensions:
  accessibility: null
  api-design: 0.9
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.8754
  resilience: 0.5
  security: 1
  testing: 0.48
  token-compliance: 1
  versioning: 1
findings: 15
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
  - pluralization
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/slider/step.component.ts:NzSliderStep
  - NG-ZORRO/ng-zorro-antd#components/tree/tree-indent.component.ts:NzTreeIndent
  - NG-ZORRO/ng-zorro-antd#components/table/src/addon/sorters.component.ts:NzTableSorters
  - NG-ZORRO/ng-zorro-antd#components/tree-view/indent.ts:NzTreeNodeIndents
  - NG-ZORRO/ng-zorro-antd#components/resizable/resize-handles.component.ts:NzResizeHandles
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 5c2e3047481f
---

# NzSliderMarks

[← all components](../../README.md) · 70.6 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@simplejason](https://github.com/simplejason) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzSliderMarks
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzSliderMarks"]{1.000, 0.900, 0.000, 0.480, 0.875, 0.938, 1.000, 0.000, 0.500, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 90% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 48%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 88% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: lowerBound, upperBound, marksArray, min, max, vertical, included, reverse. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-slider-marks
└─ span
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-slider-marks** — Rhodist could not tell what kind of element \<nz-slider-marks> is.

## What it is built on

This component renders no other component.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [NzSliderStep](ng-zorro-antd-nzsliderstep.md) | identical |

## How it compares

```mermaid
quadrantChart
    title NzSliderMarks
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzSliderMarks +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTreeIndent: [0.82, 0.57]
    NzTableSorters: [0.58, 0.10]
    NzTreeNodeIndents: [0.38, 0.52]
    NzResizeHandles: [0.30, 0.56]
    UploadProgress: [0.12, 0.21]
    NzTreeNodeBuiltinCheckbox: [0.11, 0.42]
    NzTreeDropIndicator: [0.10, 0.71]
    NzSelectArrow: [0.08, 0.35]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [NzSliderStep](ng-zorro-antd-nzsliderstep.md) |
| 0.16 | 1 | [NzTreeIndent](ng-zorro-antd-nztreeindent.md) |
| 0.19 | 1 | [NzTableSorters](ng-zorro-antd-nztablesorters.md) |
| 0.21 | 1 | [NzTreeNodeIndents](ng-zorro-antd-nztreenodeindents.md) |
| 0.22 | 1 | [NzResizeHandles](ng-zorro-antd-nzresizehandles.md) |
| 0.24 | 1 | [UploadProgress](../tusen-ai-naive-ui/naive-ui-uploadprogress.md) |
| 0.24 | 1 | [NzTreeNodeBuiltinCheckbox](ng-zorro-antd-nztreenodebuiltincheckbox.md) |
| 0.24 | 1 | [NzTreeDropIndicator](ng-zorro-antd-nztreedropindicator.md) |
| 0.25 | 1 | [NzSelectArrow](ng-zorro-antd-nzselectarrow.md) |
| 0.25 | 1 | [Cell](../tusen-ai-naive-ui/naive-ui-cell.md) |
| 0.25 | 1 | [TransferList · naive-ui](../tusen-ai-naive-ui/naive-ui-src-legacy-transfer-src-transferlist-transferlist.md) |
| 0.25 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.26 | 1 | [Rate](../ant-design-ant-design/antd-rate.md) |
| 0.26 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.27 | 1 | [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) |
| 0.27 | 1 | [Skeleton](../tusen-ai-naive-ui/naive-ui-skeleton.md) |
| 0.27 | 1 | [NzStatisticContentValue](ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.27 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.27 | 1 | [FilterButton](../tusen-ai-naive-ui/naive-ui-filterbutton.md) |
| 0.27 | 1 | [DropdownGroup](../tusen-ai-naive-ui/naive-ui-dropdowngroup.md) |
| 0.28 | 1 | [MotionWrapper](../tusen-ai-naive-ui/naive-ui-motionwrapper.md) |
| 0.28 | 1 | [NzTableInnerDefault](ng-zorro-antd-nztableinnerdefault.md) |
| 0.28 | 1 | [AnchorAdapter](../tusen-ai-naive-ui/naive-ui-anchoradapter.md) |
| 0.28 | 6 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md), [PreviewCardPortal](../mui-base-ui/base-ui-react-previewcardportal.md), [TooltipPortal](../mui-base-ui/base-ui-react-tooltipportal.md) |
| 0.28 | 1 | [PurePanel](../ant-design-ant-design/antd-components-float-button-purepanel-purepanel.md) |
| 0.28 | 1 | [SortButton](../tusen-ai-naive-ui/naive-ui-sortbutton.md) |
| 0.28 | 1 | [TransferList · naive-ui](../tusen-ai-naive-ui/naive-ui-src-transfer-src-transferlist-transferlist.md) |
| 0.28 | 1 | [TsConfigProvider](../tusen-ai-naive-ui/naive-ui-tusimple-theme-tsconfigprovider.md) |
| 0.28 | 1 | [RadioButton](../ant-design-ant-design/antd-radiobutton.md) |
| 0.28 | 1 | [NzTextareaCount](ng-zorro-antd-nztextareacount.md) |
| 0.28 | 1 | [MenuItemIndicator](../radix-ui-primitives/radix-ui-react-menu-menuitemindicator.md) |
| 0.28 | 1 | [NzFormItemFeedbackIcon](ng-zorro-antd-nzformitemfeedbackicon.md) |
| 0.28 | 1 | [NzTabBody](ng-zorro-antd-nztabbody.md) |
| 0.28 | 1 | [ImageIcon](../ant-design-x/ant-design-x-imageicon.md) |
| 0.28 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/slider/marks.component.ts`
- Read on 2026-12-02
- Fingerprint `5c2e3047481f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
