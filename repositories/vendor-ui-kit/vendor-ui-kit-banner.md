---
component: vendor/ui-kit#src/Banner.tsx:Banner
name: Banner
repository: vendor/ui-kit
origin: installed
owner: ui@vendor.example
ownerSource: manifest
version: 1.4.2
score: 63.09
dimensions:
  accessibility: 0.8393
  api-design: 0.8333
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.2857
  i18n: 0.5
  performance: 1
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 0.2743
  versioning: null
findings: 13
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - labels-from-page
  - semantic-elements
  - spacing-tokens
  - state-coverage
  - style-overrides
  - test-existence
  - theme-compatibility
  - usage-examples
  - usage-guidance
similar:
  - acme/design-system#feature-rhodist-ignore/src/Banner/Banner.vue:Banner
  - acme/design-system#feature-npm-peers/src/Chip/Chip.tsx:Chip
  - acme/design-system#feature-unshipped-demo/src/Tag/Tag.tsx:Tag
  - acme/design-system#feature-markdown-outliers/src/Banner/Banner.tsx:Banner
  - acme/design-system#feature-markdown-outliers/src/Toast/Toast.tsx:Toast
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 7afba77eb2b3
---

# Banner

[← all components](../../README.md) · 63.1 · react · vendor/ui-kit

**Author:** <ui@vendor.example> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Banner
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Banner"]{0.839, 0.274, 0.833, 0.286, 0.000, 1.000, 1.000, 1.000, 0.500, 1.000, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 7 of 9 | 84% |
| Design Token Compliance | 0.12 | 60% | 1 of 3 | 27%, below threshold |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 1 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 50% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there; in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Semantic elements | Accessibility | 50% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).

## What it renders

4 elements, nested 3 deep: 1 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div             text from computed  ·  role="status"  ·  1 styles, 1 hardcoded
├─ span         text from prop
│  └─ children  text from prop  ·  slot: default
└─ button       name "Dismiss"  ·  "×"  ·  when onDismiss is true  ·  aria-label="Dismiss"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **div** — 1 hardcoded style value that could come from design tokens.
- (i) **button** — Text written directly into the component, not through translation.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Banner
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Banner · vendor/ui-kit: [0.93, 0.50] radius: 8, color: #1a7f37
    Banner · fixture/feature-rhodist-ignore: [0.82, 0.88]
    Chip · fixture/feature-npm-peers: [0.74, 0.81]
    Tag · fixture/feature-unshipped-demo: [0.69, 0.75]
    Banner · fixture/feature-markdown-outliers: [0.59, 0.89]
    Toast · fixture/feature-markdown-outliers: [0.46, 0.77]
    Toast · fixture/feature-vue-imported-props: [0.37, 0.90]
    ConditionalPortal: [0.10, 0.41]
    ProgressTracker.StepLabel: [0.08, 0.84]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.31 | 1 | [Banner · @fixture/feature-rhodist-ignore](../acme-design-system/fixture-feature-rhodist-ignore-banner.md) |
| 0.32 | 1 | [Chip · @fixture/feature-npm-peers](../acme-design-system/fixture-feature-npm-peers-chip.md) |
| 0.32 | 1 | [Tag · @fixture/feature-unshipped-demo](../acme-design-system/fixture-feature-unshipped-demo-tag.md) |
| 0.33 | 1 | [Banner · @fixture/feature-markdown-outliers](../acme-design-system/fixture-feature-markdown-outliers-banner.md) |
| 0.34 | 1 | [Toast · @fixture/feature-markdown-outliers](../acme-design-system/fixture-feature-markdown-outliers-toast.md) |
| 0.35 | 1 | [Toast · @fixture/feature-vue-imported-props](../acme-design-system/fixture-feature-vue-imported-props-toast.md) |
| 0.37 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.37 | 1 | [ProgressTracker.StepLabel](../leboncoin-spark-web/spark-ui-components-progresstracker-steplabel.md) |
| 0.38 | 1 | [Chip · @fixture/feature-vue-indirection](../acme-design-system/fixture-feature-vue-indirection-chip.md) |
| 0.38 | 1 | [TabSegmentUIControl](../leboncoin-spark-ios/spark-tabsegmentuicontrol.md) |
| 0.38 | 1 | [TooltipScrollContainerTest](../sveltejs-kit/tests-tooltipscrollcontainertest.md) |
| 0.38 | 1 | [Tag · AcmeTag](../acme-design-system/acmetag-tag.md) |
| 0.38 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.38 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.39 | 1 | [Field](../acme-design-system/fixture-feature-react-composition-field.md) |
| 0.39 | 1 | [PriceLevelExample](../leboncoin-spark-android/spark-catalog-pricelevelexample.md) |
| 0.39 | 1 | [SingleRowExample](../leboncoin-spark-android/spark-catalog-singlerowexample.md) |
| 0.39 | 2 | [CustomColorsExample](../leboncoin-spark-android/spark-catalog-customcolorsexample.md), [ThreeSegmentTypesExample](../leboncoin-spark-android/spark-catalog-threesegmenttypesexample.md) |
| 0.39 | 1 | [FilterExample](../leboncoin-spark-android/spark-catalog-filterexample.md) |
| 0.39 | 1 | [MultiRowExample](../leboncoin-spark-android/spark-catalog-multirowexample.md) |
| 0.39 | 1 | [DialogTooltipTest](../sveltejs-kit/tests-dialogtooltiptest.md) |
| 0.39 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.40 | 1 | [CssVarsDetailsMobile](../huntabyte-bits-ui/docs-cssvarsdetailsmobile.md) |
| 0.40 | 1 | [MotionWrapper](../ant-design-ant-design/antd-motionwrapper.md) |
| 0.40 | 1 | [ExternalOverlayTrigger](../rhodist-pilot-primitives/repo-storybook-externaloverlaytrigger.md) |
| 0.40 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |
| 0.40 | 1 | [ContentTypesExample](../leboncoin-spark-android/spark-catalog-contenttypesexample.md) |
| 0.40 | 2 | [MeterDemoCustom](../huntabyte-bits-ui/docs-meterdemocustom.md), [ProgressDemoCustom](../huntabyte-bits-ui/docs-progressdemocustom.md) |
| 0.40 | 1 | [DevModeView](../leboncoin-spark-ios/sparkdemo-devmodeview.md) |
| 0.40 | 1 | [EnergyRatingExample](../leboncoin-spark-android/spark-catalog-energyratingexample.md) |
| 0.40 | 1 | [RatingSimpleSample](../leboncoin-spark-android/spark-catalog-ratingsimplesample.md) |
| 0.40 | 1 | [DataAttrsValueContentMobile](../huntabyte-bits-ui/docs-dataattrsvaluecontentmobile.md) |
| 0.40 | 3 | [ClearPressResponder](../adobe-react-spectrum/react-aria-interactions-clearpressresponder.md), [FormFieldProvider](../leboncoin-spark-web/spark-ui-components-formfieldprovider.md), [RadioGroupProvider](../leboncoin-spark-web/spark-ui-components-radiogroupprovider.md) |
| 0.40 | 1 | [SizesExample](../leboncoin-spark-android/spark-catalog-sizesexample.md) |
| 0.40 | 1 | [FiveSegmentTypesExample](../leboncoin-spark-android/spark-catalog-fivesegmenttypesexample.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/Banner.tsx`
- Read on 2026-12-04
- Fingerprint `7afba77eb2b3`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
