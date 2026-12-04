---
component: acme/design-system#feature-markdown-outliers/src/Banner/Banner.tsx:Banner
name: Banner
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 1.1.0
score: 83.63
dimensions:
  accessibility: 0.8393
  api-design: 0.8571
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.9375
  i18n: 0.5
  performance: 1
  resilience: 0.6
  security: 1
  testing: 0.5385
  token-compliance: 1
  versioning: null
findings: 8
failing:
  - edge-case-coverage
  - element-access
  - interaction-tests
  - labels-from-page
  - semantic-elements
  - style-overrides
  - usage-guidance
  - visual-regression-baseline
similar:
  - acme/design-system#feature-npm-peers/src/Chip/Chip.tsx:Chip
  - acme/design-system#feature-unshipped-demo/src/Tag/Tag.tsx:Tag
  - vendor/ui-kit#src/Banner.tsx:Banner
  - leboncoin/spark-web#e2e/a11y/pages/Progress.tsx:A11yProgress
  - leboncoin/spark-web#e2e/a11y/pages/Badge.tsx:A11yBadge
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 7d9d7417b054
---

# Banner

[← all components](../../README.md) · 83.6 · react · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Banner
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Banner"]{0.839, 1.000, 0.857, 0.938, 0.538, 1.000, 1.000, 1.000, 0.500, 0.600, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 7 of 9 | 84% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 86% |
| Documentation | 0.10 | 70% | 6 of 7 | 94% |
| Testing | 0.12 | 60% | 2 of 5 | 54%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 50% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 60% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there; in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Semantic elements | Accessibility | 50% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).

## What it renders

4 elements, nested 3 deep: 1 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div             text from computed  ·  role="region"  ·  aria-busy="(dynamic)"
├─ span         text from prop
│  └─ children  text from prop  ·  slot: default
└─ button       name "Dismiss"  ·  "×"  ·  when dismissible is true  ·  aria-label="Dismiss"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **button** — Text written directly into the component, not through translation.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Banner
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Banner · fixture/feature-markdown-outliers: [0.93, 0.50] radius: 8, color: #1a7f37
    Chip · fixture/feature-npm-peers: [0.82, 0.44]
    Tag: [0.68, 0.40]
    Banner · vendor/ui-kit: [0.61, 0.21]
    A11yProgress: [0.22, 0.16]
    A11yBadge: [0.14, 0.10]
    Card.Type: [0.14, 0.54]
    Banner · fixture/feature-rhodist-ignore: [0.12, 0.50]
    Chip · fixture/feature-vue-indirection: [0.08, 0.56]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.31 | 1 | [Chip · @fixture/feature-npm-peers](fixture-feature-npm-peers-chip.md) |
| 0.32 | 1 | [Tag](fixture-feature-unshipped-demo-tag.md) |
| 0.33 | 1 | [Banner · @vendor/ui-kit](../vendor-ui-kit/vendor-ui-kit-banner.md) |
| 0.36 | 1 | [A11yProgress](../leboncoin-spark-web/spark-a11yprogress.md) |
| 0.36 | 1 | [A11yBadge](../leboncoin-spark-web/spark-a11ybadge.md) |
| 0.36 | 1 | [Card.Type](../leboncoin-spark-web/spark-ui-components-card-type.md) |
| 0.36 | 1 | [Banner · @fixture/feature-rhodist-ignore](fixture-feature-rhodist-ignore-banner.md) |
| 0.37 | 1 | [Chip · @fixture/feature-vue-indirection](fixture-feature-vue-indirection-chip.md) |
| 0.37 | 1 | [A11yFileUpload](../leboncoin-spark-web/spark-a11yfileupload.md) |
| 0.37 | 1 | [A11yPagination](../leboncoin-spark-web/spark-a11ypagination.md) |
| 0.37 | 1 | [A11yStepper](../leboncoin-spark-web/spark-a11ystepper.md) |
| 0.37 | 1 | [A11yPopover](../leboncoin-spark-web/spark-a11ypopover.md) |
| 0.37 | 1 | [A11ySpinner](../leboncoin-spark-web/spark-a11yspinner.md) |
| 0.37 | 1 | [A11yTextarea](../leboncoin-spark-web/spark-a11ytextarea.md) |
| 0.37 | 1 | [A11ySkeleton](../leboncoin-spark-web/spark-a11yskeleton.md) |
| 0.37 | 1 | [A11ySwitch](../leboncoin-spark-web/spark-a11yswitch.md) |
| 0.38 | 1 | [A11yCollapsible](../leboncoin-spark-web/spark-a11ycollapsible.md) |
| 0.38 | 1 | [A11yVisuallyHidden](../leboncoin-spark-web/spark-a11yvisuallyhidden.md) |
| 0.38 | 1 | [A11yInput](../leboncoin-spark-web/spark-a11yinput.md) |
| 0.38 | 1 | [A11yDrawer](../leboncoin-spark-web/spark-a11ydrawer.md) |
| 0.38 | 1 | [A11yTextLink](../leboncoin-spark-web/spark-a11ytextlink.md) |
| 0.38 | 1 | [A11yTag](../leboncoin-spark-web/spark-a11ytag.md) |
| 0.38 | 1 | [ProgressTracker.StepLabel](../leboncoin-spark-web/spark-ui-components-progresstracker-steplabel.md) |
| 0.38 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.38 | 1 | [A11yButton](../leboncoin-spark-web/spark-a11ybutton.md) |
| 0.39 | 1 | [A11yKbd](../leboncoin-spark-web/spark-a11ykbd.md) |
| 0.39 | 1 | [TooltipScrollContainerTest](../sveltejs-kit/tests-tooltipscrollcontainertest.md) |
| 0.39 | 1 | [A11yCheckbox](../leboncoin-spark-web/spark-a11ycheckbox.md) |
| 0.39 | 1 | [A11yMeter](../leboncoin-spark-web/spark-a11ymeter.md) |
| 0.39 | 1 | [Home](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.39 | 1 | [A11yRatingDisplay](../leboncoin-spark-web/spark-a11yratingdisplay.md) |
| 0.39 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.39 | 1 | [Field](fixture-feature-react-composition-field.md) |
| 0.40 | 1 | [CssVarsDetailsMobile](../huntabyte-bits-ui/docs-cssvarsdetailsmobile.md) |
| 0.40 | 2 | [MeterDemoCustom](../huntabyte-bits-ui/docs-meterdemocustom.md), [ProgressDemoCustom](../huntabyte-bits-ui/docs-progressdemocustom.md) |
| 0.40 | 1 | [DocPageHeader](../huntabyte-bits-ui/docs-docpageheader.md) |
| 0.40 | 1 | [DisabledContextProvider](../ant-design-ant-design/antd-disabledcontextprovider.md) |
| 0.40 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.40 | 1 | [A11yBreadcrumb](../leboncoin-spark-web/spark-a11ybreadcrumb.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `feature-markdown-outliers/src/Banner/Banner.tsx`
- Read on 2026-12-04
- Fingerprint `7d9d7417b054`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
