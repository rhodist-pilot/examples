---
component: huntabyte/bits-ui#docs/src/lib/components/demos/tabs-demo.svelte:TabsDemo
name: TabsDemo
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 57.59
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.9375
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.9748
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - import-hygiene
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - rhodist-pilot/primitives#apps/ssr-testing/app/slot/page.tsx:Page
  - huntabyte/bits-ui#docs/src/lib/components/demos/collapsible-hidden-until-found-demo.svelte:CollapsibleHiddenUntilFoundDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/separator-demo.svelte:SeparatorDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/avatar-demo-link-preview.svelte:AvatarDemoLinkPreview
  - huntabyte/bits-ui#docs/src/lib/components/demos/link-preview-demo.svelte:LinkPreviewDemo
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 0c8e2faa132c
---

# TabsDemo

[← all components](../../README.md) · 57.6 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TabsDemo
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["TabsDemo"]{1.000, 0.500, 0.000, 0.000, 0.975, 0.938, 1.000, 0.000, 0.375, 1.000}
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
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 97% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 12 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

33 elements, nested 7 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ Tabs.Root
   ├─ Tabs.List
   │  ├─ Tabs.Trigger       "Outbound"
   │  └─ Tabs.Trigger       "Inbound"
   ├─ Tabs.Content
   │  └─ div
   │     ├─ div
   │     │  ├─ h4           name "Prague"
   │     │  └─ p            name "06:05"
   │     ├─ div
   │     │  └─ p            name "3h 30m"
   │     ├─ div
   │     │  ├─ h4           name "Malaga"
   │     │  └─ p            name "06:05"
   │     └─ div
   │        ├─ hr
   │        └─ div
   │           └─ Airplane
   └─ Tabs.Content
      └─ div
         ├─ div
         │  ├─ h4           name "Malaga"
         │  └─ p            name "07:25"
         ├─ div
         │  └─ p            name "3h 20m"
         ├─ div
         │  ├─ h4           name "Prague"
         │  └─ p            name "10:45"
         └─ div
            ├─ hr
            └─ div
               └─ Airplane
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Tabs.Trigger** — Text written directly into the component, not through translation.
- (i) **Tabs.Trigger** — Text written directly into the component, not through translation.
- (i) **h4** — Text written directly into the component, not through translation.
- (i) **p** — Text written directly into the component, not through translation.
- (i) **p** — Text written directly into the component, not through translation.
- (i) **h4** — Text written directly into the component, not through translation.
- (i) **p** — Text written directly into the component, not through translation.
- (i) **h4** — Text written directly into the component, not through translation.
- (i) **p** — Text written directly into the component, not through translation.
- (i) **p** — Text written directly into the component, not through translation.
- (i) **h4** — Text written directly into the component, not through translation.
- (i) **p** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Airplane](../haruaki07-phosphor-svelte/a/phosphor-svelte-airplane.md) | `phosphor-svelte/lib/Airplane` | 58.8 |
| [Tabs.Content](../leboncoin-spark-web/spark-ui-components-tabs-content.md) | `bits-ui` | 83.2 |
| [Tabs.List](../leboncoin-spark-web/spark-ui-components-tabs-list.md) | `bits-ui` | 82.7 |
| Tabs.Root | `bits-ui` | _not audited_ |
| [Tabs.Trigger](../leboncoin-spark-web/spark-ui-components-tabs-trigger.md) | `bits-ui` | 83.1 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title TabsDemo
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TabsDemo: [0.93, 0.50] radius: 8, color: #1a7f37
    Page · repo/ssr-testing: [0.82, 0.52]
    CollapsibleHiddenUntilFoundDemo: [0.72, 0.50]
    SeparatorDemo: [0.47, 0.53]
    AvatarDemoLinkPreview +1 tied: [0.43, 0.50]
    BitsConfigTest: [0.13, 0.90]
    Page · repo/ssr-testing: [0.08, 0.57]
    PopoverDemoHover: [0.08, 0.66]
    TooltipDemoTether: [0.08, 0.53]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.12 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-page-page.md) |
| 0.14 | 1 | [CollapsibleHiddenUntilFoundDemo](docs-collapsiblehiddenuntilfounddemo.md) |
| 0.17 | 1 | [SeparatorDemo](docs-separatordemo.md) |
| 0.18 | 2 | [AvatarDemoLinkPreview](docs-avatardemolinkpreview.md), [LinkPreviewDemo](docs-linkpreviewdemo.md) |
| 0.22 | 1 | [BitsConfigTest](../sveltejs-kit/tests-bitsconfigtest.md) |
| 0.23 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-rsc-page-page.md) |
| 0.23 | 1 | [PopoverDemoHover](docs-popoverdemohover.md) |
| 0.23 | 1 | [TooltipDemoTether](docs-tooltipdemotether.md) |
| 0.24 | 2 | [Error · next](../vercel-next-js/next-error.md), [Error · next](../vercel-next-js/next-error.md) |
| 0.24 | 1 | [CardSound](docs-cardsound.md) |
| 0.24 | 2 | [RatingGroupDemoNoHover](docs-ratinggroupdemonohover.md), [RatingGroupDemoRtl](docs-ratinggroupdemortl.md) |
| 0.24 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) |
| 0.25 | 2 | [DataAttrsValueContent](docs-dataattrsvaluecontent.md), [PropsTypeContent](docs-propstypecontent.md) |
| 0.25 | 1 | [DataAttrsValueContentMobile](docs-dataattrsvaluecontentmobile.md) |
| 0.25 | 1 | [SizesExample](../leboncoin-spark-android/spark-catalog-sizesexample.md) |
| 0.25 | 1 | [AppearExample](../tailwindlabs-headlessui/playground-react-appearexample.md) |
| 0.25 | 1 | [FiveSegmentTypesExample](../leboncoin-spark-android/spark-catalog-fivesegmenttypesexample.md) |
| 0.25 | 1 | [AccordionDemoCheckoutSteps](docs-accordiondemocheckoutsteps.md) |
| 0.25 | 1 | [DialogDemoNested](docs-dialogdemonested.md) |
| 0.25 | 1 | [Index](../tailwindlabs-headlessui/playground-react-index.md) |
| 0.25 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-portal-page-page.md) |
| 0.26 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-select-page-page.md) |
| 0.26 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-menu-menu-with-transition-and-popper-c899d54f-home.md) |
| 0.26 | 1 | [DialogTooltipTest](../sveltejs-kit/tests-dialogtooltiptest.md) |
| 0.26 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-transition-home.md) |
| 0.26 | 1 | [MeterDemo](docs-meterdemo.md) |
| 0.26 | 1 | [ExampleMenu](../tailwindlabs-headlessui/playground-react-examplemenu.md) |
| 0.26 | 1 | [App](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) |
| 0.26 | 2 | [CustomColorsExample](../leboncoin-spark-android/spark-catalog-customcolorsexample.md), [ThreeSegmentTypesExample](../leboncoin-spark-android/spark-catalog-threesegmenttypesexample.md) |
| 0.26 | 1 | [CollapsibleDemo](docs-collapsibledemo.md) |
| 0.26 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-one-time-password-field-page-page.md) |
| 0.27 | 1 | [DialogDemo](docs-dialogdemo.md) |
| 0.27 | 1 | [CssVarsDetailsMobile](docs-cssvarsdetailsmobile.md) |
| 0.27 | 1 | [ProgressDemo](docs-progressdemo.md) |
| 0.27 | 1 | [PropsTypeContentMobile](docs-propstypecontentmobile.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/demos/tabs-demo.svelte`
- Read on 2026-12-02
- Fingerprint `0c8e2faa132c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
