---
component: huntabyte/bits-ui#docs/src/lib/components/homepage/card-air.svelte:CardAir
name: CardAir
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 52.1
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.9375
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.9826
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 0.8889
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
  - token-resolution-safety
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/homepage/card-timer.svelte:CardTimer
  - tailwindlabs/headlessui#playgrounds/react/page-examples/listbox/listbox-overlaps.tsx:Home
  - tailwindlabs/headlessui#playgrounds/react/page-examples/listbox/listbox-with-pure-tailwind.tsx:Home
  - tailwindlabs/headlessui#playgrounds/vue/src/components/combobox/combobox-countries.vue:ComboboxCountries
  - tailwindlabs/headlessui#playgrounds/vue/src/components/combobox/combobox-open-on-focus.vue:ComboboxOpenOnFocus
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: b4b7f7db781a
---

# CardAir

[← all components](../../README.md) · 52.1 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title CardAir
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["CardAir"]{0.889, 0.500, 0.000, 0.000, 0.983, 0.938, 1.000, 0.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 3 of 4 | 89% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 3 · 2 could not be checked | 98% |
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
| Token resolution safety | Design Token Compliance | 0% | Every token the component references renders something sensible if the token is missing. | 1 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 5 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

25 elements, nested 7 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ div                       1 styles
└─ div
   ├─ div
   │  ├─ Tabs.Root
   │  │  ├─ Tabs.Content
   │  │  │  └─ span          name "21"
   │  │  ├─ Tabs.Content
   │  │  │  └─ span          name "69"
   │  │  └─ Tabs.List
   │  │     ├─ Tabs.Trigger  "°C"
   │  │     └─ Tabs.Trigger  "°F"
   │  └─ div
   │     ├─ div
   │     │  └─ Fan
   │     └─ div              name "AirConditioner"
   │        └─ br
   └─ div
      ├─ div
      │  ├─ div              when temps is true
      │  │  └─ div
      │  └─ div
      │     └─ svg
      │        └─ path
      └─ HomeSlider
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **span** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.
- (i) **Tabs.Trigger** — Text written directly into the component, not through translation.
- (i) **Tabs.Trigger** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.
- (~) **br** — Rhodist could not tell what kind of element \<br> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Fan](../haruaki07-phosphor-svelte/f/phosphor-svelte-fan.md) | `phosphor-svelte/lib/Fan` | 58.8 |
| [HomeSlider](docs-homeslider.md) | `#lib/components/homepage/home-slider.svelte` | 59.3 |
| [Tabs.Content](../leboncoin-spark-web/spark-ui-components-tabs-content.md) | `bits-ui` | 83.2 |
| [Tabs.List](../leboncoin-spark-web/spark-ui-components-tabs-list.md) | `bits-ui` | 82.7 |
| Tabs.Root | `bits-ui` | _not audited_ |
| [Tabs.Trigger](../leboncoin-spark-web/spark-ui-components-tabs-trigger.md) | `bits-ui` | 83.1 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title CardAir
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CardAir: [0.93, 0.50] radius: 8, color: #1a7f37
    CardTimer: [0.82, 0.45]
    Home · playground-react +1 tied: [0.43, 0.47]
    ComboboxCountries +2 tied: [0.30, 0.70]
    Home · playground-react: [0.29, 0.59]
    Home · playground-react: [0.29, 0.55]
    ExampleMenu: [0.27, 0.55]
    CardSound: [0.22, 0.61]
    DropdownWithAdjacentButtons: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.18 | 1 | [CardTimer](docs-cardtimer.md) |
| 0.23 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-listbox-overlaps-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-listbox-listbox-with-pure-tailwind-ba307042-home.md) |
| 0.25 | 3 | [ComboboxCountries](../tailwindlabs-headlessui/playground-vue-comboboxcountries.md), [ComboboxOpenOnFocus](../tailwindlabs-headlessui/playground-vue-comboboxopenonfocus.md), [ComboboxWithPureTailwind](../tailwindlabs-headlessui/playground-vue-comboboxwithpuretailwind.md) |
| 0.25 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-menu-menu-with-transition-and-popper-c899d54f-home.md) |
| 0.25 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-transition-home.md) |
| 0.25 | 1 | [ExampleMenu](../tailwindlabs-headlessui/playground-react-examplemenu.md) |
| 0.26 | 1 | [CardSound](docs-cardsound.md) |
| 0.28 | 1 | [DropdownWithAdjacentButtons](../leboncoin-spark-web/spark-dropdownwithadjacentbuttons.md) |
| 0.28 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-floating-ui-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-popper-home.md) |
| 0.28 | 1 | [BackgroundColorPreview](../leboncoin-spark-web/spark-backgroundcolorpreview.md) |
| 0.28 | 1 | [TooltipDemoSkipDelay](docs-tooltipdemoskipdelay.md) |
| 0.28 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-react-page-examples-combobox-combobox-open-on-focus-1c87aa2d-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-combobox-combobox-with-pure-tailwind-7d0de562-home.md) |
| 0.28 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) |
| 0.28 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-combobox-countries-home.md) |
| 0.28 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-rsc-page-page.md) |
| 0.29 | 1 | [MenuWithTransition](../tailwindlabs-headlessui/playground-vue-menuwithtransition.md) |
| 0.29 | 1 | [Menu](../tailwindlabs-headlessui/playground-vue-menu.md) |
| 0.29 | 1 | [Listbox](../tailwindlabs-headlessui/playground-vue-listbox.md) |
| 0.29 | 1 | [MultipleElements](../tailwindlabs-headlessui/playground-vue-playgrounds-vue-src-components-listbox-multiple-elements-multipleelements.md) |
| 0.29 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-portal-page-page.md) |
| 0.29 | 1 | [CalendarDemoPresets](docs-calendardemopresets.md) |
| 0.30 | 1 | [ContextMenuDemoNested](docs-contextmenudemonested.md) |
| 0.30 | 1 | [SimpleTabs](../tailwindlabs-headlessui/playground-vue-simpletabs.md) |
| 0.30 | 1 | [TextColorPreview](../leboncoin-spark-web/spark-textcolorpreview.md) |
| 0.30 | 1 | [AppearExample](../tailwindlabs-headlessui/playground-react-appearexample.md) |
| 0.30 | 1 | [CollapsibleHiddenUntilFoundDemo](docs-collapsiblehiddenuntilfounddemo.md) |
| 0.30 | 1 | [CommandPaletteWithGroups](../tailwindlabs-headlessui/playground-vue-commandpalettewithgroups.md) |
| 0.30 | 1 | [CommandPalette](../tailwindlabs-headlessui/playground-vue-commandpalette.md) |
| 0.30 | 1 | [PropsTable](docs-propstable.md) |
| 0.30 | 1 | [BitsConfigTest](../sveltejs-kit/tests-bitsconfigtest.md) |
| 0.30 | 1 | [ProgressTrackerIndicatorView](../leboncoin-spark-ios/sparkcomponentprogresstracker-progresstrackerindicatorview.md) |
| 0.30 | 1 | [OutlineColorPreview](../leboncoin-spark-web/spark-outlinecolorpreview.md) |
| 0.31 | 2 | [RatingGroupDemoNoHover](docs-ratinggroupdemonohover.md), [RatingGroupDemoRtl](docs-ratinggroupdemortl.md) |
| 0.31 | 1 | [LinearCommand](docs-linearcommand.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/homepage/card-air.svelte`
- Read on 2026-12-02
- Fingerprint `b4b7f7db781a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
