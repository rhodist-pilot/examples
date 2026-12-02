---
component: acme/design-system#feature-unshipped-demo/src/Tag/Tag.tsx:Tag
name: Tag
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 1.0.0
score: 76.46
dimensions:
  accessibility: 1
  api-design: 0.8
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.9375
  i18n: 0.6667
  performance: 1
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 6
failing:
  - edge-case-coverage
  - element-access
  - null-tolerance
  - style-overrides
  - test-existence
  - usage-examples
similar:
  - acme/design-system#feature-npm-peers/src/Chip/Chip.tsx:Chip
  - leboncoin/spark-web#packages/components/src/progress-tracker/ProgressTrackerStepLabel.tsx:ProgressTracker.StepLabel
  - leboncoin/spark-web#packages/components/src/progress-tracker/ProgressTrackerStepIndicator.tsx:ProgressTracker.StepIndicator
  - leboncoin/spark-web#packages/components/src/table/TableBulkBar.tsx:Table.BulkBarSelectedCount
  - acme/design-system#feature-vue-indirection/src/Chip/Chip.ts:Chip
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 6368355af215
---

# Tag

[← all components](../../README.md) · 76.5 · react · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Tag
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Tag"]{1.000, 1.000, 0.800, 0.938, 0.000, 1.000, 1.000, 1.000, 0.667, 0.000, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 6 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 6 of 7 | 94% |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 5 of 5 | 100% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 67% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 67% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 2 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).

## What it renders

3 elements, nested 2 deep: 1 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
span         text from prop
├─ children  text from prop  ·  slot: default
└─ button    name "Remove"  ·  "×"  ·  when onRemove is provided  ·  aria-label="Remove"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **button** — Text written directly into the component, not through translation.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Tag
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Tag: [0.93, 0.50] radius: 8, color: #1a7f37
    Chip · fixture/feature-npm-peers: [0.82, 0.55]
    ProgressTracker.StepLabel: [0.75, 0.62]
    ProgressTracker.StepIndicator: [0.31, 0.48]
    Table.BulkBarSelectedCount: [0.28, 0.58]
    Chip · fixture/feature-vue-indirection: [0.24, 0.73]
    ConditionalPortal: [0.09, 0.23]
    AnimatedHero: [0.09, 0.10]
    TooltipScrollContainerTest: [0.08, 0.44]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.24 | 1 | [Chip · @fixture/feature-npm-peers](fixture-feature-npm-peers-chip.md) |
| 0.24 | 1 | [ProgressTracker.StepLabel](../leboncoin-spark-web/spark-ui-components-progresstracker-steplabel.md) |
| 0.29 | 1 | [ProgressTracker.StepIndicator](../leboncoin-spark-web/spark-ui-components-progresstracker-stepindicator.md) |
| 0.29 | 1 | [Table.BulkBarSelectedCount](../leboncoin-spark-web/spark-ui-components-table-bulkbarselectedcount.md) |
| 0.30 | 1 | [Chip · @fixture/feature-vue-indirection](fixture-feature-vue-indirection-chip.md) |
| 0.31 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.31 | 1 | [AnimatedHero](../leboncoin-spark-web/spark-animatedhero.md) |
| 0.31 | 1 | [TooltipScrollContainerTest](../sveltejs-kit/tests-tooltipscrollcontainertest.md) |
| 0.32 | 1 | [Badge · @fixture/feature-react-wrapper](fixture-feature-react-wrapper-badge.md) |
| 0.32 | 1 | [Banner · @vendor/ui-kit](../vendor-ui-kit/vendor-ui-kit-banner.md) |
| 0.32 | 1 | [IconWrapper](../ant-design-ant-design/antd-iconwrapper.md) |
| 0.32 | 1 | [MicroAnimationContentUIView](../leboncoin-spark-ios/spark-microanimationcontentuiview.md) |
| 0.32 | 1 | [Banner · @fixture/feature-markdown-outliers](fixture-feature-markdown-outliers-banner.md) |
| 0.32 | 3 | [ClearPressResponder](../adobe-react-spectrum/react-aria-interactions-clearpressresponder.md), [FormFieldProvider](../leboncoin-spark-web/spark-ui-components-formfieldprovider.md), [RadioGroupProvider](../leboncoin-spark-web/spark-ui-components-radiogroupprovider.md) |
| 0.33 | 1 | [Field](fixture-feature-react-composition-field.md) |
| 0.33 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.33 | 1 | [ExternalOverlayTrigger](../rhodist-pilot-primitives/repo-storybook-externaloverlaytrigger.md) |
| 0.33 | 1 | [MotionWrapper](../ant-design-ant-design/antd-motionwrapper.md) |
| 0.33 | 1 | [Home](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.33 | 1 | [DirectionProbe](../sveltejs-kit/tests-directionprobe.md) |
| 0.33 | 1 | [SizeContextProvider](../ant-design-ant-design/antd-sizecontextprovider.md) |
| 0.33 | 1 | [DisabledContextProvider](../ant-design-ant-design/antd-disabledcontextprovider.md) |
| 0.33 | 2 | [DirectionProvider](../radix-ui-primitives/radix-ui-react-direction-directionprovider.md), [FocusScopeBranchProvider](../radix-ui-primitives/radix-ui-react-focus-scope-focusscopebranchprovider.md) |
| 0.33 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.33 | 6 | [Badge · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-badge-badge.md), [Blockquote](../huntabyte-bits-ui/docs-blockquote.md), [Code](../huntabyte-bits-ui/docs-code.md), [P](../huntabyte-bits-ui/docs-p.md), [PageHeaderDescription](../huntabyte-bits-ui/docs-pageheaderdescription.md), [Pre](../huntabyte-bits-ui/docs-pre.md) |
| 0.33 | 1 | [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) |
| 0.33 | 1 | [App](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) |
| 0.33 | 1 | [Anchor.Link](../ant-design-ant-design/antd-anchor-link.md) |
| 0.33 | 1 | [LocaleProvider](../ant-design-ant-design/antd-localeprovider.md) |
| 0.33 | 1 | [Dropdown.ItemText](../leboncoin-spark-web/spark-ui-components-dropdown-itemtext.md) |
| 0.33 | 1 | [DialogTooltipTest](../sveltejs-kit/tests-dialogtooltiptest.md) |
| 0.33 | 1 | [AnimatedButtons](../leboncoin-spark-web/spark-animatedbuttons.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `feature-unshipped-demo/src/Tag/Tag.tsx`
- Read on 2026-12-02
- Fingerprint `6368355af215`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
