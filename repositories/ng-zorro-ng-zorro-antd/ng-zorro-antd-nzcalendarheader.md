---
component: NG-ZORRO/ng-zorro-antd#components/calendar/calendar-header.component.ts:NzCalendarHeader
name: NzCalendarHeader
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@wenqi73"
ownerSource: codeowners
version: 22.2.1
score: 62.05
dimensions:
  accessibility: null
  api-design: 0.869
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.337
  resilience: 0.2857
  security: 1
  testing: 0.3077
  token-compliance: 1
  versioning: 1
findings: 21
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
  - interaction-tests
  - loading-state-handling
  - pluralization
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - translatable-text
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/tree-view/checkbox.ts:NzTreeNodeCheckbox
  - NG-ZORRO/ng-zorro-antd#components/badge/ribbon.component.ts:NzRibbon
  - NG-ZORRO/ng-zorro-antd#components/select/select-item.component.ts:NzSelectItem
  - NG-ZORRO/ng-zorro-antd#components/cascader/cascader-option.component.ts:NzCascaderOption
  - NG-ZORRO/ng-zorro-antd#components/color-picker/src/components/picker.component.ts:Picker
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 41fc1ad71421
---

# NzCalendarHeader

[← all components](../../README.md) · 62.0 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@wenqi73](https://github.com/wenqi73) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzCalendarHeader
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzCalendarHeader"]{1.000, 0.869, 0.000, 0.308, 0.337, 0.938, 1.000, 0.000, 0.286, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 87% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 31%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 34%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 29%, below threshold |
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
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: mode, fullscreen, activeDate, nzCustomHeader, onModeChange, onYearChange, onMonthChange. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 260642 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 38717 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 2 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 6 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

9 elements, nested 4 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-calendar-header
└─ div                when nzCustomHeader is false
   ├─ nz-select
   │  └─ nz-option
   ├─ nz-select       when mode is 'month'
   │  └─ nz-option
   └─ nz-radio-group
      ├─ label        name "Calendar.lang.month"
      └─ label        name "Calendar.lang.year"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-calendar-header** — Rhodist could not tell what kind of element \<nz-calendar-header> is.
- (~) **nz-select** — Rhodist could not tell what kind of element \<nz-select> is.
- (~) **nz-option** — Rhodist could not tell what kind of element \<nz-option> is.
- (~) **nz-select** — Rhodist could not tell what kind of element \<nz-select> is.
- (~) **nz-option** — Rhodist could not tell what kind of element \<nz-option> is.
- (~) **nz-radio-group** — Rhodist could not tell what kind of element \<nz-radio-group> is.
- (i) **label** — Text written directly into the component, not through translation.
- (i) **label** — Text written directly into the component, not through translation.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzCalendarHeader
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzCalendarHeader: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTreeNodeCheckbox: [0.82, 0.87]
    NzRibbon: [0.77, 0.90]
    NzSelectItem: [0.75, 0.68]
    NzCascaderOption: [0.41, 0.80]
    Picker: [0.38, 0.65]
    NzFormLabel: [0.24, 0.56]
    NzSider: [0.24, 0.61]
    NzTreeNodeOption: [0.08, 0.89]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.39 | 1 | [NzTreeNodeCheckbox](ng-zorro-antd-nztreenodecheckbox.md) |
| 0.39 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.39 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.40 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.40 | 1 | [Picker](ng-zorro-antd-picker.md) |
| 0.40 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.40 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.41 | 1 | [NzTreeNodeOption](ng-zorro-antd-nztreenodeoption.md) |
| 0.41 | 1 | [NzCheckboxGroup](ng-zorro-antd-nzcheckboxgroup.md) |
| 0.41 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.41 | 1 | [NzStep](ng-zorro-antd-nzstep.md) |
| 0.41 | 1 | [NzTreeNodeIndents](ng-zorro-antd-nztreenodeindents.md) |
| 0.42 | 1 | [NzSplitter](ng-zorro-antd-nzsplitter.md) |
| 0.42 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.42 | 1 | [NzColorFormat](ng-zorro-antd-nzcolorformat.md) |
| 0.42 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.42 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.42 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.42 | 1 | [NgAntdColorPreset](ng-zorro-antd-ngantdcolorpreset.md) |
| 0.42 | 1 | [TooltipDemoSkipDelay](../huntabyte-bits-ui/docs-tooltipdemoskipdelay.md) |
| 0.42 | 1 | [NzFormControl](ng-zorro-antd-nzformcontrol.md) |
| 0.43 | 1 | [NzSubMenuTitle](ng-zorro-antd-nzsubmenutitle.md) |
| 0.43 | 1 | [Popover](../ant-design-ant-design/antd-popover.md) |
| 0.43 | 1 | [NzTableSorters](ng-zorro-antd-nztablesorters.md) |
| 0.43 | 1 | [HookModal](../ant-design-ant-design/antd-hookmodal.md) |
| 0.43 | 1 | [NzStatisticContentValue](ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.43 | 1 | [ConfiguredBottomSheet](../leboncoin-spark-android/spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-configuredbottomsheet.md) |
| 0.43 | 1 | [NzBadgeSup](ng-zorro-antd-nzbadgesup.md) |
| 0.43 | 1 | [Typography.Text](../ant-design-ant-design/antd-typography-text.md) |
| 0.43 | 1 | [ResizableTableContainer](../leboncoin-spark-web/spark-ui-components-resizabletablecontainer.md) |
| 0.43 | 1 | [WaRelativeTime](../shoelace-style-webawesome/awesome-me-webawesome-warelativetime.md) |
| 0.43 | 1 | [NzColorBlock](ng-zorro-antd-nzcolorblock.md) |
| 0.43 | 1 | [SimpleTabs](../tailwindlabs-headlessui/playground-vue-simpletabs.md) |
| 0.43 | 1 | [NzCountdown](ng-zorro-antd-nzcountdown.md) |
| 0.43 | 1 | [TooltipDemoDelayDuration](../huntabyte-bits-ui/docs-tooltipdemodelayduration.md) |
| 0.43 | 1 | [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.43 | 1 | [ColorPickerPanel](../ant-design-ant-design/antd-colorpickerpanel.md) |
| 0.43 | 1 | [NzSelectArrow](ng-zorro-antd-nzselectarrow.md) |
| 0.44 | 1 | [Combobox](../huntabyte-bits-ui/docs-combobox.md) |
| 0.44 | 1 | [Footer](ng-zorro-antd-footer.md) |

## Where these numbers came from

- Source: `components/calendar/calendar-header.component.ts`
- Read on 2026-12-02
- Fingerprint `41fc1ad71421`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
