---
component: NG-ZORRO/ng-zorro-antd#components/badge/badge-sup.component.ts:NzBadgeSup
name: NzBadgeSup
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@hsuanxyz"
ownerSource: codeowners
version: 22.2.1
score: 72.35
dimensions:
  accessibility: null
  api-design: 0.7778
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 1
  performance: 0.8534
  resilience: 0.2778
  security: 1
  testing: 0.48
  token-compliance: 1
  versioning: 1
findings: 16
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - import-hygiene
  - input-defaults
  - input-documentation
  - state-coverage
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/badge/badge.component.ts:NzBadge
  - NG-ZORRO/ng-zorro-antd#components/table/src/addon/sorters.component.ts:NzTableSorters
  - NG-ZORRO/ng-zorro-antd#components/select/select-arrow.component.ts:NzSelectArrow
  - NG-ZORRO/ng-zorro-antd#components/statistic/statistic-content-value.component.ts:NzStatisticContentValue
  - NG-ZORRO/ng-zorro-antd#components/form/form-label.component.ts:NzFormLabel
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 1bea42327486
---

# NzBadgeSup

[← all components](../../README.md) · 72.3 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@hsuanxyz](https://github.com/hsuanxyz) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzBadgeSup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzBadgeSup"]{1.000, 0.778, 0.000, 0.480, 0.853, 0.938, 1.000, 1.000, 0.278, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 78% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 48%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 85% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 2 of 2 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 28%, below threshold |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzOffset, nzTitle, nzStyle, nzDot, nzOverflowCount, nzCount, nzSize, isPresetColor, nzColor. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input defaults | API Design | 56% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Typed inputs | API Design | 67% | Every input declares its type. | Add types to every public input. Untyped: nzDot, nzOverflowCount, isPresetColor. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-badge-sup
└─ span       when count is at most nzOverflowCount
   └─ p       text from prop  ·  when nzDot is false and countArray[i] is provided
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-badge-sup** — Rhodist could not tell what kind of element \<nz-badge-sup> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzBadgeSup
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzBadgeSup: [0.93, 0.50] radius: 8, color: #1a7f37
    NzBadge: [0.82, 0.46]
    NzTableSorters: [0.67, 0.10]
    NzSelectArrow: [0.55, 0.31]
    NzStatisticContentValue: [0.42, 0.43]
    NzFormLabel: [0.40, 0.17]
    NzTreeIndent: [0.23, 0.48]
    NzSiderTrigger: [0.16, 0.57]
    Row: [0.08, 0.74]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [NzBadge](ng-zorro-antd-nzbadge.md) |
| 0.26 | 1 | [NzTableSorters](ng-zorro-antd-nztablesorters.md) |
| 0.26 | 1 | [NzSelectArrow](ng-zorro-antd-nzselectarrow.md) |
| 0.27 | 1 | [NzStatisticContentValue](ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.27 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.27 | 1 | [NzTreeIndent](ng-zorro-antd-nztreeindent.md) |
| 0.28 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.28 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.28 | 1 | [NzCheckboxGroup](ng-zorro-antd-nzcheckboxgroup.md) |
| 0.28 | 1 | [Time](../tusen-ai-naive-ui/naive-ui-time.md) |
| 0.28 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.28 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.28 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.29 | 2 | [NzSliderMarks](ng-zorro-antd-nzslidermarks.md), [NzSliderStep](ng-zorro-antd-nzsliderstep.md) |
| 0.29 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.29 | 1 | [NzTableTitleFooter](ng-zorro-antd-nztabletitlefooter.md) |
| 0.29 | 1 | [NzAnchorLink](ng-zorro-antd-nzanchorlink.md) |
| 0.29 | 1 | [DropdownGroup](../tusen-ai-naive-ui/naive-ui-dropdowngroup.md) |
| 0.30 | 2 | [NzTabAddButton](ng-zorro-antd-nztabaddbutton.md), [NzTabCloseButton](ng-zorro-antd-nztabclosebutton.md) |
| 0.30 | 1 | [NzTreeNodeBuiltinCheckbox](ng-zorro-antd-nztreenodebuiltincheckbox.md) |
| 0.30 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.30 | 1 | [NzTreeNodeTitle](ng-zorro-antd-nztreenodetitle.md) |
| 0.30 | 1 | [NzOptionItemGroup](ng-zorro-antd-nzoptionitemgroup.md) |
| 0.30 | 1 | [LoadingBarProvider](../tusen-ai-naive-ui/naive-ui-loadingbarprovider.md) |
| 0.30 | 1 | [Skeleton.Rectangle](../leboncoin-spark-web/spark-ui-components-skeleton-rectangle.md) |
| 0.30 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.30 | 1 | [MenuItemIndicator](../radix-ui-primitives/radix-ui-react-menu-menuitemindicator.md) |
| 0.31 | 1 | [Rect](../tusen-ai-naive-ui/naive-ui-rect.md) |
| 0.31 | 1 | [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) |
| 0.31 | 1 | [NzFormItemFeedbackIcon](ng-zorro-antd-nzformitemfeedbackicon.md) |
| 0.31 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.31 | 1 | [Cell](../tusen-ai-naive-ui/naive-ui-cell.md) |
| 0.31 | 1 | [PurePanel](../ant-design-ant-design/antd-components-modal-purepanel-purepanel.md) |
| 0.31 | 1 | [SelectionMenu](../tusen-ai-naive-ui/naive-ui-selectionmenu.md) |
| 0.31 | 1 | [Typography.Title](../ant-design-ant-design/antd-typography-title.md) |
| 0.31 | 1 | [NScrollbar](../tusen-ai-naive-ui/naive-ui-nscrollbar.md) |
| 0.31 | 1 | [CommandRerenderTest](../sveltejs-kit/tests-commandrerendertest.md) |
| 0.31 | 1 | [NzTreeNodeIndents](ng-zorro-antd-nztreenodeindents.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/badge/badge-sup.component.ts`
- Read on 2026-12-02
- Fingerprint `1bea42327486`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
