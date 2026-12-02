---
component: huntabyte/bits-ui#docs/src/lib/components/demos/context-menu-demo-nested.svelte:ContextMenuDemoNested
name: ContextMenuDemoNested
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 54.1
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.9375
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.9636
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 15
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - import-hygiene
  - pluralization
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/api-ref/props/props-table.svelte:PropsTable
  - huntabyte/bits-ui#docs/src/lib/components/demos/dropdown-menu-demo-nested.svelte:DropdownMenuDemoNested
  - huntabyte/bits-ui#docs/src/lib/components/demos/menubar-demo.svelte:MenubarDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/combobox-demo.svelte:ComboboxDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/combobox-demo-auto-scroll-delay.svelte:ComboboxDemoAutoScrollDelay
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 8ee0e2012f70
---

# ContextMenuDemoNested

[← all components](../../README.md) · 54.1 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ContextMenuDemoNested
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ContextMenuDemoNested"]{1.000, 0.500, 0.000, 0.000, 0.964, 0.938, 1.000, 0.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 96% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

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
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 13 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

54 elements, nested 13 deep: 0 interactive, 5 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ContextMenu.Root
├─ ContextMenu.Trigger
│  └─ div
│     ├─ MouseSimple
│     └─ span                                 name "Right-click this issue card"
└─ ContextMenu.Portal
   └─ ContextMenu.Content
      ├─ ContextMenu.Item                     "Search issues…"
      ├─ ContextMenu.Sub
      │  ├─ ContextMenu.SubTrigger            "Status"
      │  │  └─ CaretRight
      │  └─ ContextMenu.Portal
      │     └─ ContextMenu.SubContent
      │        └─ ContextMenu.RadioGroup
      │           └─ ContextMenu.RadioItem    when statusItems is true
      └─ ContextMenu.Sub
         ├─ ContextMenu.SubTrigger            "Issue properties"
         │  └─ CaretRight
         └─ ContextMenu.Portal
            └─ ContextMenu.SubContent
               ├─ ContextMenu.Sub
               │  ├─ ContextMenu.SubTrigger   "Priority"
               │  │  └─ CaretRight
               │  └─ ContextMenu.Portal
               │     └─ ContextMenu.SubContent
               │        └─ ContextMenu.RadioGroup
               │           └─ ContextMenu.RadioItem when priorityItems is true
               ├─ ContextMenu.Sub
               │  ├─ ContextMenu.SubTrigger   "Type"
               │  │  └─ CaretRight
               │  └─ ContextMenu.Portal
               │     └─ ContextMenu.SubContent
               │        └─ ContextMenu.RadioGroup
               │           └─ ContextMenu.RadioItem when typeItems is true
               ├─ ContextMenu.Separator
               ├─ ContextMenu.CheckboxGroup
               │  ├─ ContextMenu.GroupHeading "Email digest"
               │  └─ ContextMenu.CheckboxItem when digestItems is true
               └─ ContextMenu.Sub
                  ├─ ContextMenu.SubTrigger   "Labels"
                  │  └─ CaretRight
                  └─ ContextMenu.Portal
                     └─ ContextMenu.SubContent
                        ├─ ContextMenu.RadioGroup
                        │  └─ ContextMenu.RadioItem when labelItems is true
                        └─ ContextMenu.Sub
                           ├─ ContextMenu.SubTrigger "Product area"
                           │  └─ CaretRight
                           └─ ContextMenu.Portal
                              └─ ContextMenu.SubContent
                                 ├─ ContextMenu.Item "Web app"
                                 ├─ ContextMenu.Item "Mobile"
                                 ├─ ContextMenu.Item "CLI"
                                 └─ ContextMenu.Item "Marketing site"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **span** — Text written directly into the component, not through translation.
- (i) **ContextMenu.Item** — Text written directly into the component, not through translation.
- (i) **ContextMenu.SubTrigger** — Text written directly into the component, not through translation.
- (i) **ContextMenu.SubTrigger** — Text written directly into the component, not through translation.
- (i) **ContextMenu.SubTrigger** — Text written directly into the component, not through translation.
- (i) **ContextMenu.SubTrigger** — Text written directly into the component, not through translation.
- (i) **ContextMenu.GroupHeading** — Text written directly into the component, not through translation.
- (i) **ContextMenu.SubTrigger** — Text written directly into the component, not through translation.
- (i) **ContextMenu.SubTrigger** — Text written directly into the component, not through translation.
- (i) **ContextMenu.Item** — Text written directly into the component, not through translation.
- (i) **ContextMenu.Item** — Text written directly into the component, not through translation.
- (i) **ContextMenu.Item** — Text written directly into the component, not through translation.
- (i) **ContextMenu.Item** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [CaretRight](../haruaki07-phosphor-svelte/c/phosphor-svelte-caretright.md) | `phosphor-svelte/lib/CaretRight` | 58.8 |
| ContextMenu.CheckboxGroup | `bits-ui` | _not audited_ |
| ContextMenu.CheckboxItem | `bits-ui` | _not audited_ |
| ContextMenu.Content | `bits-ui` | _not audited_ |
| ContextMenu.GroupHeading | `bits-ui` | _not audited_ |
| ContextMenu.Item | `bits-ui` | _not audited_ |
| ContextMenu.Portal | `bits-ui` | _not audited_ |
| ContextMenu.RadioGroup | `bits-ui` | _not audited_ |
| ContextMenu.RadioItem | `bits-ui` | _not audited_ |
| ContextMenu.Root | `bits-ui` | _not audited_ |
| ContextMenu.Separator | `bits-ui` | _not audited_ |
| ContextMenu.Sub | `bits-ui` | _not audited_ |
| ContextMenu.SubContent | `bits-ui` | _not audited_ |
| ContextMenu.SubTrigger | `bits-ui` | _not audited_ |
| ContextMenu.Trigger | `bits-ui` | _not audited_ |
| [MouseSimple](../haruaki07-phosphor-svelte/m/phosphor-svelte-mousesimple.md) | `phosphor-svelte/lib/MouseSimple` | 58.8 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title ContextMenuDemoNested
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ContextMenuDemoNested: [0.93, 0.50] radius: 8, color: #1a7f37
    PropsTable: [0.82, 0.90]
    DropdownMenuDemoNested: [0.74, 0.50]
    MenubarDemo: [0.40, 0.50]
    ComboboxDemo +1 tied: [0.38, 0.49]
    AccordionDemo: [0.35, 0.51]
    DialogDemoNested: [0.23, 0.71]
    TooltipDemoSkipDelay: [0.13, 0.47]
    DataAttrsValueContentMobile: [0.08, 0.84]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.10 | 1 | [PropsTable](docs-propstable.md) |
| 0.11 | 1 | [DropdownMenuDemoNested](docs-dropdownmenudemonested.md) |
| 0.14 | 1 | [MenubarDemo](docs-menubardemo.md) |
| 0.14 | 2 | [ComboboxDemo](docs-comboboxdemo.md), [ComboboxDemoAutoScrollDelay](docs-comboboxdemoautoscrolldelay.md) |
| 0.14 | 1 | [AccordionDemo](docs-accordiondemo.md) |
| 0.15 | 1 | [DialogDemoNested](docs-dialogdemonested.md) |
| 0.16 | 1 | [TooltipDemoSkipDelay](docs-tooltipdemoskipdelay.md) |
| 0.17 | 1 | [DataAttrsValueContentMobile](docs-dataattrsvaluecontentmobile.md) |
| 0.17 | 1 | [DialogTooltipTest](../sveltejs-kit/tests-dialogtooltiptest.md) |
| 0.18 | 1 | [TooltipDemoDelayDuration](docs-tooltipdemodelayduration.md) |
| 0.18 | 1 | [DataAttrsTable](docs-dataattrstable.md) |
| 0.19 | 1 | [TooltipDemoTether](docs-tooltipdemotether.md) |
| 0.19 | 1 | [CssVarsTable](docs-cssvarstable.md) |
| 0.19 | 1 | [CommandGridDemo](docs-commandgriddemo.md) |
| 0.19 | 1 | [ToolbarDemo](docs-toolbardemo.md) |
| 0.19 | 1 | [PropsTypeContentMobile](docs-propstypecontentmobile.md) |
| 0.20 | 1 | [AccordionDemoTransitions](docs-accordiondemotransitions.md) |
| 0.20 | 1 | [CssVarsDetailsMobile](docs-cssvarsdetailsmobile.md) |
| 0.20 | 1 | [PopoverDemoHover](docs-popoverdemohover.md) |
| 0.21 | 1 | [MobileNav](docs-mobilenav.md) |
| 0.21 | 1 | [AccordionDemoHorizontalCards](docs-accordiondemohorizontalcards.md) |
| 0.21 | 1 | [CalendarDemoPresets](docs-calendardemopresets.md) |
| 0.21 | 1 | [Toc](docs-toc.md) |
| 0.21 | 1 | [DateRangePickerDemo](docs-daterangepickerdemo.md) |
| 0.21 | 1 | [SliderInAccordionTest](../sveltejs-kit/tests-sliderinaccordiontest.md) |
| 0.22 | 1 | [MenubarMenuTest](../sveltejs-kit/tests-menubarmenutest.md) |
| 0.22 | 1 | [DialogDemo](docs-dialogdemo.md) |
| 0.22 | 1 | [AlertDialogDemo](docs-alertdialogdemo.md) |
| 0.22 | 1 | [CommandRerenderTest](../sveltejs-kit/tests-commandrerendertest.md) |
| 0.22 | 2 | [AvatarDemoLinkPreview](docs-avatardemolinkpreview.md), [LinkPreviewDemo](docs-linkpreviewdemo.md) |
| 0.23 | 1 | [DatePickerDemo](docs-datepickerdemo.md) |
| 0.23 | 2 | [MeterDemoCustom](docs-meterdemocustom.md), [ProgressDemoCustom](docs-progressdemocustom.md) |
| 0.23 | 2 | [DataAttrsValueContent](docs-dataattrsvaluecontent.md), [PropsTypeContent](docs-propstypecontent.md) |
| 0.23 | 2 | [DateRangeFieldDemo](docs-daterangefielddemo.md), [TimeRangeFieldDemo](docs-timerangefielddemo.md) |
| 0.23 | 1 | [ComboboxDemoTransition](docs-comboboxdemotransition.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/demos/context-menu-demo-nested.svelte`
- Read on 2026-12-02
- Fingerprint `8ee0e2012f70`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
