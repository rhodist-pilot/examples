---
component: acme/design-system#feature-rhodist-ignore/src/Banner/Banner.vue:Banner
name: Banner
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 1.0.0
score: 83.45
dimensions:
  accessibility: 0.9464
  api-design: 1
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 1
  i18n: 0.5
  performance: 1
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 4
failing:
  - composed-content
  - edge-case-coverage
  - semantic-elements
  - test-existence
similar:
  - acme/design-system#feature-vue-indirection/src/Chip/Chip.ts:Chip
  - vendor/ui-kit#src/Banner.tsx:Banner
  - leboncoin/spark-web#packages/components/src/spinner/Spinner.tsx:Spinner
  - acme/design-system#feature-vue-jsx/src/Alert/Alert.tsx:Alert
  - leboncoin/spark-web#packages/components/src/avatar/AvatarOnlineBadge.tsx:Avatar.OnlineBadge
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: de4e446bd99d
---

# Banner

[← all components](../../README.md) · 83.5 · vue · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Banner
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Banner"]{0.946, 1.000, 1.000, 1.000, 0.000, 1.000, 1.000, 1.000, 0.500, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 8 of 9 | 95% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 100% |
| Documentation | 0.10 | 70% | 7 of 7 | 100% |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 50% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Semantic elements | Accessibility | 50% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).

## What it renders

3 elements, nested 2 deep: 1 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div        role="status"  ·  aria-label="(dynamic)"
├─ p       text from prop
└─ button  name "Dismiss"  ·  "×"  ·  when dismissible is true  ·  aria-label="Dismiss"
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
    Banner · fixture/feature-rhodist-ignore: [0.93, 0.50] radius: 8, color: #1a7f37
    Chip · fixture/feature-vue-indirection: [0.82, 0.59]
    Banner · vendor/ui-kit: [0.34, 0.10]
    Spinner: [0.28, 0.23]
    Alert: [0.23, 0.57]
    Avatar.OnlineBadge: [0.22, 0.45]
    NzModalClose: [0.14, 0.46]
    Toast: [0.10, 0.52]
    CollapsibleForceMountTest: [0.08, 0.28]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [Chip · @fixture/feature-vue-indirection](fixture-feature-vue-indirection-chip.md) |
| 0.31 | 1 | [Banner · @vendor/ui-kit](../vendor-ui-kit/vendor-ui-kit-banner.md) |
| 0.32 | 1 | [Spinner](../leboncoin-spark-web/spark-ui-components-spinner.md) |
| 0.32 | 1 | [Alert](fixture-feature-vue-jsx-alert.md) |
| 0.32 | 1 | [Avatar.OnlineBadge](../leboncoin-spark-web/spark-ui-components-avatar-onlinebadge.md) |
| 0.33 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.34 | 1 | [Toast](fixture-feature-vue-imported-props-toast.md) |
| 0.34 | 1 | [CollapsibleForceMountTest](../sveltejs-kit/tests-collapsibleforcemounttest.md) |
| 0.34 | 1 | [CollapsibleTest](../sveltejs-kit/tests-collapsibletest.md) |
| 0.34 | 1 | [Chip · @fixture/feature-npm-peers](fixture-feature-npm-peers-chip.md) |
| 0.34 | 5 | [DateHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-dateheader.md), [DecadeHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-decadeheader.md), [MonthHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-monthheader.md), [QuarterHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-quarterheader.md), [YearHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-yearheader.md) |
| 0.34 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.35 | 1 | [CarouselArrow](../tusen-ai-naive-ui/naive-ui-carouselarrow.md) |
| 0.35 | 1 | [RadioGroupTest](../sveltejs-kit/tests-radiogrouptest.md) |
| 0.35 | 1 | [ToolbarTest](../sveltejs-kit/tests-toolbartest.md) |
| 0.35 | 1 | [NzStatisticContentValue](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.36 | 1 | [NzHighlight](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzhighlight.md) |
| 0.36 | 1 | [NzCronExpressionLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionlabel.md) |
| 0.36 | 1 | [LogLine](../tusen-ai-naive-ui/naive-ui-logline.md) |
| 0.36 | 1 | [ToggleTest](../sveltejs-kit/tests-toggletest.md) |
| 0.36 | 2 | [MeterTest](../sveltejs-kit/tests-metertest.md), [ProgressTest](../sveltejs-kit/tests-progresstest.md) |
| 0.36 | 1 | [NzSkeletonElementInput](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementinput.md) |
| 0.36 | 2 | [NzSkeletonElementAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementavatar.md), [NzSkeletonElementButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementbutton.md) |
| 0.36 | 1 | [SwitchTest](../sveltejs-kit/tests-switchtest.md) |
| 0.36 | 1 | [CollapsibleReplacementTest](../sveltejs-kit/tests-collapsiblereplacementtest.md) |
| 0.36 | 1 | [NzTreeNodeBuiltinCheckbox](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodebuiltincheckbox.md) |
| 0.36 | 1 | [AccordionDemoCustomItem](../huntabyte-bits-ui/docs-accordiondemocustomitem.md) |
| 0.36 | 1 | [AvatarTest](../sveltejs-kit/tests-avatartest.md) |
| 0.36 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.37 | 1 | [DialogShadowRootTest](../sveltejs-kit/tests-dialogshadowroottest.md) |
| 0.37 | 1 | [Banner · @fixture/feature-markdown-outliers](fixture-feature-markdown-outliers-banner.md) |
| 0.37 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.37 | 1 | [Loading](../tusen-ai-naive-ui/naive-ui-loading.md) |
| 0.37 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `feature-rhodist-ignore/src/Banner/Banner.vue`
- Read on 2026-12-02
- Fingerprint `de4e446bd99d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
