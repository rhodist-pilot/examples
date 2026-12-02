---
component: NG-ZORRO/ng-zorro-antd#components/select/option-container.component.ts:NzOptionContainer
name: NzOptionContainer
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@vthinkxie"
ownerSource: codeowners
version: 22.2.1
score: 65.36
dimensions:
  accessibility: null
  api-design: 0.8381
  code-quality: 0.925
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.3697
  resilience: 0.75
  security: 1
  testing: 0.3692
  token-compliance: 1
  versioning: 1
findings: 19
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - few-inputs
  - import-hygiene
  - input-documentation
  - interaction-tests
  - light-dependencies
  - pluralization
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/select/option-item.component.ts:NzOptionItem
  - NG-ZORRO/ng-zorro-antd#components/select/select-top-control.component.ts:NzSelectTopControl
  - NG-ZORRO/ng-zorro-antd#components/check-list/check-list.component.ts:NzCheckList
  - NG-ZORRO/ng-zorro-antd#components/pagination/pagination-default.component.ts:NzPaginationDefault
  - NG-ZORRO/ng-zorro-antd#components/table/src/table/table-inner-default.component.ts:NzTableInnerDefault
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 521daf7bd95c
---

# NzOptionContainer

[← all components](../../README.md) · 65.4 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@vthinkxie](https://github.com/vthinkxie) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzOptionContainer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzOptionContainer"]{1.000, 0.838, 0.000, 0.369, 0.370, 0.925, 1.000, 0.000, 0.750, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 84% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 37%, below threshold |
| Performance | 0.05 | 60% | 1 of 5 | 37%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 93% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 2 of 3 | 75% |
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
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: notFoundContent, menuItemSelectedIcon, dropdownRender, activatedValue, listOfSelectedValue, compareWith, mode, matchWidth, itemSize, maxItemLength, isMaxMultipleCountReached, listOfContainerItem, onItemClick, onScrollToBottom. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 132082 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Dependency weight | Performance | 35% | The component delivers little code from outside its own repository. | The component delivers 181.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Compressed bundle size | Performance | 43% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 21936 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input count | API Design | 60% | The component takes few enough inputs to be understood at a glance. | The component takes 14 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 4 deep: 0 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-option-container
└─ div
   ├─ div                          when listOfContainerItem is empty
   │  └─ nz-embed-empty
   └─ cdk-virtual-scroll-viewport
      ├─ nz-option-item-group      when item.type is 'group'
      └─ nz-option-item            when item.type is not 'group' and item.type is 'item'
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-option-container** — Rhodist could not tell what kind of element \<nz-option-container> is.
- (~) **nz-embed-empty** — Rhodist could not tell what kind of element \<nz-embed-empty> is.
- (~) **cdk-virtual-scroll-viewport** — Rhodist could not tell what kind of element \<cdk-virtual-scroll-viewport> is.
- (~) **nz-option-item-group** — Rhodist could not tell what kind of element \<nz-option-item-group> is.
- (~) **nz-option-item** — Rhodist could not tell what kind of element \<nz-option-item> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzOptionContainer
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzOptionContainer: [0.93, 0.50] radius: 8, color: #1a7f37
    NzOptionItem: [0.82, 0.46]
    NzSelectTopControl: [0.29, 0.46]
    NzCheckList: [0.20, 0.67]
    NzPaginationDefault: [0.14, 0.51]
    NzTableInnerDefault: [0.13, 0.75]
    NgAntdColorPreset: [0.11, 0.68]
    NzCascaderOption: [0.11, 0.90]
    NzSelectItem: [0.08, 0.68]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.35 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.40 | 1 | [NzSelectTopControl](ng-zorro-antd-nzselecttopcontrol.md) |
| 0.40 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.41 | 1 | [NzPaginationDefault](ng-zorro-antd-nzpaginationdefault.md) |
| 0.41 | 1 | [NzTableInnerDefault](ng-zorro-antd-nztableinnerdefault.md) |
| 0.41 | 1 | [NgAntdColorPreset](ng-zorro-antd-ngantdcolorpreset.md) |
| 0.41 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.41 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.42 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.42 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.42 | 1 | [Picker](ng-zorro-antd-picker.md) |
| 0.42 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.42 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.43 | 1 | [Slider](ng-zorro-antd-slider.md) |
| 0.43 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.43 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.43 | 1 | [NzPagination](ng-zorro-antd-nzpagination.md) |
| 0.43 | 1 | [Rate](../ant-design-ant-design/antd-rate.md) |
| 0.43 | 1 | [NzSelectArrow](ng-zorro-antd-nzselectarrow.md) |
| 0.43 | 1 | [NzPaginationOptions](ng-zorro-antd-nzpaginationoptions.md) |
| 0.43 | 1 | [NzTableSorters](ng-zorro-antd-nztablesorters.md) |
| 0.44 | 1 | [NzList](ng-zorro-antd-nzlist.md) |
| 0.44 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.44 | 1 | [NgAntdColorPicker](ng-zorro-antd-ngantdcolorpicker.md) |
| 0.44 | 1 | [NzSubmenuNoneInlineChild](ng-zorro-antd-nzsubmenunoneinlinechild.md) |
| 0.44 | 1 | [NzThSelection](ng-zorro-antd-nzthselection.md) |
| 0.45 | 1 | [NzBadgeSup](ng-zorro-antd-nzbadgesup.md) |
| 0.45 | 1 | [HookModal](../ant-design-ant-design/antd-hookmodal.md) |
| 0.45 | 1 | [Composite](../floating-ui-floating-ui/floating-ui-react-composite.md) |
| 0.45 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.45 | 1 | [NzColorBlock](ng-zorro-antd-nzcolorblock.md) |
| 0.45 | 1 | [Form.List](../ant-design-ant-design/antd-form-list.md) |
| 0.45 | 1 | [StatusProvider](../ant-design-ant-design/antd-statusprovider.md) |
| 0.45 | 1 | [NzColorPicker](ng-zorro-antd-nzcolorpicker.md) |
| 0.45 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.45 | 2 | [NzSliderMarks](ng-zorro-antd-nzslidermarks.md), [NzSliderStep](ng-zorro-antd-nzsliderstep.md) |
| 0.45 | 1 | [NzTreeIndent](ng-zorro-antd-nztreeindent.md) |
| 0.45 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.45 | 1 | [ComponentsScreen](../leboncoin-spark-android/spark-catalog-componentsscreen.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/select/option-container.component.ts`
- Read on 2026-12-02
- Fingerprint `521daf7bd95c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
