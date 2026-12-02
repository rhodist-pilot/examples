---
component: acme/design-system#feature-vue-jsx/src/Alert/Alert.tsx:Alert
name: Alert
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 2.1.0
score: 87.06
dimensions:
  accessibility: 0.9318
  api-design: 0.9167
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.8125
  i18n: null
  performance: 1
  resilience: 1
  security: 1
  testing: 0.3077
  token-compliance: 1
  versioning: null
findings: 6
failing:
  - accessibility-tests
  - component-description
  - edge-case-coverage
  - interaction-tests
  - semantic-elements
  - visual-regression-baseline
similar:
  - acme/design-system#feature-vue-indirection/src/Chip/Chip.ts:Chip
  - acme/design-system#feature-rhodist-ignore/src/Banner/Banner.vue:Banner
  - huntabyte/bits-ui#docs/src/lib/components/ui/alert/alert.svelte:Alert
  - NG-ZORRO/ng-zorro-antd#components/modal/modal-close.component.ts:NzModalClose
  - acme/design-system#feature-npm-peers/src/Chip/Chip.tsx:Chip
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 0c74342dd3e7
---

# Alert

[← all components](../../README.md) · 87.1 · vue · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Alert
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Alert"]{0.932, 1.000, 0.917, 0.813, 0.308, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 7 · 1 could not be checked | 93% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 92% |
| Documentation | 0.10 | 70% | 6 of 7 | 81% |
| Testing | 0.12 | 60% | 1 of 5 | 31%, below threshold |
| Performance | 0.05 | 60% | 5 of 5 | 100% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Semantic elements | Accessibility | 50% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).

## What it renders

3 elements, nested 2 deep: 1 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div        role="alert"  ·  aria-live="(dynamic)"
├─ span
└─ button  "Dismiss"  ·  conditionally rendered  ·  onKeydown  ·  aria-label="(dynamic)"
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Alert
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Alert · fixture/feature-vue-jsx: [0.93, 0.50] radius: 8, color: #1a7f37
    Chip · fixture/feature-vue-indirection: [0.82, 0.52]
    Banner: [0.58, 0.45]
    Alert · docs: [0.37, 0.10]
    NzModalClose: [0.21, 0.45]
    Chip · fixture/feature-npm-peers: [0.19, 0.39]
    TooltipTrigger: [0.11, 0.32]
    Loading: [0.09, 0.28]
    CarouselArrow: [0.08, 0.19]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.30 | 1 | [Chip · @fixture/feature-vue-indirection](fixture-feature-vue-indirection-chip.md) |
| 0.32 | 1 | [Banner](fixture-feature-rhodist-ignore-banner.md) |
| 0.34 | 1 | [Alert · docs](../huntabyte-bits-ui/docs-alert.md) |
| 0.36 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.36 | 1 | [Chip · @fixture/feature-npm-peers](fixture-feature-npm-peers-chip.md) |
| 0.36 | 1 | [TooltipTrigger](../radix-ui-primitives/radix-ui-react-tooltip-tooltiptrigger.md) |
| 0.37 | 1 | [Loading](../tusen-ai-naive-ui/naive-ui-loading.md) |
| 0.37 | 1 | [CarouselArrow](../tusen-ai-naive-ui/naive-ui-carouselarrow.md) |
| 0.37 | 1 | [CollapsibleForceMountTest](../sveltejs-kit/tests-collapsibleforcemounttest.md) |
| 0.37 | 1 | [CheckboxTest](../sveltejs-kit/tests-checkboxtest.md) |
| 0.37 | 1 | [MicroAnimationContentUIView](../leboncoin-spark-ios/spark-microanimationcontentuiview.md) |
| 0.37 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.37 | 1 | [CollapsibleTest](../sveltejs-kit/tests-collapsibletest.md) |
| 0.37 | 1 | [Blockquote](../tusen-ai-naive-ui/naive-ui-blockquote.md) |
| 0.37 | 1 | [NavigationMenuTrigger](../huntabyte-bits-ui/bits-ui-navigationmenutrigger.md) |
| 0.37 | 1 | [RadioGroupTest](../sveltejs-kit/tests-radiogrouptest.md) |
| 0.37 | 5 | [DateHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-dateheader.md), [DecadeHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-decadeheader.md), [MonthHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-monthheader.md), [QuarterHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-quarterheader.md), [YearHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-yearheader.md) |
| 0.37 | 1 | [P](../tusen-ai-naive-ui/naive-ui-p.md) |
| 0.37 | 1 | [GradientText](../tusen-ai-naive-ui/naive-ui-gradienttext.md) |
| 0.38 | 1 | [Tag](fixture-feature-unshipped-demo-tag.md) |
| 0.38 | 1 | [WordCount](../tusen-ai-naive-ui/naive-ui-wordcount.md) |
| 0.38 | 1 | [ButtonUIView](../leboncoin-spark-ios/spark-buttonuiview.md) |
| 0.38 | 1 | [Callout](../huntabyte-bits-ui/docs-callout.md) |
| 0.38 | 1 | [NzHighlight](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzhighlight.md) |
| 0.38 | 1 | [LogLine](../tusen-ai-naive-ui/naive-ui-logline.md) |
| 0.38 | 1 | [SparkUIRadioButton](../leboncoin-spark-ios/spark-sparkuiradiobutton.md) |
| 0.38 | 1 | [ToolbarTest](../sveltejs-kit/tests-toolbartest.md) |
| 0.38 | 1 | [FooterItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-footeritem.md) |
| 0.38 | 1 | [NzAnchorLink](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzanchorlink.md) |
| 0.38 | 1 | [UpNavigationIcon](../leboncoin-spark-android/spark-upnavigationicon.md) |
| 0.38 | 2 | [MeterTest](../sveltejs-kit/tests-metertest.md), [ProgressTest](../sveltejs-kit/tests-progresstest.md) |
| 0.38 | 1 | [NzTreeNodeBuiltinCheckbox](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodebuiltincheckbox.md) |
| 0.38 | 1 | [ToggleTest](../sveltejs-kit/tests-toggletest.md) |
| 0.39 | 1 | [SwitchTest](../sveltejs-kit/tests-switchtest.md) |
| 0.39 | 1 | [ColorIndicator](../tusen-ai-naive-ui/naive-ui-colorindicator.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `feature-vue-jsx/src/Alert/Alert.tsx`
- Read on 2026-12-02
- Fingerprint `0c74342dd3e7`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
