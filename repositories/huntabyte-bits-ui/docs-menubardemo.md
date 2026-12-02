---
component: huntabyte/bits-ui#docs/src/lib/components/demos/menubar-demo.svelte:MenubarDemo
name: MenubarDemo
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 54.03
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.9369
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.9522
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
  - huntabyte/bits-ui#docs/src/lib/components/demos/command-grid-demo.svelte:CommandGridDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/context-menu-demo-nested.svelte:ContextMenuDemoNested
  - sveltejs/kit#tests/src/tests/slider/slider-in-accordion-test.svelte:SliderInAccordionTest
  - huntabyte/bits-ui#docs/src/lib/components/demos/dropdown-menu-demo-nested.svelte:DropdownMenuDemoNested
  - huntabyte/bits-ui#docs/src/lib/components/demos/date-range-picker-demo.svelte:DateRangePickerDemo
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 68bcfeb6b054
---

# MenubarDemo

[← all components](../../README.md) · 54.0 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title MenubarDemo
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["MenubarDemo"]{1.000, 0.500, 0.000, 0.000, 0.952, 0.937, 1.000, 0.000, 0.000, 0.375, 1.000}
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
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 95% |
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
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 20 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

54 elements, nested 8 deep: 0 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Menubar.Root
├─ div
│  └─ Cat
├─ Menubar.Menu
│  ├─ Menubar.Trigger                "File"
│  └─ Menubar.Portal
│     └─ Menubar.Content
│        ├─ Menubar.CheckboxItem     when grids is true
│        ├─ Menubar.Separator
│        └─ Menubar.RadioGroup
│           └─ Menubar.RadioItem     when views is true
├─ Menubar.Menu
│  ├─ Menubar.Trigger                "Edit"
│  └─ Menubar.Portal
│     └─ Menubar.Content
│        ├─ Menubar.Item             "Undo"
│        ├─ Menubar.Item             "Redo"
│        ├─ Menubar.Separator
│        ├─ Menubar.Sub
│        │  ├─ Menubar.SubTrigger    "Find"
│        │  │  └─ div
│        │  │     └─ CaretRight
│        │  └─ Menubar.SubContent
│        │     ├─ Menubar.Item       "Search the web"
│        │     ├─ Menubar.Separator
│        │     ├─ Menubar.Item       "Find..."
│        │     ├─ Menubar.Item       "Find Next"
│        │     └─ Menubar.Item       "Find Previous"
│        ├─ Menubar.Separator
│        ├─ Menubar.Item             "Cut"
│        ├─ Menubar.Item             "Copy"
│        └─ Menubar.Item             "Paste"
├─ Menubar.Menu
│  ├─ Menubar.Trigger                "View"
│  └─ Menubar.Portal
│     └─ Menubar.Content
│        ├─ Menubar.CheckboxItem     when showConfigs is true
│        ├─ Menubar.Separator
│        ├─ Menubar.Item             "Reload"
│        ├─ Menubar.Item             "Force Reload"
│        ├─ Menubar.Separator
│        ├─ Menubar.Item             "Toggle Fullscreen"
│        ├─ Menubar.Separator
│        └─ Menubar.Item             "Hide Sidebar"
└─ Menubar.Menu
   ├─ Menubar.Trigger                "Profiles"
   └─ Menubar.Portal
      └─ Menubar.Content
         ├─ Menubar.RadioGroup
         │  └─ Menubar.RadioItem     when profiles is true
         ├─ Menubar.Separator
         ├─ Menubar.Item             "Edit..."
         ├─ Menubar.Separator
         └─ Menubar.Item             "Add Profile..."
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Menubar.Trigger** — Text written directly into the component, not through translation.
- (i) **Menubar.Trigger** — Text written directly into the component, not through translation.
- (i) **Menubar.Item** — Text written directly into the component, not through translation.
- (i) **Menubar.Item** — Text written directly into the component, not through translation.
- (i) **Menubar.SubTrigger** — Text written directly into the component, not through translation.
- (i) **Menubar.Item** — Text written directly into the component, not through translation.
- (i) **Menubar.Item** — Text written directly into the component, not through translation.
- (i) **Menubar.Item** — Text written directly into the component, not through translation.
- (i) **Menubar.Item** — Text written directly into the component, not through translation.
- (i) **Menubar.Item** — Text written directly into the component, not through translation.
- (i) **Menubar.Item** — Text written directly into the component, not through translation.
- (i) **Menubar.Item** — Text written directly into the component, not through translation.
- (i) **Menubar.Trigger** — Text written directly into the component, not through translation.
- (i) **Menubar.Item** — Text written directly into the component, not through translation.
- (i) **Menubar.Item** — Text written directly into the component, not through translation.
- (i) **Menubar.Item** — Text written directly into the component, not through translation.
- (i) **Menubar.Item** — Text written directly into the component, not through translation.
- (i) **Menubar.Trigger** — Text written directly into the component, not through translation.
- (i) **Menubar.Item** — Text written directly into the component, not through translation.
- (i) **Menubar.Item** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [CaretRight](../haruaki07-phosphor-svelte/c/phosphor-svelte-caretright.md) | `phosphor-svelte/lib/CaretRight` | 58.8 |
| [Cat](../haruaki07-phosphor-svelte/c/phosphor-svelte-cat.md) | `phosphor-svelte/lib/Cat` | 58.8 |
| Menubar.CheckboxItem | `bits-ui` | _not audited_ |
| Menubar.Content | `bits-ui` | _not audited_ |
| Menubar.Item | `bits-ui` | _not audited_ |
| Menubar.Menu | `bits-ui` | _not audited_ |
| Menubar.Portal | `bits-ui` | _not audited_ |
| Menubar.RadioGroup | `bits-ui` | _not audited_ |
| Menubar.RadioItem | `bits-ui` | _not audited_ |
| Menubar.Root | `bits-ui` | _not audited_ |
| Menubar.Separator | `bits-ui` | _not audited_ |
| Menubar.Sub | `bits-ui` | _not audited_ |
| Menubar.SubContent | `bits-ui` | _not audited_ |
| Menubar.SubTrigger | `bits-ui` | _not audited_ |
| Menubar.Trigger | `bits-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title MenubarDemo
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    MenubarDemo: [0.93, 0.50] radius: 8, color: #1a7f37
    CommandGridDemo: [0.82, 0.54]
    ContextMenuDemoNested: [0.73, 0.50]
    SliderInAccordionTest: [0.28, 0.90]
    DropdownMenuDemoNested: [0.27, 0.50]
    DateRangePickerDemo: [0.19, 0.67]
    AccordionDemoHorizontalCards: [0.12, 0.68]
    AlertDialogDemo: [0.10, 0.65]
    PropsTable: [0.08, 0.74]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.13 | 1 | [CommandGridDemo](docs-commandgriddemo.md) |
| 0.14 | 1 | [ContextMenuDemoNested](docs-contextmenudemonested.md) |
| 0.16 | 1 | [SliderInAccordionTest](../sveltejs-kit/tests-sliderinaccordiontest.md) |
| 0.16 | 1 | [DropdownMenuDemoNested](docs-dropdownmenudemonested.md) |
| 0.16 | 1 | [DateRangePickerDemo](docs-daterangepickerdemo.md) |
| 0.17 | 1 | [AccordionDemoHorizontalCards](docs-accordiondemohorizontalcards.md) |
| 0.17 | 1 | [AlertDialogDemo](docs-alertdialogdemo.md) |
| 0.17 | 1 | [PropsTable](docs-propstable.md) |
| 0.17 | 1 | [MobileNav](docs-mobilenav.md) |
| 0.18 | 1 | [DatePickerDemo](docs-datepickerdemo.md) |
| 0.18 | 1 | [AccordionNestedTest](../sveltejs-kit/tests-accordionnestedtest.md) |
| 0.18 | 1 | [ComboboxDemoTransition](docs-comboboxdemotransition.md) |
| 0.19 | 2 | [ComboboxDemo](docs-comboboxdemo.md), [ComboboxDemoAutoScrollDelay](docs-comboboxdemoautoscrolldelay.md) |
| 0.19 | 4 | [SelectDemo](docs-selectdemo.md), [SelectDemoAutoScrollDelay](docs-selectdemoautoscrolldelay.md), [SelectDemoCustomValue](docs-selectdemocustomvalue.md), [SelectDemoMultiple](docs-selectdemomultiple.md) |
| 0.19 | 2 | [DateRangeFieldDemo](docs-daterangefielddemo.md), [TimeRangeFieldDemo](docs-timerangefielddemo.md) |
| 0.19 | 1 | [AccordionDemo](docs-accordiondemo.md) |
| 0.19 | 1 | [TabsNestedTest](../sveltejs-kit/tests-tabsnestedtest.md) |
| 0.20 | 2 | [DateFieldDemo](docs-datefielddemo.md), [TimeFieldDemo](docs-timefielddemo.md) |
| 0.20 | 1 | [ContextMenuRapidTest](../sveltejs-kit/tests-contextmenurapidtest.md) |
| 0.20 | 1 | [ContextMenuNestedSubmenuTest](../sveltejs-kit/tests-contextmenunestedsubmenutest.md) |
| 0.20 | 1 | [DialogDemoNested](docs-dialogdemonested.md) |
| 0.20 | 1 | [ContextMenuTooltipTest](../sveltejs-kit/tests-contextmenutooltiptest.md) |
| 0.20 | 3 | [RadioGroupDemo](docs-radiogroupdemo.md), [RadioGroupDemoDisabled](docs-radiogroupdemodisabled.md), [RadioGroupDemoReadonly](docs-radiogroupdemoreadonly.md) |
| 0.20 | 1 | [CommandFlatScrollTest](../sveltejs-kit/tests-commandflatscrolltest.md) |
| 0.21 | 1 | [DropdownMenuScrollPaddingTest](../sveltejs-kit/tests-dropdownmenuscrollpaddingtest.md) |
| 0.21 | 1 | [DialogBodyPointerTest](../sveltejs-kit/tests-dialogbodypointertest.md) |
| 0.21 | 1 | [LinkPreviewDemoTransition](docs-linkpreviewdemotransition.md) |
| 0.21 | 1 | [MenubarNestedTest](../sveltejs-kit/tests-menubarnestedtest.md) |
| 0.21 | 1 | [DataAttrsTable](docs-dataattrstable.md) |
| 0.21 | 1 | [CommandDemoDialog](docs-commanddemodialog.md) |
| 0.21 | 1 | [CommandDemo](docs-commanddemo.md) |
| 0.21 | 1 | [DropdownMenuShadowTest](../sveltejs-kit/tests-dropdownmenushadowtest.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/demos/menubar-demo.svelte`
- Read on 2026-12-02
- Fingerprint `68bcfeb6b054`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
