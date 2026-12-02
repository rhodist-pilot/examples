---
component: huntabyte/bits-ui#docs/src/lib/components/homepage/card-timer.svelte:CardTimer
name: CardTimer
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 50.54
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.9375
  composition: 0
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.9454
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 0.8889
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
  - pluralization
  - ssr-compatibility
  - state-coverage
  - style-overrides
  - test-existence
  - token-resolution-safety
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/homepage/card-sound.svelte:CardSound
  - huntabyte/bits-ui#docs/src/lib/components/homepage/card-air.svelte:CardAir
  - huntabyte/bits-ui#docs/src/lib/components/demos/calendar-demo-presets.svelte:CalendarDemoPresets
  - sveltejs/kit#tests/src/tests/utilities/bits-config/bits-config-test.svelte:BitsConfigTest
  - huntabyte/bits-ui#docs/src/lib/components/demos/accordion-demo.svelte:AccordionDemo
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 9917b25ba340
---

# CardTimer

[← all components](../../README.md) · 50.5 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title CardTimer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["CardTimer"]{0.889, 0.500, 0.000, 0.000, 0.945, 0.938, 1.000, 0.000, 0.000, 0.000, 1.000}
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
| Performance | 0.05 | 60% | 3 of 3 · 2 could not be checked | 95% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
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
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Token resolution safety | Design Token Compliance | 0% | Every token the component references renders something sensible if the token is missing. | 2 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 1 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

19 elements, nested 8 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ div                     1 styles
├─ div                     1 styles
└─ div
   └─ div
      ├─ div
      │  ├─ div
      │  │  ├─ div         text from computed
      │  │  └─ div         name "Task:"
      │  │     ├─ span
      │  │     │  ├─ span
      │  │     │  └─ span
      │  │     └─ span     text from computed
      │  └─ div
      │     └─ div         text from computed  ·  when chips is true
      │        └─ X
      └─ div
         ├─ HomeSelect
         └─ HomeSwitch
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **div** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [HomeSelect](docs-homeselect.md) | `#lib/components/homepage/home-select.svelte` | 60.6 |
| [HomeSwitch](docs-homeswitch.md) | `#lib/components/homepage/home-switch.svelte` | 64.5 |
| [X](../haruaki07-phosphor-svelte/x/phosphor-svelte-x.md) | `phosphor-svelte/lib/X` | 58.8 |

## How it compares

```mermaid
quadrantChart
    title CardTimer
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CardTimer: [0.93, 0.50] radius: 8, color: #1a7f37
    CardSound: [0.82, 0.60]
    CardAir: [0.77, 0.53]
    CalendarDemoPresets: [0.36, 0.55]
    BitsConfigTest: [0.10, 0.90]
    AccordionDemo: [0.10, 0.58]
    CollapsibleHiddenUntilFoundDemo: [0.09, 0.65]
    RatingGroupDemoNoHover +1 tied: [0.08, 0.58]
    TooltipDemoTether: [0.08, 0.67]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.18 | 1 | [CardSound](docs-cardsound.md) |
| 0.18 | 1 | [CardAir](docs-cardair.md) |
| 0.23 | 1 | [CalendarDemoPresets](docs-calendardemopresets.md) |
| 0.26 | 1 | [BitsConfigTest](../sveltejs-kit/tests-bitsconfigtest.md) |
| 0.26 | 1 | [AccordionDemo](docs-accordiondemo.md) |
| 0.26 | 1 | [CollapsibleHiddenUntilFoundDemo](docs-collapsiblehiddenuntilfounddemo.md) |
| 0.26 | 2 | [RatingGroupDemoNoHover](docs-ratinggroupdemonohover.md), [RatingGroupDemoRtl](docs-ratinggroupdemortl.md) |
| 0.26 | 1 | [TooltipDemoTether](docs-tooltipdemotether.md) |
| 0.26 | 1 | [ContextMenuDemoNested](docs-contextmenudemonested.md) |
| 0.26 | 2 | [DataAttrsValueContent](docs-dataattrsvaluecontent.md), [PropsTypeContent](docs-propstypecontent.md) |
| 0.26 | 1 | [SizesExample](../leboncoin-spark-android/spark-catalog-sizesexample.md) |
| 0.26 | 1 | [TooltipDemoSkipDelay](docs-tooltipdemoskipdelay.md) |
| 0.26 | 2 | [ComboboxDemo](docs-comboboxdemo.md), [ComboboxDemoAutoScrollDelay](docs-comboboxdemoautoscrolldelay.md) |
| 0.26 | 1 | [MeterDemo](docs-meterdemo.md) |
| 0.26 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-rsc-page-page.md) |
| 0.26 | 1 | [PropsTable](docs-propstable.md) |
| 0.27 | 1 | [DataAttrsValueContentMobile](docs-dataattrsvaluecontentmobile.md) |
| 0.27 | 1 | [FiveSegmentTypesExample](../leboncoin-spark-android/spark-catalog-fivesegmenttypesexample.md) |
| 0.27 | 1 | [AvatarLetterState](../leboncoin-spark-android/spark-avatarletterstate.md) |
| 0.27 | 1 | [TooltipDemoDelayDuration](docs-tooltipdemodelayduration.md) |
| 0.27 | 1 | [BorderItemView](../leboncoin-spark-ios/sparkdemo-borderitemview.md) |
| 0.27 | 1 | [LayoutSpacingItemView](../leboncoin-spark-ios/sparkdemo-layoutspacingitemview.md) |
| 0.27 | 1 | [BackgroundColorPreview](../leboncoin-spark-web/spark-backgroundcolorpreview.md) |
| 0.27 | 1 | [DimItemView](../leboncoin-spark-ios/sparkdemo-dimitemview.md) |
| 0.27 | 1 | [ContextMenuRapidTest](../sveltejs-kit/tests-contextmenurapidtest.md) |
| 0.27 | 1 | [PopoverDemoHover](docs-popoverdemohover.md) |
| 0.27 | 1 | [ProgressDemo](docs-progressdemo.md) |
| 0.27 | 1 | [SeparatorDemo](docs-separatordemo.md) |
| 0.27 | 2 | [CustomColorsExample](../leboncoin-spark-android/spark-catalog-customcolorsexample.md), [ThreeSegmentTypesExample](../leboncoin-spark-android/spark-catalog-threesegmenttypesexample.md) |
| 0.27 | 1 | [SimpleTabs](../tailwindlabs-headlessui/playground-vue-simpletabs.md) |
| 0.28 | 1 | [BadgedBoxIntentPreview](../leboncoin-spark-android/spark-badgedboxintentpreview.md) |
| 0.28 | 1 | [DialogTooltipTest](../sveltejs-kit/tests-dialogtooltiptest.md) |
| 0.28 | 1 | [DropdownMenuScrollPaddingTest](../sveltejs-kit/tests-dropdownmenuscrollpaddingtest.md) |
| 0.28 | 1 | [DialogDemoNested](docs-dialogdemonested.md) |
| 0.28 | 1 | [ProgressTrackerIndicatorView](../leboncoin-spark-ios/sparkcomponentprogresstracker-progresstrackerindicatorview.md) |
| 0.28 | 1 | [TextColorPreview](../leboncoin-spark-web/spark-textcolorpreview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/homepage/card-timer.svelte`
- Read on 2026-12-02
- Fingerprint `9917b25ba340`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
