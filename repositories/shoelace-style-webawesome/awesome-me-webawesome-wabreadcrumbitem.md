---
component: shoelace-style/webawesome#packages/webawesome/src/components/breadcrumb-item/breadcrumb-item.ts:WaBreadcrumbItem
name: WaBreadcrumbItem
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 78.81
dimensions:
  accessibility: 1
  api-design: 0.8056
  code-quality: 0.9167
  composition: 1
  dependencies: 0.5
  documentation: 0.2857
  i18n: null
  performance: 0.1667
  resilience: 1
  security: 0.8696
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - changelog
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - no-known-vulnerabilities
  - state-coverage
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - validated-urls
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/badge/badge.ts:WaBadge
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/navigation-menu/components/navigation-menu-trigger.svelte:NavigationMenuTrigger
  - shoelace-style/webawesome#packages/webawesome/src/components/timeline-item/timeline-item.ts:WaTimelineItem
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/footer/footer-item.component.ts:FooterItem
  - shoelace-style/webawesome#packages/webawesome/src/components/lightbox-item/lightbox-item.ts:WaLightboxItem
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 15cf1a619909
---

# WaBreadcrumbItem

[← all components](../../README.md) · 78.8 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaBreadcrumbItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaBreadcrumbItem"]{1.000, 1.000, 0.806, 0.286, 0.800, 0.167, 0.917, 0.500, 1.000, 1.000, 1.000, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 7 of 7 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 81% |
| Documentation | 0.10 | 70% | 1 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Typed inputs | API Design | 67% | Every input declares its type. | Add types to every public input. Untyped: rel. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

12 elements, nested 2 deep: 2 interactive, 3 shown only under a condition, and 6 places where it accepts other content. Read from the source code; the component was never run.

```text
span
└─ slot  slot: start
a        when renderType is 'link'
└─ slot  slot: default
button   when renderType is 'button'
└─ slot  slot: default
div      when renderType is 'dropdown'
└─ slot  slot: default
span
└─ slot  slot: end
span     aria-hidden="true"
└─ slot  slot: separator
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaBreadcrumbItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaBreadcrumbItem: [0.93, 0.50] radius: 8, color: #1a7f37
    WaBadge: [0.82, 0.40]
    NavigationMenuTrigger: [0.42, 0.10]
    WaTimelineItem: [0.38, 0.38]
    FooterItem: [0.17, 0.13]
    WaLightboxItem: [0.15, 0.44]
    NzBreadCrumbItem: [0.10, 0.23]
    WaBreadcrumb: [0.09, 0.30]
    NzAnchorLink: [0.08, 0.38]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.34 | 1 | [WaBadge](awesome-me-webawesome-wabadge.md) |
| 0.38 | 1 | [NavigationMenuTrigger](../huntabyte-bits-ui/bits-ui-navigationmenutrigger.md) |
| 0.38 | 1 | [WaTimelineItem](awesome-me-webawesome-watimelineitem.md) |
| 0.40 | 1 | [FooterItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-footeritem.md) |
| 0.40 | 1 | [WaLightboxItem](awesome-me-webawesome-walightboxitem.md) |
| 0.40 | 1 | [NzBreadCrumbItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbreadcrumbitem.md) |
| 0.40 | 1 | [WaBreadcrumb](awesome-me-webawesome-wabreadcrumb.md) |
| 0.40 | 1 | [NzAnchorLink](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzanchorlink.md) |
| 0.41 | 1 | [DocsPager](../huntabyte-bits-ui/docs-docspager.md) |
| 0.41 | 1 | [WaCallout](awesome-me-webawesome-wacallout.md) |
| 0.41 | 2 | [AlertDialogAction](../huntabyte-bits-ui/bits-ui-alertdialogaction.md), [PopoverClose](../huntabyte-bits-ui/bits-ui-popoverclose.md) |
| 0.41 | 7 | [AlertDialogCancel](../huntabyte-bits-ui/bits-ui-alertdialogcancel.md), [CalendarNextButton](../huntabyte-bits-ui/bits-ui-calendarnextbutton.md), [CalendarPrevButton](../huntabyte-bits-ui/bits-ui-calendarprevbutton.md), [CollapsibleTrigger](../huntabyte-bits-ui/bits-ui-collapsibletrigger.md), [ComboboxTrigger](../huntabyte-bits-ui/bits-ui-comboboxtrigger.md), [DialogClose](../huntabyte-bits-ui/bits-ui-dialogclose.md) and 1 more |
| 0.41 | 1 | [VisuallyHidden](../huntabyte-bits-ui/bits-ui-visuallyhidden.md) |
| 0.41 | 1 | [ToolbarLink](../huntabyte-bits-ui/bits-ui-toolbarlink.md) |
| 0.41 | 1 | [NzRibbon](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzribbon.md) |
| 0.41 | 1 | [RadioGroupItem](../huntabyte-bits-ui/bits-ui-radiogroupitem.md) |
| 0.42 | 4 | [AccordionTrigger](../huntabyte-bits-ui/bits-ui-accordiontrigger.md), [PaginationNextButton](../huntabyte-bits-ui/bits-ui-paginationnextbutton.md), [PaginationPrevButton](../huntabyte-bits-ui/bits-ui-paginationprevbutton.md), [ToolbarButton](../huntabyte-bits-ui/bits-ui-toolbarbutton.md) |
| 0.42 | 1 | [WaCheckboxGroup](awesome-me-webawesome-wacheckboxgroup.md) |
| 0.42 | 1 | [PaginationPage](../huntabyte-bits-ui/bits-ui-paginationpage.md) |
| 0.42 | 3 | [TabsTrigger](../huntabyte-bits-ui/bits-ui-tabstrigger.md), [ToggleGroupItem](../huntabyte-bits-ui/bits-ui-togglegroupitem.md), [ToolbarGroupItem](../huntabyte-bits-ui/bits-ui-toolbargroupitem.md) |
| 0.42 | 1 | [WaPage](awesome-me-webawesome-wapage.md) |
| 0.42 | 1 | [ScrollAreaScrollbarShared](../huntabyte-bits-ui/bits-ui-scrollareascrollbarshared.md) |
| 0.42 | 1 | [Chip](../acme-design-system/fixture-feature-vue-indirection-chip.md) |
| 0.43 | 1 | [Arrow](../huntabyte-bits-ui/bits-ui-arrow.md) |
| 0.43 | 1 | [Tag](../acme-design-system/fixture-feature-unshipped-demo-tag.md) |
| 0.43 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.43 | 2 | [MenubarTrigger](../huntabyte-bits-ui/bits-ui-menubartrigger.md), [SelectTrigger](../huntabyte-bits-ui/bits-ui-selecttrigger.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 7. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/webawesome/src/components/breadcrumb-item/breadcrumb-item.ts`
- Read on 2026-12-02
- Fingerprint `15cf1a619909`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
