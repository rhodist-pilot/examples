---
component: NG-ZORRO/ng-zorro-antd#components/table/src/addon/selection.component.ts:NzTableSelection
name: NzTableSelection
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 22.2.1
score: 67.85
dimensions:
  accessibility: 1
  api-design: 0.75
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0.8
  performance: 0.4805
  resilience: 0.5
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 18
failing:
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
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - NG-ZORRO/ng-zorro-antd#components/cron-expression/cron-expression-preview.component.ts:NzCronExpressionPreview
  - NG-ZORRO/ng-zorro-antd#components/color-picker/src/ng-antd-color-preset.component.ts:NgAntdColorPreset
  - NG-ZORRO/ng-zorro-antd#components/tree/tree-indent.component.ts:NzTreeIndent
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/fixed-widgets/fixed-widgets.component.ts:FixedWidgets
  - NG-ZORRO/ng-zorro-antd#components/table/src/addon/sorters.component.ts:NzTableSorters
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e5ff3aa70dab
---

# NzTableSelection

[← all components](../../README.md) · 67.8 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title NzTableSelection
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzTableSelection"]{1.000, 1.000, 0.750, 0.000, 0.000, 0.480, 0.938, 1.000, 0.800, 0.500, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 3 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 75% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 48%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: listOfSelections, checked, disabled, indeterminate, label, showCheckbox, showRowSelection, onCheckedChange. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 143107 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Typed inputs | API Design | 38% | Every input declares its type. | Add types to every public input. Untyped: checked, disabled, indeterminate, showCheckbox, showRowSelection. |
| Compressed bundle size | Performance | 47% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 21167 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

8 elements, nested 5 deep: 1 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-table-selection
├─ label                when showCheckbox is true  ·  aria-label="(dynamic)"
└─ div                  when showRowSelection is true
   ├─ span
   │  └─ nz-icon
   └─ nz-dropdown-menu
      └─ ul
         └─ li          text from prop
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-table-selection** — Rhodist could not tell what kind of element \<nz-table-selection> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-dropdown-menu** — Rhodist could not tell what kind of element \<nz-dropdown-menu> is.
- (!) **li** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzTableSelection
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzTableSelection: [0.93, 0.50] radius: 8, color: #1a7f37
    NzCronExpressionPreview: [0.82, 0.51]
    NgAntdColorPreset: [0.77, 0.53]
    NzTreeIndent: [0.47, 0.61]
    FixedWidgets: [0.45, 0.62]
    NzTableSorters: [0.45, 0.35]
    Combobox: [0.42, 0.10]
    NzSliderMarks +1 tied: [0.09, 0.58]
    NzPaginationSimple: [0.08, 0.64]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.36 | 1 | [NzCronExpressionPreview](ng-zorro-antd-nzcronexpressionpreview.md) |
| 0.36 | 1 | [NgAntdColorPreset](ng-zorro-antd-ngantdcolorpreset.md) |
| 0.37 | 1 | [NzTreeIndent](ng-zorro-antd-nztreeindent.md) |
| 0.37 | 1 | [FixedWidgets](ng-zorro-antd-fixedwidgets.md) |
| 0.37 | 1 | [NzTableSorters](ng-zorro-antd-nztablesorters.md) |
| 0.38 | 1 | [Combobox](../huntabyte-bits-ui/docs-combobox.md) |
| 0.39 | 2 | [NzSliderMarks](ng-zorro-antd-nzslidermarks.md), [NzSliderStep](ng-zorro-antd-nzsliderstep.md) |
| 0.39 | 1 | [NzPaginationSimple](ng-zorro-antd-nzpaginationsimple.md) |
| 0.39 | 1 | [NzListItemActions](ng-zorro-antd-nzlistitemactions.md) |
| 0.39 | 1 | [Slider](ng-zorro-antd-slider.md) |
| 0.40 | 1 | [NzTableFilter](ng-zorro-antd-nztablefilter.md) |
| 0.40 | 1 | [NzSelectArrow](ng-zorro-antd-nzselectarrow.md) |
| 0.40 | 1 | [NzTableInnerDefault](ng-zorro-antd-nztableinnerdefault.md) |
| 0.40 | 1 | [NzPaginationDefault](ng-zorro-antd-nzpaginationdefault.md) |
| 0.41 | 1 | [NzTreeNodeIndents](ng-zorro-antd-nztreenodeindents.md) |
| 0.41 | 1 | [TooltipDemoSkipDelay](../huntabyte-bits-ui/docs-tooltipdemoskipdelay.md) |
| 0.41 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.41 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.41 | 1 | [Side](ng-zorro-antd-side.md) |
| 0.41 | 1 | [ColorPresets](../ant-design-ant-design/antd-colorpresets.md) |
| 0.41 | 1 | [NzBadgeSup](ng-zorro-antd-nzbadgesup.md) |
| 0.41 | 1 | [SimpleTabs](../tailwindlabs-headlessui/playground-vue-simpletabs.md) |
| 0.41 | 1 | [AccordionHiddenUntilFoundTest](../sveltejs-kit/tests-accordionhiddenuntilfoundtest.md) |
| 0.41 | 1 | [NzCard](ng-zorro-antd-nzcard.md) |
| 0.41 | 1 | [Statistic](../tusen-ai-naive-ui/naive-ui-statistic.md) |
| 0.42 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.42 | 1 | [A11yReport](../leboncoin-spark-web/spark-a11yreport.md) |
| 0.42 | 1 | [NgAntdColorPicker](ng-zorro-antd-ngantdcolorpicker.md) |
| 0.42 | 1 | [Menu.LinkItem](../leboncoin-spark-web/spark-ui-components-menu-linkitem.md) |
| 0.42 | 1 | [AccordionMultiHiddenUntilFoundTest](../sveltejs-kit/tests-accordionmultihiddenuntilfoundtest.md) |
| 0.42 | 1 | [DropdownMultipleField](../leboncoin-spark-web/spark-dropdownmultiplefield.md) |
| 0.42 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.42 | 2 | [MeterDemoCustom](../huntabyte-bits-ui/docs-meterdemocustom.md), [ProgressDemoCustom](../huntabyte-bits-ui/docs-progressdemocustom.md) |
| 0.42 | 1 | [ApiSection](../huntabyte-bits-ui/docs-apisection.md) |
| 0.42 | 1 | [CheckboxGroup](../leboncoin-spark-web/spark-ui-components-checkboxgroup.md) |
| 0.42 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.42 | 1 | [AccordionDemoCustomItem](../huntabyte-bits-ui/docs-accordiondemocustomitem.md) |
| 0.42 | 1 | [TooltipDemoDelayDuration](../huntabyte-bits-ui/docs-tooltipdemodelayduration.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/table/src/addon/selection.component.ts`
- Read on 2026-12-02
- Fingerprint `e5ff3aa70dab`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
