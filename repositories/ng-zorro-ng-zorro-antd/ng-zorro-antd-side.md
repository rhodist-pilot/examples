---
component: NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/side/side.component.ts:Side
name: Side
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 0.0.0-NOT-USED
score: 65.62
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0.1
  i18n: 0.6222
  performance: 0.9768
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - import-hygiene
  - pluralization
  - state-coverage
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/demos/navigation-menu-no-viewport-demo.svelte:NavigationMenuNoViewportDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/navigation-menu-demo.svelte:NavigationMenuDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/navigation-menu-demo-force-mount.svelte:NavigationMenuDemoForceMount
  - huntabyte/bits-ui#docs/src/lib/components/demos/navigation-menu-no-hover-demo.svelte:NavigationMenuNoHoverDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/navigation-menu-submenu-demo.svelte:NavigationMenuSubmenuDemo
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: cb124046abe3
---

# Side

[← all components](../../README.md) · 65.6 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Side
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Side"]{1.000, 1.000, 0.100, 0.000, 0.977, 0.938, 1.000, 0.622, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 1 of 5 | 10%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 98% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 62% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

24 elements, nested 7 deep: 0 interactive, 7 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ul
├─ li                   when page is 'docs'
│  └─ a
│     └─ span           text from prop
├─ li                   when page is not 'docs' and page is 'components'
│  └─ a
│     └─ span           text from computed
├─ li                   when page is not 'docs' and page is 'components'
│  └─ a
│     └─ span           text from computed
├─ li                   when page is not 'docs' and page is 'components'
│  └─ ul
│     └─ li
│        └─ a
│           └─ span     text from prop
│              └─ span  text from prop
└─ li                   when page is not 'docs' and page is not 'components' and page is 'experimental'
   └─ ul
      └─ li
         └─ a
            └─ span     text from prop
               └─ span  text from prop
nz-tag                  text from prop  ·  when semantic is true
nz-tag                  text from prop  ·  when semantic is false
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-tag** — Rhodist could not tell what kind of element \<nz-tag> is.
- (~) **nz-tag** — Rhodist could not tell what kind of element \<nz-tag> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Side
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Side: [0.93, 0.50] radius: 8, color: #1a7f37
    NavigationMenuNoViewportDemo: [0.82, 0.10]
    NavigationMenuDemo +2 tied: [0.82, 0.10]
    NavigationMenuSubmenuDemo: [0.60, 0.10]
    Navigation: [0.59, 0.74]
    NavigationMenuSubmenuViewportDemo: [0.32, 0.10]
    TooltipDemoSkipDelay: [0.23, 0.10]
    Listbox: [0.12, 0.39]
    ContextMenuDemoNested: [0.08, 0.12]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 1 | [NavigationMenuNoViewportDemo](../huntabyte-bits-ui/docs-navigationmenunoviewportdemo.md) |
| 0.29 | 3 | [NavigationMenuDemo](../huntabyte-bits-ui/docs-navigationmenudemo.md), [NavigationMenuDemoForceMount](../huntabyte-bits-ui/docs-navigationmenudemoforcemount.md), [NavigationMenuNoHoverDemo](../huntabyte-bits-ui/docs-navigationmenunohoverdemo.md) |
| 0.30 | 1 | [NavigationMenuSubmenuDemo](../huntabyte-bits-ui/docs-navigationmenusubmenudemo.md) |
| 0.30 | 1 | [Navigation](ng-zorro-antd-navigation.md) |
| 0.31 | 1 | [NavigationMenuSubmenuViewportDemo](../huntabyte-bits-ui/docs-navigationmenusubmenuviewportdemo.md) |
| 0.32 | 1 | [TooltipDemoSkipDelay](../huntabyte-bits-ui/docs-tooltipdemoskipdelay.md) |
| 0.32 | 1 | [Listbox](../tailwindlabs-headlessui/playground-vue-listbox.md) |
| 0.32 | 1 | [ContextMenuDemoNested](../huntabyte-bits-ui/docs-contextmenudemonested.md) |
| 0.32 | 1 | [SimpleTabs](../tailwindlabs-headlessui/playground-vue-simpletabs.md) |
| 0.33 | 1 | [Home](../tailwindlabs-headlessui/playground-vue-home.md) |
| 0.33 | 1 | [VirtualExample](../tailwindlabs-headlessui/playground-vue-virtualexample.md) |
| 0.33 | 3 | [ComboboxCountries](../tailwindlabs-headlessui/playground-vue-comboboxcountries.md), [ComboboxOpenOnFocus](../tailwindlabs-headlessui/playground-vue-comboboxopenonfocus.md), [ComboboxWithPureTailwind](../tailwindlabs-headlessui/playground-vue-comboboxwithpuretailwind.md) |
| 0.33 | 1 | [PropsTable](../huntabyte-bits-ui/docs-propstable.md) |
| 0.33 | 1 | [A11yReport](../leboncoin-spark-web/spark-a11yreport.md) |
| 0.34 | 1 | [ApiSection](../huntabyte-bits-ui/docs-apisection.md) |
| 0.34 | 1 | [PopoverDemoHover](../huntabyte-bits-ui/docs-popoverdemohover.md) |
| 0.34 | 1 | [TooltipDemoTether](../huntabyte-bits-ui/docs-tooltipdemotether.md) |
| 0.35 | 1 | [BitsConfigTest](../sveltejs-kit/tests-bitsconfigtest.md) |
| 0.35 | 1 | [Tabs](../tailwindlabs-headlessui/playground-vue-tabs.md) |
| 0.35 | 1 | [DataAttrsValueContentMobile](../huntabyte-bits-ui/docs-dataattrsvaluecontentmobile.md) |
| 0.35 | 1 | [AccordionDemo](../huntabyte-bits-ui/docs-accordiondemo.md) |
| 0.35 | 2 | [AvatarDemoLinkPreview](../huntabyte-bits-ui/docs-avatardemolinkpreview.md), [LinkPreviewDemo](../huntabyte-bits-ui/docs-linkpreviewdemo.md) |
| 0.35 | 1 | [DropdownMenuDemo](../huntabyte-bits-ui/docs-dropdownmenudemo.md) |
| 0.35 | 1 | [ContextMenuDemo](../huntabyte-bits-ui/docs-contextmenudemo.md) |
| 0.35 | 1 | [NzListItemActions](ng-zorro-antd-nzlistitemactions.md) |
| 0.35 | 1 | [DropdownMenuDemoNested](../huntabyte-bits-ui/docs-dropdownmenudemonested.md) |
| 0.35 | 1 | [MultipleElements](../tailwindlabs-headlessui/playground-vue-playgrounds-vue-src-components-listbox-multiple-elements-multipleelements.md) |
| 0.36 | 2 | [ComboboxDemo](../huntabyte-bits-ui/docs-comboboxdemo.md), [ComboboxDemoAutoScrollDelay](../huntabyte-bits-ui/docs-comboboxdemoautoscrolldelay.md) |
| 0.36 | 1 | [BackgroundColorPreview](../leboncoin-spark-web/spark-backgroundcolorpreview.md) |
| 0.36 | 1 | [MenuWithTransition](../tailwindlabs-headlessui/playground-vue-menuwithtransition.md) |
| 0.36 | 1 | [DialogDemoNested](../huntabyte-bits-ui/docs-dialogdemonested.md) |
| 0.36 | 1 | [Menu](../tailwindlabs-headlessui/playground-vue-menu.md) |
| 0.36 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.36 | 1 | [CommandPaletteWithGroups](../tailwindlabs-headlessui/playground-vue-commandpalettewithgroups.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `scripts/site/doc/app/side/side.component.ts`
- Read on 2026-12-02
- Fingerprint `cb124046abe3`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
