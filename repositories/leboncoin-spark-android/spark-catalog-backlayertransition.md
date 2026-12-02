---
component: leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/Backdrop.kt:BackLayerTransition
name: BackLayerTransition
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 56.97
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 0.7722
  composition: 0.625
  dependencies: 1
  documentation: 0.2857
  i18n: null
  performance: 0.3334
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - edge-case-coverage
  - element-access
  - error-containment
  - few-runtime-dependencies
  - input-documentation
  - input-naming
  - loading-state-handling
  - no-dead-code
  - small-files
  - state-coverage
  - style-overrides
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/icons/IconsExamples.kt:NavigationBarItemLayout
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/Backdrop.kt:BackdropStack
  - leboncoin/spark-web#packages/components/src/scrolling-list/ScrollingListControls.tsx:ScrollingList.Controls
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/command-wrapper.svelte:CommandWrapper
  - leboncoin/spark-web#documentation/components/AnimatedHero.tsx:AnimatedButtons
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 24a6e78f4f98
---

# BackLayerTransition

[← all components](../../README.md) · 57.0 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title BackLayerTransition
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["BackLayerTransition"]{1.000, 0.600, 0.286, 0.000, 0.333, 0.772, 1.000, 0.000, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 77% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 19 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: target, appBar, content. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: appBar (slot), content (slot). |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| File size | Code Quality | 43% | The component is small enough to read in one sitting. | The component is 640 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Dead code | Code Quality | 60% | The component holds no code that can never run or is never used. | Remove the 2 piece(s) of dead code — statements that can never run, and private declarations nothing uses. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Box
├─ Box
└─ Box
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title BackLayerTransition
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    BackLayerTransition: [0.93, 0.50] radius: 8, color: #1a7f37
    NavigationBarItemLayout: [0.82, 0.65]
    BackdropStack: [0.45, 0.53]
    ScrollingList.Controls: [0.37, 0.90]
    CommandWrapper: [0.36, 0.68]
    AnimatedButtons +1 tied: [0.34, 0.68]
    Skeleton.Node: [0.15, 0.82]
    SlotArea: [0.14, 0.57]
    AccessibleIcon: [0.08, 0.81]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [NavigationBarItemLayout](spark-catalog-navigationbaritemlayout.md) |
| 0.19 | 1 | [BackdropStack](spark-catalog-backdropstack.md) |
| 0.20 | 1 | [ScrollingList.Controls](../leboncoin-spark-web/spark-ui-components-scrollinglist-controls.md) |
| 0.20 | 1 | [CommandWrapper](../huntabyte-bits-ui/docs-commandwrapper.md) |
| 0.20 | 2 | [AnimatedButtons](../leboncoin-spark-web/spark-animatedbuttons.md), [Carousel.Viewport](../leboncoin-spark-web/spark-ui-components-carousel-viewport.md) |
| 0.22 | 1 | [Skeleton.Node](../ant-design-ant-design/antd-skeleton-node.md) |
| 0.22 | 1 | [SlotArea](spark-core-slotarea.md) |
| 0.22 | 1 | [AccessibleIcon](../radix-ui-primitives/radix-ui-react-accessible-icon-accessibleicon.md) |
| 0.23 | 2 | [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md), [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md) |
| 0.23 | 1 | [Carousel.Slides](../leboncoin-spark-web/spark-ui-components-carousel-slides.md) |
| 0.23 | 1 | [Providers](../rhodist-pilot-primitives/repo-ssr-testing-providers.md) |
| 0.23 | 1 | [Carousel.Controls](../leboncoin-spark-web/spark-ui-components-carousel-controls.md) |
| 0.23 | 2 | [FileUpload.Context](../leboncoin-spark-web/spark-ui-components-fileupload-context.md), [FormField.Control](../leboncoin-spark-web/spark-ui-components-formfield-control.md) |
| 0.24 | 1 | [Frozen](../tailwindlabs-headlessui/headlessui-react-frozen.md) |
| 0.24 | 1 | [FadeInFadeOutWithScale](spark-fadeinfadeoutwithscale.md) |
| 0.25 | 1 | [Transform](../react-component-color-picker/rc-component-color-picker-transform.md) |
| 0.25 | 1 | [Icon](../leboncoin-spark-web/spark-ui-components-icon.md) |
| 0.25 | 1 | [SparkBadgedBox](spark-sparkbadgedbox.md) |
| 0.25 | 1 | [PopoverSample](spark-catalog-popoversample.md) |
| 0.25 | 1 | [TabLayout](spark-tablayout.md) |
| 0.25 | 8 | [EmphasizeDim1](spark-core-emphasizedim1.md), [EmphasizeDim2](spark-core-emphasizedim2.md), [EmphasizeDim3](spark-core-emphasizedim3.md), [EmphasizeDim4](spark-core-emphasizedim4.md), [EmphasizeDim5](spark-core-emphasizedim5.md), [EmphasizeDisable](spark-core-emphasizedisable.md) and 2 more |
| 0.25 | 1 | [Avatar.Placeholder](../leboncoin-spark-web/spark-ui-components-avatar-placeholder.md) |
| 0.26 | 1 | [SparkTenantTheme](spark-catalog-sparktenanttheme.md) |
| 0.26 | 1 | [LabelledDivider](spark-labelleddivider.md) |
| 0.26 | 1 | [Carousel.PagePicker](../leboncoin-spark-web/spark-ui-components-carousel-pagepicker.md) |
| 0.26 | 1 | [CardHeading](spark-cardheading.md) |
| 0.26 | 1 | [DismissibleNavigationDrawer](spark-dismissiblenavigationdrawer.md) |
| 0.26 | 1 | [PortalConsumer](../huntabyte-bits-ui/bits-ui-portalconsumer.md) |
| 0.26 | 1 | [DemoContainer](../huntabyte-bits-ui/docs-democontainer.md) |
| 0.26 | 1 | [Logo](../huntabyte-bits-ui/docs-docs-src-lib-components-examples-command-logo-logo.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/Backdrop.kt`
- Read on 2026-12-02
- Fingerprint `24a6e78f4f98`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
