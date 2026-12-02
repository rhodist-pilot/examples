---
component: huntabyte/bits-ui#docs/src/lib/components/demos/navigation-menu-demo-force-mount.svelte:NavigationMenuDemoForceMount
name: NavigationMenuDemoForceMount
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 53.66
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.9375
  composition: 0.625
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.7392
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 15
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - import-hygiene
  - light-dependencies
  - pluralization
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/demos/navigation-menu-demo.svelte:NavigationMenuDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/navigation-menu-no-hover-demo.svelte:NavigationMenuNoHoverDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/navigation-menu-no-viewport-demo.svelte:NavigationMenuNoViewportDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/navigation-menu-submenu-viewport-demo.svelte:NavigationMenuSubmenuViewportDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/navigation-menu-submenu-demo.svelte:NavigationMenuSubmenuDemo
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 4bcc54d5e156
---

# NavigationMenuDemoForceMount

[← all components](../../README.md) · 53.7 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title NavigationMenuDemoForceMount
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["NavigationMenuDemoForceMount"]{1.000, 0.500, 0.000, 0.000, 0.739, 0.938, 1.000, 0.000, 0.000, 0.625, 1.000}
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
| Performance | 0.05 | 60% | 1 of 2 · 2 could not be checked | 74% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 6 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Dependency weight | Performance | 48% | The component delivers little code from outside its own repository. | The component delivers 109.0 KB of code from outside its repository, most of it from tailwind-merge, phosphor-svelte, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

28 elements, nested 8 deep: 0 interactive, 1 shown only under a condition, and 4 places where it accepts other content. Read from the source code; the component was never run.

```text
NavigationMenu.Root
├─ NavigationMenu.List
│  ├─ NavigationMenu.Item
│  │  ├─ NavigationMenu.Trigger        "Getting started"
│  │  │  └─ CaretDown
│  │  └─ NavigationMenu.Content
│  │     └─ ul
│  │        ├─ li
│  │        │  └─ NavigationMenu.Link
│  │        │     ├─ div               name "Bits UI"
│  │        │     └─ p                 name "The headless components for Svelte."
│  │        ├─ slot                    slot: ListItem
│  │        ├─ slot                    slot: ListItem
│  │        └─ slot                    slot: ListItem
│  ├─ NavigationMenu.Item
│  │  ├─ NavigationMenu.Trigger        "Components"
│  │  │  └─ CaretDown
│  │  └─ NavigationMenu.Content
│  │     └─ ul
│  │        └─ slot                    slot: ListItem  ·  when components is true
│  ├─ NavigationMenu.Item
│  │  └─ NavigationMenu.Link
│  │     ├─ span                       name "Documentation"
│  │     └─ span                       name "Docs"
│  └─ NavigationMenu.Indicator
│     └─ div
└─ div
   └─ NavigationMenu.Viewport
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **NavigationMenu.Trigger** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.
- (i) **p** — Text written directly into the component, not through translation.
- (i) **NavigationMenu.Trigger** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [CaretDown](../haruaki07-phosphor-svelte/c/phosphor-svelte-caretdown.md) | `phosphor-svelte/lib/CaretDown` | 58.8 |
| NavigationMenu.Content | `bits-ui` | _not audited_ |
| NavigationMenu.Indicator | `bits-ui` | _not audited_ |
| NavigationMenu.Item | `bits-ui` | _not audited_ |
| NavigationMenu.Link | `bits-ui` | _not audited_ |
| NavigationMenu.List | `bits-ui` | _not audited_ |
| NavigationMenu.Root | `bits-ui` | _not audited_ |
| NavigationMenu.Trigger | `bits-ui` | _not audited_ |
| NavigationMenu.Viewport | `bits-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## Measures the same as

Rhodist measured this component as identical to 2 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [NavigationMenuDemo](docs-navigationmenudemo.md) | identical |
| [NavigationMenuNoHoverDemo](docs-navigationmenunohoverdemo.md) | identical |

## How it compares

```mermaid
quadrantChart
    title NavigationMenuDemoForceMount
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NavigationMenuDemoForceMount +2 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    NavigationMenuNoViewportDemo: [0.82, 0.50]
    NavigationMenuSubmenuViewportDemo: [0.69, 0.50]
    NavigationMenuSubmenuDemo: [0.65, 0.50]
    TooltipDemoGroup: [0.13, 0.74]
    ContextMenuDemoNested: [0.13, 0.52]
    AccordionDemoCheckoutSteps: [0.13, 0.68]
    PropsTable: [0.10, 0.90]
    TooltipDemoSkipDelay: [0.08, 0.50]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 2 | [NavigationMenuDemo](docs-navigationmenudemo.md), [NavigationMenuNoHoverDemo](docs-navigationmenunohoverdemo.md) |
| 0.01 | 1 | [NavigationMenuNoViewportDemo](docs-navigationmenunoviewportdemo.md) |
| 0.05 | 1 | [NavigationMenuSubmenuViewportDemo](docs-navigationmenusubmenuviewportdemo.md) |
| 0.07 | 1 | [NavigationMenuSubmenuDemo](docs-navigationmenusubmenudemo.md) |
| 0.25 | 1 | [TooltipDemoGroup](docs-tooltipdemogroup.md) |
| 0.25 | 1 | [ContextMenuDemoNested](docs-contextmenudemonested.md) |
| 0.26 | 1 | [AccordionDemoCheckoutSteps](docs-accordiondemocheckoutsteps.md) |
| 0.26 | 1 | [PropsTable](docs-propstable.md) |
| 0.27 | 1 | [TooltipDemoSkipDelay](docs-tooltipdemoskipdelay.md) |
| 0.28 | 1 | [AccordionDemo](docs-accordiondemo.md) |
| 0.28 | 2 | [ComboboxDemo](docs-comboboxdemo.md), [ComboboxDemoAutoScrollDelay](docs-comboboxdemoautoscrolldelay.md) |
| 0.28 | 1 | [DialogDemoNested](docs-dialogdemonested.md) |
| 0.28 | 1 | [PopoverDemoHover](docs-popoverdemohover.md) |
| 0.28 | 1 | [TooltipDemoTether](docs-tooltipdemotether.md) |
| 0.28 | 1 | [DataAttrsValueContentMobile](docs-dataattrsvaluecontentmobile.md) |
| 0.29 | 1 | [DialogTooltipTest](../sveltejs-kit/tests-dialogtooltiptest.md) |
| 0.29 | 1 | [DropdownMenuDemoNested](docs-dropdownmenudemonested.md) |
| 0.29 | 2 | [AvatarDemoLinkPreview](docs-avatardemolinkpreview.md), [LinkPreviewDemo](docs-linkpreviewdemo.md) |
| 0.29 | 1 | [Side](../ng-zorro-ng-zorro-antd/ng-zorro-antd-side.md) |
| 0.30 | 1 | [TooltipDemoDelayDuration](docs-tooltipdemodelayduration.md) |
| 0.30 | 1 | [A11yReport](../leboncoin-spark-web/spark-a11yreport.md) |
| 0.30 | 1 | [VirtualExample](../tailwindlabs-headlessui/playground-vue-virtualexample.md) |
| 0.30 | 1 | [DialogDemo](docs-dialogdemo.md) |
| 0.30 | 1 | [ToolbarDemo](docs-toolbardemo.md) |
| 0.30 | 1 | [CssVarsDetailsMobile](docs-cssvarsdetailsmobile.md) |
| 0.30 | 1 | [MenubarDemo](docs-menubardemo.md) |
| 0.30 | 1 | [ContextMenuIntegrationTest](../sveltejs-kit/tests-contextmenuintegrationtest.md) |
| 0.30 | 1 | [PropsTypeContentMobile](docs-propstypecontentmobile.md) |
| 0.31 | 1 | [AccordionDemoHorizontalCards](docs-accordiondemohorizontalcards.md) |
| 0.31 | 1 | [CalendarDemoPresets](docs-calendardemopresets.md) |
| 0.31 | 1 | [Toc](docs-toc.md) |
| 0.32 | 1 | [MobileNav](docs-mobilenav.md) |
| 0.32 | 1 | [DataAttrsTable](docs-dataattrstable.md) |
| 0.32 | 1 | [DropdownMenuDemo](docs-dropdownmenudemo.md) |
| 0.32 | 1 | [ContextMenuDemo](docs-contextmenudemo.md) |
| 0.32 | 1 | [CardToggle](docs-cardtoggle.md) |
| 0.32 | 1 | [SimpleTabs](../tailwindlabs-headlessui/playground-vue-simpletabs.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/demos/navigation-menu-demo-force-mount.svelte`
- Read on 2026-12-02
- Fingerprint `4bcc54d5e156`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
