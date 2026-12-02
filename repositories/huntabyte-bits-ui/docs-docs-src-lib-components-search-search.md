---
component: huntabyte/bits-ui#docs/src/lib/components/search.svelte:Search
name: Search
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 60.04
dimensions:
  accessibility: null
  api-design: 0.8333
  code-quality: 0.9375
  composition: 0
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.92
  resilience: 0.6
  security: 1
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
  - error-containment
  - import-hygiene
  - input-documentation
  - loading-state-handling
  - pluralization
  - ssr-compatibility
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/demos/dropdown-menu-demo-nested.svelte:DropdownMenuDemoNested
  - huntabyte/bits-ui#docs/src/lib/components/demos/tooltip-demo-skip-delay.svelte:TooltipDemoSkipDelay
  - huntabyte/bits-ui#docs/src/lib/components/demos/context-menu-demo-nested.svelte:ContextMenuDemoNested
  - huntabyte/bits-ui#docs/src/lib/components/api-ref/props/props-table.svelte:PropsTable
  - huntabyte/bits-ui#docs/src/lib/components/api-ref/data-attrs/data-attrs-table.svelte:DataAttrsTable
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 2fe0f61c7231
---

# Search

[← all components](../../README.md) · 60.0 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Search
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Search"]{1.000, 0.833, 0.000, 0.000, 0.920, 0.938, 1.000, 0.000, 0.600, 0.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 92% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 2 of 4 | 60% |
| Composition & Integration | 0.03 | 50% | 0 of 3 | 0%, below threshold |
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
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: showTrigger, open. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 6 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

19 elements, nested 5 deep: 0 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Dialog.Root
├─ Button.Root               when showTrigger is true
│  └─ MagnifyingGlass
├─ Dialog.Trigger            when showTrigger is true
│  ├─ span                   name "Search Docs ..."
│  │  └─ MagnifyingGlass
│  └─ span
│     ├─ kbd
│     │  └─ span             name "⌘"
│     └─ kbd                 name "K"
└─ Dialog.Portal
   ├─ Dialog.Overlay
   └─ Dialog.Content
      ├─ Dialog.Title        "Search"
      ├─ Dialog.Description  "Search for documentation"
      └─ Command.Root
         ├─ Command.Input
         ├─ Command.Empty    "No results found."  ·  when searchQuery is not '' and results is empty
         └─ Command.List     when searchQuery is not '' and results has items
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **span** — Text written directly into the component, not through translation.
- (~) **kbd** — Rhodist could not tell what kind of element \<kbd> is.
- (i) **span** — Text written directly into the component, not through translation.
- (~) **kbd** — Rhodist could not tell what kind of element \<kbd> is.
- (i) **kbd** — Text written directly into the component, not through translation.
- (i) **Dialog.Title** — Text written directly into the component, not through translation.
- (i) **Dialog.Description** — Text written directly into the component, not through translation.
- (i) **Command.Empty** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Button.Root | `bits-ui` | _not audited_ |
| Command.Empty | `bits-ui` | _not audited_ |
| Command.Input | `bits-ui` | _not audited_ |
| Command.List | `bits-ui` | _not audited_ |
| Command.Root | `bits-ui` | _not audited_ |
| [Dialog.Content](../leboncoin-spark-web/spark-ui-components-dialog-content.md) | `bits-ui` | 83.2 |
| [Dialog.Description](../leboncoin-spark-web/spark-ui-components-dialog-description.md) | `bits-ui` | 74.3 |
| [Dialog.Overlay](../leboncoin-spark-web/spark-ui-components-dialog-overlay.md) | `bits-ui` | 75.6 |
| [Dialog.Portal](../leboncoin-spark-web/spark-ui-components-dialog-portal.md) | `bits-ui` | 68.6 |
| Dialog.Root | `bits-ui` | _not audited_ |
| [Dialog.Title](../leboncoin-spark-web/spark-ui-components-dialog-title.md) | `bits-ui` | 75.6 |
| [Dialog.Trigger](../leboncoin-spark-web/spark-ui-components-dialog-trigger.md) | `bits-ui` | 82.4 |
| [MagnifyingGlass](../haruaki07-phosphor-svelte/m/phosphor-svelte-magnifyingglass.md) | `phosphor-svelte/lib/MagnifyingGlass` | 58.8 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Search
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Search: [0.93, 0.50] radius: 8, color: #1a7f37
    DropdownMenuDemoNested: [0.82, 0.13]
    TooltipDemoSkipDelay: [0.57, 0.10]
    ContextMenuDemoNested: [0.50, 0.13]
    PropsTable: [0.28, 0.56]
    DataAttrsTable: [0.18, 0.49]
    CssVarsTable: [0.11, 0.49]
    CommandGridDemo: [0.11, 0.20]
    AccordionDemo: [0.08, 0.14]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 1 | [DropdownMenuDemoNested](docs-dropdownmenudemonested.md) |
| 0.27 | 1 | [TooltipDemoSkipDelay](docs-tooltipdemoskipdelay.md) |
| 0.27 | 1 | [ContextMenuDemoNested](docs-contextmenudemonested.md) |
| 0.28 | 1 | [PropsTable](docs-propstable.md) |
| 0.28 | 1 | [DataAttrsTable](docs-dataattrstable.md) |
| 0.29 | 1 | [CssVarsTable](docs-cssvarstable.md) |
| 0.29 | 1 | [CommandGridDemo](docs-commandgriddemo.md) |
| 0.29 | 1 | [AccordionDemo](docs-accordiondemo.md) |
| 0.29 | 1 | [LinearCommand](docs-linearcommand.md) |
| 0.29 | 1 | [AccordionDemoTransitions](docs-accordiondemotransitions.md) |
| 0.29 | 2 | [ComboboxDemo](docs-comboboxdemo.md), [ComboboxDemoAutoScrollDelay](docs-comboboxdemoautoscrolldelay.md) |
| 0.30 | 1 | [DataAttrsValueContentMobile](docs-dataattrsvaluecontentmobile.md) |
| 0.30 | 1 | [DialogDemoNested](docs-dialogdemonested.md) |
| 0.30 | 1 | [TooltipDemoDelayDuration](docs-tooltipdemodelayduration.md) |
| 0.30 | 1 | [HomeSelect](docs-homeselect.md) |
| 0.30 | 1 | [DialogTooltipTest](../sveltejs-kit/tests-dialogtooltiptest.md) |
| 0.30 | 1 | [TooltipDemoTether](docs-tooltipdemotether.md) |
| 0.30 | 1 | [CommandRerenderTest](../sveltejs-kit/tests-commandrerendertest.md) |
| 0.30 | 1 | [Combobox](docs-combobox.md) |
| 0.30 | 1 | [CommandDemo](docs-commanddemo.md) |
| 0.31 | 1 | [MenubarMenuTest](../sveltejs-kit/tests-menubarmenutest.md) |
| 0.31 | 1 | [CommandDemoDialog](docs-commanddemodialog.md) |
| 0.31 | 1 | [MenubarDemo](docs-menubardemo.md) |
| 0.31 | 1 | [AlertDialog](docs-alertdialog.md) |
| 0.31 | 1 | [CssVarsDetailsMobile](docs-cssvarsdetailsmobile.md) |
| 0.31 | 1 | [PopoverDemoHover](docs-popoverdemohover.md) |
| 0.31 | 1 | [VercelCommand](docs-vercelcommand.md) |
| 0.31 | 1 | [SelectScrollButtonsTest](../sveltejs-kit/tests-selectscrollbuttonstest.md) |
| 0.31 | 1 | [DateFieldDemoCustom](docs-datefielddemocustom.md) |
| 0.32 | 1 | [PropsTypeContentMobile](docs-propstypecontentmobile.md) |
| 0.32 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-radio-group-page-page.md) |
| 0.32 | 1 | [ToolbarDemo](docs-toolbardemo.md) |
| 0.32 | 1 | [ContextMenuDemo](docs-contextmenudemo.md) |
| 0.32 | 1 | [DropdownMenuDemo](docs-dropdownmenudemo.md) |
| 0.32 | 1 | [CalendarDemoPresets](docs-calendardemopresets.md) |
| 0.32 | 1 | [A11yReport](../leboncoin-spark-web/spark-a11yreport.md) |
| 0.32 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-menubar-page-page.md) |
| 0.32 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-alert-dialog-page-page.md) |
| 0.32 | 1 | [MeterDemoCustom](docs-meterdemocustom.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/search.svelte`
- Read on 2026-12-02
- Fingerprint `2fe0f61c7231`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
