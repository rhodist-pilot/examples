---
component: huntabyte/bits-ui#docs/src/lib/components/api-ref/props/props-table.svelte:PropsTable
name: PropsTable
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 61.01
dimensions:
  accessibility: 1
  api-design: 0.75
  code-quality: 0.9375
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.9838
  resilience: 0
  security: 0.8261
  testing: 0
  token-compliance: 1
  versioning: null
findings: 17
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - import-hygiene
  - input-documentation
  - no-raw-markup
  - pluralization
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/demos/context-menu-demo-nested.svelte:ContextMenuDemoNested
  - huntabyte/bits-ui#docs/src/lib/components/demos/dropdown-menu-demo-nested.svelte:DropdownMenuDemoNested
  - huntabyte/bits-ui#docs/src/lib/components/demos/accordion-demo.svelte:AccordionDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/combobox-demo.svelte:ComboboxDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/combobox-demo-auto-scroll-delay.svelte:ComboboxDemoAutoScrollDelay
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: bfaccd0cc71a
---

# PropsTable

[← all components](../../README.md) · 61.0 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title PropsTable
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["PropsTable"]{1.000, 1.000, 0.750, 0.000, 0.000, 0.984, 0.938, 1.000, 0.000, 0.000, 0.375, 0.826}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 2 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 3 | 75% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 98% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 6 of 7 | 83%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: props. |
| Raw markup | Security | 0% | The component never hands the renderer unsanitized text to interpret as markup. | Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 7 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

23 elements, nested 7 deep: 0 interactive, 6 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Table.Root                          when propData.length is true
├─ Table.Header
│  └─ Table.Row
│     ├─ Table.Head                 "Property"
│     ├─ Table.Head                 "Type"
│     ├─ Table.Head                 "Description"
│     └─ Table.Head                 "Details"
└─ Table.Body
   └─ Table.Row                     when propData is true
      ├─ Table.Cell
      │  ├─ Code                    text from computed
      │  ├─ PropsRequiredBadge      when p.required is true
      │  └─ PropsBindableBadge      when p.bindable is true
      ├─ Table.Cell
      │  └─ PropsTypeContent
      ├─ Table.Cell
      │  ├─ p
      │  └─ div
      │     └─ Code                 "Default:"
      │        ├─ span              name "——"  ·  when p.default is false  ·  aria-hidden="true"
      │        └─ span              name "undefined"  ·  when p.default is false
      └─ Table.Cell
         └─ PropsTypeContentMobile
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Table.Head** — Text written directly into the component, not through translation.
- (i) **Table.Head** — Text written directly into the component, not through translation.
- (i) **Table.Head** — Text written directly into the component, not through translation.
- (i) **Table.Head** — Text written directly into the component, not through translation.
- (i) **Code** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Code | `#lib/components/markdown/code.svelte` | _not audited_ |
| [PropsBindableBadge](docs-propsbindablebadge.md) | `./props-bindable-badge.svelte` | 50.5 |
| [PropsRequiredBadge](docs-propsrequiredbadge.md) | `./props-required-badge.svelte` | 50.5 |
| [PropsTypeContent](docs-propstypecontent.md) | `./props-type-content.svelte` | 65.2 |
| [PropsTypeContentMobile](docs-propstypecontentmobile.md) | `./props-type-content-mobile.svelte` | 56.4 |
| [Table.Body](../leboncoin-spark-web/spark-ui-components-table-body.md) | `#lib/components/ui/table/index.js` | 75.3 |
| [Table.Cell](../leboncoin-spark-web/spark-ui-components-table-cell.md) | `#lib/components/ui/table/index.js` | 75.2 |
| Table.Head | `#lib/components/ui/table/index.js` | _not audited_ |
| [Table.Header](../leboncoin-spark-web/spark-ui-components-table-header.md) | `#lib/components/ui/table/index.js` | 78.2 |
| Table.Root | `#lib/components/ui/table/index.js` | _not audited_ |
| Table.Row | `#lib/components/ui/table/index.js` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ApiSection](docs-apisection.md) | 59.9 |

## How it compares

```mermaid
quadrantChart
    title PropsTable
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PropsTable: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuDemoNested: [0.82, 0.11]
    DropdownMenuDemoNested: [0.31, 0.11]
    AccordionDemo: [0.22, 0.12]
    ComboboxDemo +1 tied: [0.20, 0.10]
    DataAttrsValueContentMobile: [0.11, 0.44]
    CssVarsDetailsMobile: [0.10, 0.69]
    DialogDemoNested: [0.10, 0.31]
    MenubarDemo: [0.08, 0.11]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.10 | 1 | [ContextMenuDemoNested](docs-contextmenudemonested.md) |
| 0.15 | 1 | [DropdownMenuDemoNested](docs-dropdownmenudemonested.md) |
| 0.16 | 1 | [AccordionDemo](docs-accordiondemo.md) |
| 0.16 | 2 | [ComboboxDemo](docs-comboboxdemo.md), [ComboboxDemoAutoScrollDelay](docs-comboboxdemoautoscrolldelay.md) |
| 0.17 | 1 | [DataAttrsValueContentMobile](docs-dataattrsvaluecontentmobile.md) |
| 0.17 | 1 | [CssVarsDetailsMobile](docs-cssvarsdetailsmobile.md) |
| 0.17 | 1 | [DialogDemoNested](docs-dialogdemonested.md) |
| 0.17 | 1 | [MenubarDemo](docs-menubardemo.md) |
| 0.18 | 1 | [TooltipDemoSkipDelay](docs-tooltipdemoskipdelay.md) |
| 0.18 | 1 | [DialogTooltipTest](../sveltejs-kit/tests-dialogtooltiptest.md) |
| 0.19 | 1 | [TooltipDemoDelayDuration](docs-tooltipdemodelayduration.md) |
| 0.19 | 1 | [TooltipDemoTether](docs-tooltipdemotether.md) |
| 0.19 | 1 | [DateRangePickerDemo](docs-daterangepickerdemo.md) |
| 0.20 | 1 | [DataAttrsTable](docs-dataattrstable.md) |
| 0.20 | 1 | [PropsTypeContentMobile](docs-propstypecontentmobile.md) |
| 0.20 | 1 | [CssVarsTable](docs-cssvarstable.md) |
| 0.20 | 1 | [ToolbarDemo](docs-toolbardemo.md) |
| 0.21 | 2 | [DataAttrsValueContent](docs-dataattrsvaluecontent.md), [PropsTypeContent](docs-propstypecontent.md) |
| 0.21 | 1 | [PopoverDemoHover](docs-popoverdemohover.md) |
| 0.21 | 1 | [AccordionDemoTransitions](docs-accordiondemotransitions.md) |
| 0.21 | 1 | [CommandGridDemo](docs-commandgriddemo.md) |
| 0.21 | 1 | [Toc](docs-toc.md) |
| 0.21 | 1 | [AccordionDemoHorizontalCards](docs-accordiondemohorizontalcards.md) |
| 0.22 | 2 | [DateRangeFieldDemo](docs-daterangefielddemo.md), [TimeRangeFieldDemo](docs-timerangefielddemo.md) |
| 0.22 | 1 | [CalendarDemoPresets](docs-calendardemopresets.md) |
| 0.22 | 1 | [MobileNav](docs-mobilenav.md) |
| 0.23 | 1 | [SliderInAccordionTest](../sveltejs-kit/tests-sliderinaccordiontest.md) |
| 0.23 | 2 | [AvatarDemoLinkPreview](docs-avatardemolinkpreview.md), [LinkPreviewDemo](docs-linkpreviewdemo.md) |
| 0.23 | 1 | [DialogDemo](docs-dialogdemo.md) |
| 0.23 | 1 | [AlertDialogDemo](docs-alertdialogdemo.md) |
| 0.23 | 1 | [MenubarMenuTest](../sveltejs-kit/tests-menubarmenutest.md) |
| 0.23 | 1 | [CommandRerenderTest](../sveltejs-kit/tests-commandrerendertest.md) |
| 0.23 | 2 | [MeterDemoCustom](docs-meterdemocustom.md), [ProgressDemoCustom](docs-progressdemocustom.md) |
| 0.23 | 1 | [DatePickerDemo](docs-datepickerdemo.md) |
| 0.24 | 1 | [AccordionDemoCustomItem](docs-accordiondemocustomitem.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/api-ref/props/props-table.svelte`
- Read on 2026-12-02
- Fingerprint `bfaccd0cc71a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
