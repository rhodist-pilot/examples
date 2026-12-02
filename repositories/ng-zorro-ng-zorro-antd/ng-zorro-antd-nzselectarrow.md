---
component: NG-ZORRO/ng-zorro-antd#components/select/select-arrow.component.ts:NzSelectArrow
name: NzSelectArrow
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@vthinkxie"
ownerSource: codeowners
version: 22.2.1
score: 67.03
dimensions:
  accessibility: null
  api-design: 0.75
  code-quality: 0.9167
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.5952
  resilience: 0.5
  security: 1
  testing: 0.48
  token-compliance: 1
  versioning: 1
findings: 17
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
  - translatable-text
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/tree/tree-indent.component.ts:NzTreeIndent
  - NG-ZORRO/ng-zorro-antd#components/table/src/addon/sorters.component.ts:NzTableSorters
  - NG-ZORRO/ng-zorro-antd#components/slider/marks.component.ts:NzSliderMarks
  - NG-ZORRO/ng-zorro-antd#components/slider/step.component.ts:NzSliderStep
  - NG-ZORRO/ng-zorro-antd#components/badge/badge-sup.component.ts:NzBadgeSup
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: de4c48b6c81f
---

# NzSelectArrow

[← all components](../../README.md) · 67.0 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@vthinkxie](https://github.com/vthinkxie) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzSelectArrow
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzSelectArrow"]{1.000, 0.750, 0.000, 0.480, 0.595, 0.917, 1.000, 0.000, 0.500, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 75% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 48%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: listOfValue, loading, search, showArrow, isMaxMultipleCountSet, suffixIcon, feedbackIcon, nzMaxMultipleCount. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default, loading. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 1 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Typed inputs | API Design | 38% | Every input declares its type. | Add types to every public input. Untyped: loading, search, showArrow, isMaxMultipleCountSet, nzMaxMultipleCount. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 26% | Raw bundle is 38026 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 2 deep: 0 interactive, 5 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-select-arrow
├─ span          name "/"  ·  when isMaxMultipleCountSet is true
├─ nz-icon       when loading is true
├─ nz-icon       when search is true
├─ nz-icon       when search is false
└─ nz-icon       when showArrow is false or suffixIcon is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-select-arrow** — Rhodist could not tell what kind of element \<nz-select-arrow> is.
- (i) **span** — Text written directly into the component, not through translation.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzSelectArrow
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzSelectArrow: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTreeIndent: [0.82, 0.70]
    NzTableSorters: [0.71, 0.23]
    NzSliderMarks +1 tied: [0.64, 0.60]
    NzBadgeSup: [0.46, 0.68]
    NzTreeNodeIndents: [0.29, 0.64]
    NzResizeHandles: [0.20, 0.65]
    NzCardMeta: [0.09, 0.90]
    NzSelectItem: [0.08, 0.53]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [NzTreeIndent](ng-zorro-antd-nztreeindent.md) |
| 0.24 | 1 | [NzTableSorters](ng-zorro-antd-nztablesorters.md) |
| 0.25 | 2 | [NzSliderMarks](ng-zorro-antd-nzslidermarks.md), [NzSliderStep](ng-zorro-antd-nzsliderstep.md) |
| 0.26 | 1 | [NzBadgeSup](ng-zorro-antd-nzbadgesup.md) |
| 0.28 | 1 | [NzTreeNodeIndents](ng-zorro-antd-nztreenodeindents.md) |
| 0.29 | 1 | [NzResizeHandles](ng-zorro-antd-nzresizehandles.md) |
| 0.29 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.30 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.30 | 1 | [NzStatisticContentValue](ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.30 | 1 | [NzTableTitleFooter](ng-zorro-antd-nztabletitlefooter.md) |
| 0.31 | 1 | [Form.List](../ant-design-ant-design/antd-form-list.md) |
| 0.31 | 2 | [NzTabAddButton](ng-zorro-antd-nztabaddbutton.md), [NzTabCloseButton](ng-zorro-antd-nztabclosebutton.md) |
| 0.31 | 1 | [NzOptionItemGroup](ng-zorro-antd-nzoptionitemgroup.md) |
| 0.31 | 1 | [NzStatistic](ng-zorro-antd-nzstatistic.md) |
| 0.31 | 1 | [NzTreeNodeBuiltinCheckbox](ng-zorro-antd-nztreenodebuiltincheckbox.md) |
| 0.32 | 1 | [Skeleton.Rectangle](../leboncoin-spark-web/spark-ui-components-skeleton-rectangle.md) |
| 0.32 | 1 | [Rate](../ant-design-ant-design/antd-rate.md) |
| 0.32 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.32 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.32 | 1 | [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) |
| 0.32 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.32 | 1 | [NzCheckboxGroup](ng-zorro-antd-nzcheckboxgroup.md) |
| 0.32 | 1 | [NzTableInnerDefault](ng-zorro-antd-nztableinnerdefault.md) |
| 0.32 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.32 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.32 | 1 | [Rect](../tusen-ai-naive-ui/naive-ui-rect.md) |
| 0.32 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.32 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.32 | 1 | [WaRelativeTime](../shoelace-style-webawesome/awesome-me-webawesome-warelativetime.md) |
| 0.32 | 1 | [Skeleton.Circle](../leboncoin-spark-web/spark-ui-components-skeleton-circle.md) |
| 0.33 | 1 | [CssVarsTable](../huntabyte-bits-ui/docs-cssvarstable.md) |
| 0.33 | 1 | [FilterButton](../tusen-ai-naive-ui/naive-ui-filterbutton.md) |
| 0.33 | 1 | [NzAnchorLink](ng-zorro-antd-nzanchorlink.md) |
| 0.33 | 1 | [NzDivider](ng-zorro-antd-nzdivider.md) |
| 0.33 | 4 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/select/select-arrow.component.ts`
- Read on 2026-12-02
- Fingerprint `de4c48b6c81f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
