---
component: huntabyte/bits-ui#docs/src/lib/components/navigation/mobile-nav.svelte:MobileNav
name: MobileNav
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 53.5
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.9167
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 1
  resilience: 0
  security: 0.8696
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
  - pluralization
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
  - validated-urls
similar:
  - huntabyte/bits-ui#docs/src/lib/components/demos/collapsible-demo.svelte:CollapsibleDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/accordion-demo-horizontal-cards.svelte:AccordionDemoHorizontalCards
  - sveltejs/kit#tests/src/tests/slider/slider-in-accordion-test.svelte:SliderInAccordionTest
  - huntabyte/bits-ui#docs/src/lib/components/demos/collapsible-demo-transitions.svelte:CollapsibleDemoTransitions
  - huntabyte/bits-ui#docs/src/lib/components/demos/date-picker-demo.svelte:DatePickerDemo
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 30f537b45000
---

# MobileNav

[← all components](../../README.md) · 53.5 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title MobileNav
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["MobileNav"]{1.000, 0.500, 0.000, 0.000, 1.000, 0.917, 1.000, 0.000, 0.000, 0.375, 0.870}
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
| Performance | 0.05 | 60% | 1 of 1 | 100% |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 2 | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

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
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 1 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 39% | The component delivers 155.8 KB of code from outside its repository, most of it from tailwind-variants, phosphor-svelte. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What it renders

11 elements, nested 8 deep: 0 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Popover.Root
├─ Popover.Trigger
└─ Popover.Portal
   └─ Popover.Content
      └─ ScrollArea
         └─ div
            └─ div               when navigation.sidebar is true
               ├─ h4             text from computed
               └─ div
                  ├─ MobileLink  "Home"  ·  when navItem.title is 'Overview'
                  └─ MobileLink  text from computed  ·  when navItem.items.length is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **MobileLink** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [MobileLink](docs-mobilelink.md) | `./mobile-link.svelte` | 63.0 |
| [Popover.Content](../leboncoin-spark-web/spark-ui-components-popover-content.md) | `bits-ui` | 77.2 |
| [Popover.Portal](../leboncoin-spark-web/spark-ui-components-popover-portal.md) | `bits-ui` | 70.5 |
| Popover.Root | `bits-ui` | _not audited_ |
| [Popover.Trigger](../leboncoin-spark-web/spark-ui-components-popover-trigger.md) | `bits-ui` | 74.6 |
| ScrollArea | `#lib/components/ui/scroll-area.svelte` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [SiteHeader](docs-siteheader.md) | 59.2 |

## How it compares

```mermaid
quadrantChart
    title MobileNav
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    MobileNav: [0.93, 0.50] radius: 8, color: #1a7f37
    CollapsibleDemo: [0.82, 0.63]
    AccordionDemoHorizontalCards: [0.80, 0.69]
    SliderInAccordionTest: [0.63, 0.90]
    CollapsibleDemoTransitions: [0.54, 0.63]
    DatePickerDemo: [0.40, 0.52]
    DateRangePickerDemo: [0.35, 0.68]
    ComboboxDemoTransition: [0.10, 0.52]
    MenubarDemo: [0.08, 0.52]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.15 | 1 | [CollapsibleDemo](docs-collapsibledemo.md) |
| 0.15 | 1 | [AccordionDemoHorizontalCards](docs-accordiondemohorizontalcards.md) |
| 0.15 | 1 | [SliderInAccordionTest](../sveltejs-kit/tests-sliderinaccordiontest.md) |
| 0.16 | 1 | [CollapsibleDemoTransitions](docs-collapsibledemotransitions.md) |
| 0.16 | 1 | [DatePickerDemo](docs-datepickerdemo.md) |
| 0.16 | 1 | [DateRangePickerDemo](docs-daterangepickerdemo.md) |
| 0.17 | 1 | [ComboboxDemoTransition](docs-comboboxdemotransition.md) |
| 0.17 | 1 | [MenubarDemo](docs-menubardemo.md) |
| 0.18 | 2 | [DateFieldDemo](docs-datefielddemo.md), [TimeFieldDemo](docs-timefielddemo.md) |
| 0.18 | 2 | [DateRangeFieldDemo](docs-daterangefielddemo.md), [TimeRangeFieldDemo](docs-timerangefielddemo.md) |
| 0.18 | 1 | [AccordionDemo](docs-accordiondemo.md) |
| 0.19 | 2 | [ComboboxDemo](docs-comboboxdemo.md), [ComboboxDemoAutoScrollDelay](docs-comboboxdemoautoscrolldelay.md) |
| 0.19 | 1 | [AlertDialogDemo](docs-alertdialogdemo.md) |
| 0.19 | 1 | [ContextMenuRapidTest](../sveltejs-kit/tests-contextmenurapidtest.md) |
| 0.19 | 1 | [TooltipDemoDelayDuration](docs-tooltipdemodelayduration.md) |
| 0.20 | 1 | [LinkPreviewDemoTransition](docs-linkpreviewdemotransition.md) |
| 0.20 | 1 | [TooltipDemoSkipDelay](docs-tooltipdemoskipdelay.md) |
| 0.20 | 4 | [SelectDemo](docs-selectdemo.md), [SelectDemoAutoScrollDelay](docs-selectdemoautoscrolldelay.md), [SelectDemoCustomValue](docs-selectdemocustomvalue.md), [SelectDemoMultiple](docs-selectdemomultiple.md) |
| 0.20 | 3 | [RadioGroupDemo](docs-radiogroupdemo.md), [RadioGroupDemoDisabled](docs-radiogroupdemodisabled.md), [RadioGroupDemoReadonly](docs-radiogroupdemoreadonly.md) |
| 0.20 | 2 | [ContextMenuDemoTransition](docs-contextmenudemotransition.md), [TooltipDemo](docs-tooltipdemo.md) |
| 0.20 | 1 | [CommandFlatScrollTest](../sveltejs-kit/tests-commandflatscrolltest.md) |
| 0.21 | 1 | [ContextMenuDemoNested](docs-contextmenudemonested.md) |
| 0.21 | 1 | [CommandGridDemo](docs-commandgriddemo.md) |
| 0.21 | 1 | [ApiSection](docs-apisection.md) |
| 0.21 | 2 | [RatingGroupDemoNoHover](docs-ratinggroupdemonohover.md), [RatingGroupDemoRtl](docs-ratinggroupdemortl.md) |
| 0.21 | 1 | [SelectDemoCustomAnchor](docs-selectdemocustomanchor.md) |
| 0.22 | 1 | [AvatarDemo](docs-avatardemo.md) |
| 0.22 | 1 | [PropsTable](docs-propstable.md) |
| 0.22 | 2 | [Error · next](../vercel-next-js/next-error.md), [Error · next](../vercel-next-js/next-error.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/navigation/mobile-nav.svelte`
- Read on 2026-12-02
- Fingerprint `30f537b45000`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
