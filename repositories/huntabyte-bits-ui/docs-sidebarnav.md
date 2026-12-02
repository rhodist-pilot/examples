---
component: huntabyte/bits-ui#docs/src/lib/components/navigation/sidebar-nav.svelte:SidebarNav
name: SidebarNav
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 60.86
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.9375
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 1
  resilience: 0.5
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 16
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
  - pluralization
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/navigation/mobile-nav.svelte:MobileNav
  - huntabyte/bits-ui#docs/src/lib/components/api-section.svelte:ApiSection
  - huntabyte/bits-ui#docs/src/lib/components/demos/accordion-demo-horizontal-cards.svelte:AccordionDemoHorizontalCards
  - huntabyte/bits-ui#docs/src/lib/components/demos/collapsible-demo-transitions.svelte:CollapsibleDemoTransitions
  - huntabyte/bits-ui#docs/src/lib/components/demos/collapsible-demo.svelte:CollapsibleDemo
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 604e6e2bfc41
---

# SidebarNav

[← all components](../../README.md) · 60.9 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SidebarNav
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SidebarNav"]{1.000, 0.800, 0.000, 0.000, 1.000, 0.938, 1.000, 0.000, 0.500, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: items. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

13 elements, nested 8 deep: 0 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
aside                                  when items.length is true
└─ ScrollArea.Root
   ├─ ScrollArea.Viewport
   │  └─ div
   │     └─ nav
   │        └─ div
   │           ├─ SidebarNavMainItems  when items is true
   │           └─ div                  when items is true
   │              ├─ h4                text from computed
   │              └─ SidebarNavItems   when item.items is true
   ├─ ScrollArea.Scrollbar
   │  └─ ScrollArea.Thumb
   └─ ScrollArea.Corner
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| ScrollArea.Corner | `bits-ui` | _not audited_ |
| ScrollArea.Root | `bits-ui` | _not audited_ |
| ScrollArea.Scrollbar | `bits-ui` | _not audited_ |
| ScrollArea.Thumb | `bits-ui` | _not audited_ |
| ScrollArea.Viewport | `bits-ui` | _not audited_ |
| [SidebarNavItems](docs-sidebarnavitems.md) | `#lib/components/navigation/sidebar-nav-items.svelte` | 63.0 |
| [SidebarNavMainItems](docs-sidebarnavmainitems.md) | `#lib/components/navigation/sidebar-nav-main-items.svelte` | 63.0 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title SidebarNav
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SidebarNav: [0.93, 0.50] radius: 8, color: #1a7f37
    MobileNav: [0.82, 0.10]
    ApiSection: [0.64, 0.46]
    AccordionDemoHorizontalCards: [0.32, 0.42]
    CollapsibleDemoTransitions: [0.29, 0.36]
    CollapsibleDemo: [0.23, 0.36]
    SliderInAccordionTest: [0.15, 0.71]
    DatePickerDemo: [0.09, 0.20]
    AccordionDemo: [0.08, 0.21]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [MobileNav](docs-mobilenav.md) |
| 0.27 | 1 | [ApiSection](docs-apisection.md) |
| 0.29 | 1 | [AccordionDemoHorizontalCards](docs-accordiondemohorizontalcards.md) |
| 0.29 | 1 | [CollapsibleDemoTransitions](docs-collapsibledemotransitions.md) |
| 0.30 | 1 | [CollapsibleDemo](docs-collapsibledemo.md) |
| 0.30 | 1 | [SliderInAccordionTest](../sveltejs-kit/tests-sliderinaccordiontest.md) |
| 0.31 | 1 | [DatePickerDemo](docs-datepickerdemo.md) |
| 0.31 | 1 | [AccordionDemo](docs-accordiondemo.md) |
| 0.31 | 1 | [TooltipDemoSkipDelay](docs-tooltipdemoskipdelay.md) |
| 0.31 | 1 | [ComboboxDemoTransition](docs-comboboxdemotransition.md) |
| 0.31 | 2 | [ComboboxDemo](docs-comboboxdemo.md), [ComboboxDemoAutoScrollDelay](docs-comboboxdemoautoscrolldelay.md) |
| 0.31 | 1 | [DateRangePickerDemo](docs-daterangepickerdemo.md) |
| 0.31 | 1 | [RadioGroupScrollLayoutTest](../sveltejs-kit/tests-radiogroupscrolllayouttest.md) |
| 0.31 | 1 | [TooltipDemoDelayDuration](docs-tooltipdemodelayduration.md) |
| 0.32 | 2 | [DateFieldDemo](docs-datefielddemo.md), [TimeFieldDemo](docs-timefielddemo.md) |
| 0.32 | 2 | [RatingGroupDemoNoHover](docs-ratinggroupdemonohover.md), [RatingGroupDemoRtl](docs-ratinggroupdemortl.md) |
| 0.32 | 2 | [DateRangeFieldDemo](docs-daterangefielddemo.md), [TimeRangeFieldDemo](docs-timerangefielddemo.md) |
| 0.32 | 1 | [CssVarsTable](docs-cssvarstable.md) |
| 0.32 | 1 | [MenubarDemo](docs-menubardemo.md) |
| 0.33 | 2 | [Error · next](../vercel-next-js/next-error.md), [Error · next](../vercel-next-js/next-error.md) |
| 0.33 | 1 | [LinkPreviewDemoTransition](docs-linkpreviewdemotransition.md) |
| 0.33 | 1 | [ContextMenuRapidTest](../sveltejs-kit/tests-contextmenurapidtest.md) |
| 0.33 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-one-time-password-field-page-page.md) |
| 0.33 | 2 | [AvatarDemoLinkPreview](docs-avatardemolinkpreview.md), [LinkPreviewDemo](docs-linkpreviewdemo.md) |
| 0.33 | 1 | [DocPage](docs-docpage.md) |
| 0.33 | 1 | [DataAttrsTable](docs-dataattrstable.md) |
| 0.33 | 2 | [ContextMenuDemoTransition](docs-contextmenudemotransition.md), [TooltipDemo](docs-tooltipdemo.md) |
| 0.33 | 1 | [ContextMenuDemoNested](docs-contextmenudemonested.md) |
| 0.34 | 1 | [AlertDialogDemo](docs-alertdialogdemo.md) |
| 0.34 | 3 | [RadioGroupDemo](docs-radiogroupdemo.md), [RadioGroupDemoDisabled](docs-radiogroupdemodisabled.md), [RadioGroupDemoReadonly](docs-radiogroupdemoreadonly.md) |
| 0.34 | 1 | [LayoutSider](../tusen-ai-naive-ui/naive-ui-layoutsider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/navigation/sidebar-nav.svelte`
- Read on 2026-12-02
- Fingerprint `604e6e2bfc41`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
