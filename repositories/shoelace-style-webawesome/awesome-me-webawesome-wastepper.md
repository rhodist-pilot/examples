---
component: shoelace-style/webawesome#packages/webawesome/src/components/stepper/stepper.ts:WaStepper
name: WaStepper
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 74.78
dimensions:
  accessibility: null
  api-design: 0.8667
  code-quality: 0.9167
  composition: 0.625
  dependencies: 0.5
  documentation: 0.5
  i18n: null
  performance: 0.1667
  resilience: 0.5
  security: 1
  testing: 0.78
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - changelog
  - edge-case-coverage
  - error-containment
  - few-runtime-dependencies
  - import-hygiene
  - loading-state-handling
  - no-known-vulnerabilities
  - ssr-compatibility
  - state-coverage
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/avatar/avatar.ts:WaAvatar
  - shoelace-style/webawesome#packages/webawesome/src/components/format-bytes/format-bytes.ts:WaFormatBytes
  - shoelace-style/webawesome#packages/webawesome/docs/assets/scripts/component-anatomy.js:ComponentAnatomy
  - acme/design-system#feature-lit-base-class/src/internal/form-element.ts:AcmeFormElement
  - tusen-ai/naive-ui#src/loading-bar/src/LoadingBar.tsx:LoadingBar
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 584c7b6a7e22
---

# WaStepper

[← all components](../../README.md) · 74.8 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaStepper
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["WaStepper"]{1.000, 0.867, 0.500, 0.780, 0.167, 0.917, 0.500, 0.500, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 11 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 87% |
| Documentation | 0.10 | 70% | 2 of 6 | 50%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 78% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Typed inputs | API Design | 60% | Every input declares its type. | Add types to every public input. Untyped: active, label. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 165756 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 33590 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read what the component renders.** Rhodist could not work out from the source code what the component renders, usually because it is built in a way Rhodist cannot follow yet. The checks that look at what it renders are left out rather than passed. Left out: Semantic elements (Accessibility), Valid roles (Accessibility), Required annotations (Accessibility), Defined annotations (Accessibility), Annotation values (Accessibility), Exposed controls (Accessibility), Labels from the page (Accessibility), Button names (Accessibility), Link names (Accessibility), Form field names (Accessibility), Image names (Accessibility).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

> [!WARNING]
>
> Rhodist could not work out what this component renders. Accessibility is left out of its score rather than scored, because every accessibility check looks at what the component renders.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaStepper
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaStepper: [0.93, 0.50] radius: 8, color: #1a7f37
    WaAvatar: [0.82, 0.47]
    WaFormatBytes: [0.55, 0.40]
    ComponentAnatomy: [0.49, 0.13]
    AcmeFormElement: [0.26, 0.55]
    LoadingBar: [0.24, 0.19]
    WaAccordion: [0.19, 0.47]
    Dist · vitejs/plugin-vue +1 tied: [0.13, 0.10]
    GlobalStyle: [0.08, 0.24]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [WaAvatar](awesome-me-webawesome-waavatar.md) |
| 0.29 | 1 | [WaFormatBytes](awesome-me-webawesome-waformatbytes.md) |
| 0.29 | 1 | [ComponentAnatomy](awesome-me-webawesome-componentanatomy.md) |
| 0.30 | 1 | [AcmeFormElement](../acme-design-system/fixture-feature-lit-base-class-acmeformelement.md) |
| 0.30 | 1 | [LoadingBar](../tusen-ai-naive-ui/naive-ui-loadingbar.md) |
| 0.30 | 1 | [WaAccordion](awesome-me-webawesome-waaccordion.md) |
| 0.30 | 2 | [Dist · @vitejs/plugin-vue](../vitejs-vite-plugin-vue/vitejs-plugin-vue-dist.md), [Dist · @vitejs/plugin-vue](../vitejs-vite-plugin-vue/vitejs-plugin-vue-dist.md) |
| 0.30 | 1 | [GlobalStyle](../tusen-ai-naive-ui/naive-ui-globalstyle.md) |
| 0.30 | 1 | [RenderFilter](../tusen-ai-naive-ui/naive-ui-renderfilter.md) |
| 0.31 | 1 | [ComponentItem](../leboncoin-spark-android/spark-catalog-componentitem.md) |
| 0.31 | 1 | [WebAwesomeElement](awesome-me-webawesome-webawesomeelement.md) |
| 0.31 | 1 | [AcmeElement](../acme-design-system/fixture-feature-lit-base-class-acmeelement.md) |
| 0.31 | 1 | [CompositeItem](../floating-ui-floating-ui/floating-ui-react-compositeitem.md) |
| 0.31 | 1 | [CodeHighlighter](../ant-design-x/ant-design-x-codehighlighter.md) |
| 0.31 | 1 | [WaFormatNumber](awesome-me-webawesome-waformatnumber.md) |
| 0.31 | 1 | [WebAwesomeFormAssociatedElement](awesome-me-webawesome-webawesomeformassociatedelement.md) |
| 0.31 | 2 | [StepperAnimateScenario](../leboncoin-spark-android/spark-catalog-stepperanimatescenario.md), [StepperInputAnimateScenario](../leboncoin-spark-android/spark-catalog-stepperinputanimatescenario.md) |
| 0.31 | 1 | [ContextMenuTrigger](../mui-base-ui/base-ui-react-contextmenutrigger.md) |
| 0.32 | 1 | [MyCustomElement](../tailwindlabs-headlessui/playground-react-mycustomelement.md) |
| 0.32 | 1 | [RenderSorter](../tusen-ai-naive-ui/naive-ui-rendersorter.md) |
| 0.32 | 1 | [CalendarSpreadPropsTest](../sveltejs-kit/tests-calendarspreadpropstest.md) |
| 0.32 | 1 | [WaInclude](awesome-me-webawesome-wainclude.md) |
| 0.32 | 1 | [NzListItemAction](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemaction.md) |
| 0.32 | 1 | [TooltipPanel](../tailwindlabs-headlessui/headlessui-react-tooltippanel.md) |
| 0.32 | 1 | [WaResizeObserver](awesome-me-webawesome-waresizeobserver.md) |
| 0.32 | 1 | [CheckboxCardImageContentExample](../leboncoin-spark-android/spark-catalog-checkboxcardimagecontentexample.md) |
| 0.32 | 5 | [LegacyClient](../sveltejs-svelte/svelte-legacyclient.md), [LegacyServer](../sveltejs-svelte/svelte-legacyserver.md), [Migrate](../sveltejs-svelte/svelte-migrate.md), [Print](../sveltejs-svelte/svelte-print.md), [Server](../sveltejs-svelte/svelte-server.md) |
| 0.32 | 2 | [MainButton](../leboncoin-spark-android/spark-catalog-catalog-examples-samples-dialog-modal-modalsample-9ccf9745-mainbutton.md), [SupportButton](../leboncoin-spark-android/spark-catalog-catalog-examples-samples-dialog-modal-modalsample-9ccf9745-supportbutton.md) |
| 0.32 | 1 | [TrackScrollJank](../leboncoin-spark-android/spark-catalog-trackscrolljank.md) |
| 0.32 | 1 | [Highlight](../tusen-ai-naive-ui/naive-ui-highlight.md) |
| 0.33 | 1 | [TeleportStub](../vuejs-test-utils/vue-test-utils-teleportstub.md) |
| 0.33 | 2 | [SelectGroupHeader](../tusen-ai-naive-ui/naive-ui-selectgroupheader.md), [SelectOption](../tusen-ai-naive-ui/naive-ui-selectoption.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/webawesome/src/components/stepper/stepper.ts`
- Read on 2026-12-02
- Fingerprint `584c7b6a7e22`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
