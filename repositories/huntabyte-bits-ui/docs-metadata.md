---
component: huntabyte/bits-ui#docs/src/lib/components/metadata.svelte:Metadata
name: Metadata
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 55.51
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 0.9375
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 1
  resilience: 0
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
  - empty-state-handling
  - error-containment
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - pluralization
  - state-coverage
  - style-overrides
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/ComponentsScreen.kt:ComponentsListScreen
  - svecosystem/mode-watcher#dist/components/mode-watcher-full.svelte:ModeWatcherFull
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/progress/tracker/ProgressTracker.kt:StepLabel
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/example/ExampleItem.kt:ExampleItem
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/themes/ThemePicker.kt:ThemePicker
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 69a887a07427
---

# Metadata

[← all components](../../README.md) · 55.5 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Metadata
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Metadata"]{1.000, 0.600, 0.000, 0.000, 1.000, 0.938, 1.000, 0.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 0%, below threshold |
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
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: title, ogImage, description, keywords. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 4 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

No elements. Rhodist read the component, and it renders nothing itself, like a provider or a component that only adds behavior.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [DocPage](docs-docpage.md) | 60.1 |

## How it compares

```mermaid
quadrantChart
    title Metadata
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Metadata: [0.93, 0.50] radius: 8, color: #1a7f37
    ComponentsListScreen: [0.82, 0.53]
    ModeWatcherFull: [0.46, 0.74]
    StepLabel: [0.28, 0.90]
    ExampleItem: [0.26, 0.67]
    ThemePicker: [0.25, 0.74]
    ComponentConfiguratorItem: [0.23, 0.78]
    FontScaleItem: [0.12, 0.77]
    QRcodeStatus: [0.08, 0.86]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.14 | 1 | [ComponentsListScreen](../leboncoin-spark-android/spark-catalog-spark-catalog-configurator-componentsscreen-b250e923-componentslistscreen.md) |
| 0.19 | 1 | [ModeWatcherFull](../svecosystem-mode-watcher/mode-watcher-modewatcherfull.md) |
| 0.21 | 1 | [StepLabel](../leboncoin-spark-android/spark-steplabel.md) |
| 0.21 | 1 | [ExampleItem](../leboncoin-spark-android/spark-catalog-exampleitem.md) |
| 0.21 | 1 | [ThemePicker](../leboncoin-spark-android/spark-catalog-themepicker.md) |
| 0.22 | 1 | [ComponentConfiguratorItem](../leboncoin-spark-android/spark-catalog-componentconfiguratoritem.md) |
| 0.23 | 1 | [FontScaleItem](../leboncoin-spark-android/spark-catalog-fontscaleitem.md) |
| 0.23 | 1 | [QRcodeStatus](../ant-design-ant-design/antd-qrcodestatus.md) |
| 0.23 | 7 | [CalendarDemo](docs-calendardemo.md), [CalendarDemoMax](docs-calendardemomax.md), [CalendarDemoSelects](docs-calendardemoselects.md), [PaginationDemo](docs-paginationdemo.md), [PinInputDemo](docs-pininputdemo.md), [RatingGroupDemo](docs-ratinggroupdemo.md) and 1 more |
| 0.24 | 1 | [Projects](docs-docs-src-lib-components-examples-command-vercel-projects-projects.md) |
| 0.24 | 3 | [DateField](docs-datefield.md), [TooltipDemoSingleton](docs-tooltipdemosingleton.md), [TooltipDemoSingletonForceMount](docs-tooltipdemosingletonforcemount.md) |
| 0.24 | 1 | [DraggableCore](../react-grid-layout-react-draggable/react-draggable-draggablecore.md) |
| 0.24 | 9 | [AppCss](docs-appcss.md), [Fragment](../sveltejs-svelte/svelte-fragment.md), [IsUsingKeyboardTest](../sveltejs-kit/tests-isusingkeyboardtest.md), [Legacy](../sveltejs-svelte/svelte-legacy.md), [PortalWrapper](../react-component-util/rc-component-util-portalwrapper.md), [Render](../sveltejs-svelte/svelte-render.md) and 3 more |
| 0.24 | 3 | [ColorSample](../leboncoin-spark-android/spark-catalog-colorsample.md), [DirectiveTestHost](../angular-angular/angular-core-directivetesthost.md), [Src](../sveltejs-language-tools/svelte-check-src.md) |
| 0.24 | 1 | [DefaultRenderEmpty](../ant-design-ant-design/antd-defaultrenderempty.md) |
| 0.24 | 1 | [ScrollLock](bits-ui-scrolllock.md) |
| 0.25 | 1 | [SwitchCardPreviewContent](../leboncoin-spark-android/spark-switchcardpreviewcontent.md) |
| 0.25 | 2 | [SelectGroupHeader](../tusen-ai-naive-ui/naive-ui-selectgroupheader.md), [SelectOption](../tusen-ai-naive-ui/naive-ui-selectoption.md) |
| 0.25 | 1 | [MenuMask](../tusen-ai-naive-ui/naive-ui-menumask.md) |
| 0.25 | 1 | [TooltipTetherRegistryTest](../sveltejs-kit/tests-tooltiptetherregistrytest.md) |
| 0.25 | 1 | [CalendarSelectsTest](../sveltejs-kit/tests-calendarselectstest.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 9. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/metadata.svelte`
- Read on 2026-12-02
- Fingerprint `69a887a07427`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
