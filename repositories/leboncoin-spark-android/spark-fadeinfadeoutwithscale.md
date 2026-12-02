---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/snackbars/SnackbarHostAnimationUtils.kt:FadeInFadeOutWithScale
name: FadeInFadeOutWithScale
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 80.49
dimensions:
  accessibility: null
  api-design: 0.8333
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.3571
  i18n: null
  performance: 0.3334
  resilience: 0.5
  security: 1
  testing: 0.86
  token-compliance: 1
  versioning: null
findings: 9
failing:
  - component-description
  - error-containment
  - few-runtime-dependencies
  - input-naming
  - loading-state-handling
  - state-coverage
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/Backdrop.kt:BackdropStack
  - leboncoin/spark-android#spark-core/src/commonMain/kotlin/com/adevinta/spark/tools/modifiers/UsageOverlay.kt:SlotArea
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/divider/Divider.kt:LabelledDivider
  - leboncoin/spark-web#packages/components/src/carousel/CarouselSlides.tsx:Carousel.Slides
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/drawer/DismissibleNavigationDrawer.kt:DismissibleNavigationDrawer
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: "321573181557"
---

# FadeInFadeOutWithScale

[← all components](../../README.md) · 80.5 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title FadeInFadeOutWithScale
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["FadeInFadeOutWithScale"]{1.000, 0.833, 0.357, 0.860, 0.333, 1.000, 1.000, 0.500, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 2 of 6 | 36%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: content (slot). |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Box
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [SnackbarHost](spark-snackbarhost.md) | 82.9 |

## How it compares

```mermaid
quadrantChart
    title FadeInFadeOutWithScale
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FadeInFadeOutWithScale: [0.93, 0.50] radius: 8, color: #1a7f37
    BackdropStack: [0.82, 0.10]
    SlotArea: [0.33, 0.15]
    LabelledDivider: [0.26, 0.50]
    Carousel.Slides: [0.23, 0.46]
    DismissibleNavigationDrawer: [0.14, 0.50]
    LargeTopAppBar +1 tied: [0.13, 0.51]
    SnackbarHost: [0.08, 0.54]
    TabGroup: [0.08, 0.44]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [BackdropStack](spark-catalog-backdropstack.md) |
| 0.21 | 1 | [SlotArea](spark-core-slotarea.md) |
| 0.21 | 1 | [LabelledDivider](spark-labelleddivider.md) |
| 0.22 | 1 | [Carousel.Slides](../leboncoin-spark-web/spark-ui-components-carousel-slides.md) |
| 0.23 | 1 | [DismissibleNavigationDrawer](spark-dismissiblenavigationdrawer.md) |
| 0.23 | 2 | [LargeTopAppBar](spark-largetopappbar.md), [MediumTopAppBar](spark-mediumtopappbar.md) |
| 0.23 | 1 | [SnackbarHost](spark-snackbarhost.md) |
| 0.23 | 1 | [TabGroup](spark-tabgroup.md) |
| 0.23 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.23 | 1 | [SparkBadgedBox](spark-sparkbadgedbox.md) |
| 0.23 | 2 | [Slider.MaxValue](../leboncoin-spark-web/spark-ui-components-slider-maxvalue.md), [Slider.MinValue](../leboncoin-spark-web/spark-ui-components-slider-minvalue.md) |
| 0.23 | 1 | [ModalNavigationDrawer](spark-modalnavigationdrawer.md) |
| 0.23 | 1 | [Frozen](../tailwindlabs-headlessui/headlessui-react-frozen.md) |
| 0.23 | 1 | [TabsIndicator](../mui-base-ui/base-ui-react-tabsindicator.md) |
| 0.23 | 1 | [CatalogTabBar](spark-catalog-catalogtabbar.md) |
| 0.24 | 1 | [WaMarkdown](../shoelace-style-webawesome/awesome-me-webawesome-wamarkdown.md) |
| 0.24 | 1 | [SparkSegmentedGauge](spark-sparksegmentedgauge.md) |
| 0.24 | 1 | [BackLayerTransition](spark-catalog-backlayertransition.md) |
| 0.24 | 1 | [InternalPanel](../ant-design-ant-design/antd-internalpanel.md) |
| 0.24 | 1 | [UploadTrigger](../tusen-ai-naive-ui/naive-ui-uploadtrigger.md) |
| 0.24 | 1 | [Avatar.Placeholder](../leboncoin-spark-web/spark-ui-components-avatar-placeholder.md) |
| 0.24 | 1 | [Carousel.Controls](../leboncoin-spark-web/spark-ui-components-carousel-controls.md) |
| 0.24 | 1 | [Carousel.PagePicker](../leboncoin-spark-web/spark-ui-components-carousel-pagepicker.md) |
| 0.24 | 1 | [NavigationBarItemLayout](spark-catalog-navigationbaritemlayout.md) |
| 0.24 | 2 | [AnimatedButtons](../leboncoin-spark-web/spark-animatedbuttons.md), [Carousel.Viewport](../leboncoin-spark-web/spark-ui-components-carousel-viewport.md) |
| 0.25 | 1 | [PermanentDrawerSheet](spark-permanentdrawersheet.md) |
| 0.25 | 1 | [CommandWrapper](../huntabyte-bits-ui/docs-commandwrapper.md) |
| 0.25 | 2 | [Indicator · spark](spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.25 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.25 | 4 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md), [UploadDragger](../tusen-ai-naive-ui/naive-ui-uploaddragger.md) |
| 0.25 | 1 | [Transform](../react-component-color-picker/rc-component-color-picker-transform.md) |
| 0.25 | 1 | [Track](spark-track.md) |
| 0.25 | 1 | [SparkTabGroup](spark-sparktabgroup.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/snackbars/SnackbarHostAnimationUtils.kt`
- Read on 2026-12-02
- Fingerprint `321573181557`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
