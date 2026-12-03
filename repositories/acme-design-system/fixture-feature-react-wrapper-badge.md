---
component: acme/design-system#feature-react-wrapper/src/Badge/Badge.tsx:Badge
name: Badge
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 1.1.0
score: 85.81
dimensions:
  accessibility: null
  api-design: 0.7778
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 1
  i18n: 1
  performance: 1
  resilience: 0.5
  security: 1
  testing: 0.4
  token-compliance: 1
  versioning: null
findings: 5
failing:
  - accessibility-tests
  - edge-case-coverage
  - element-access
  - input-defaults
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/table/TableBulkBar.tsx:Table.BulkBarSelectedCount
  - ant-design/ant-design#components/button/IconWrapper.tsx:IconWrapper
  - leboncoin/spark-web#packages/components/src/progress-tracker/ProgressTrackerStepLabel.tsx:ProgressTracker.StepLabel
  - huntabyte/bits-ui#docs/src/lib/components/ui/badge.svelte:Badge
  - huntabyte/bits-ui#docs/src/lib/components/markdown/blockquote.svelte:Blockquote
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: baa78a47b740
---

# Badge

[← all components](../../README.md) · 85.8 · react · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Badge
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Badge"]{1.000, 0.778, 1.000, 0.400, 1.000, 1.000, 1.000, 1.000, 0.500, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 78% |
| Documentation | 0.10 | 70% | 7 of 7 | 100% |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 67% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
span         text from prop
└─ children  text from prop  ·  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Badge
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Badge · fixture/feature-react-wrapper: [0.93, 0.50] radius: 8, color: #1a7f37
    Table.BulkBarSelectedCount: [0.82, 0.42]
    IconWrapper: [0.59, 0.40]
    ProgressTracker.StepLabel: [0.53, 0.43]
    Badge · docs +5 tied: [0.33, 0.10]
    Blockquote · naive-ui: [0.12, 0.29]
    RatingDisplay.Count +1 tied: [0.11, 0.46]
    TableRootWrapper: [0.10, 0.23]
    P · naive-ui: [0.08, 0.11]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [Table.BulkBarSelectedCount](../leboncoin-spark-web/spark-ui-components-table-bulkbarselectedcount.md) |
| 0.20 | 1 | [IconWrapper](../ant-design-ant-design/antd-iconwrapper.md) |
| 0.20 | 1 | [ProgressTracker.StepLabel](../leboncoin-spark-web/spark-ui-components-progresstracker-steplabel.md) |
| 0.23 | 6 | [Badge · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-badge-badge.md), [Blockquote · docs](../huntabyte-bits-ui/docs-blockquote.md), [Code](../huntabyte-bits-ui/docs-code.md), [P · docs](../huntabyte-bits-ui/docs-p.md), [PageHeaderDescription](../huntabyte-bits-ui/docs-pageheaderdescription.md), [Pre](../huntabyte-bits-ui/docs-pre.md) |
| 0.25 | 1 | [Blockquote · naive-ui](../tusen-ai-naive-ui/naive-ui-blockquote.md) |
| 0.25 | 2 | [RatingDisplay.Count](../leboncoin-spark-web/spark-ui-components-ratingdisplay-count.md), [RatingDisplay.Value](../leboncoin-spark-web/spark-ui-components-ratingdisplay-value.md) |
| 0.25 | 1 | [TableRootWrapper](../leboncoin-spark-web/spark-ui-components-tablerootwrapper.md) |
| 0.26 | 1 | [P · naive-ui](../tusen-ai-naive-ui/naive-ui-p.md) |
| 0.26 | 1 | [GradientText](../tusen-ai-naive-ui/naive-ui-gradienttext.md) |
| 0.26 | 1 | [ProgressTracker.StepIndicator](../leboncoin-spark-web/spark-ui-components-progresstracker-stepindicator.md) |
| 0.26 | 1 | [NzHighlight](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzhighlight.md) |
| 0.26 | 1 | [LogLine](../tusen-ai-naive-ui/naive-ui-logline.md) |
| 0.27 | 1 | [CommandLabel](../huntabyte-bits-ui/bits-ui-commandlabel.md) |
| 0.27 | 1 | [WordCount](../tusen-ai-naive-ui/naive-ui-wordcount.md) |
| 0.27 | 1 | [NzSkeletonElementInput](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementinput.md) |
| 0.27 | 1 | [Callout](../huntabyte-bits-ui/docs-callout.md) |
| 0.27 | 2 | [NzSkeletonElementAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementavatar.md), [NzSkeletonElementButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementbutton.md) |
| 0.27 | 1 | [Carousel](../leboncoin-spark-web/spark-ui-components-carousel.md) |
| 0.27 | 1 | [Menu.Submenu](../leboncoin-spark-web/spark-ui-components-menu-submenu.md) |
| 0.28 | 1 | [DirectionProbe](../sveltejs-kit/tests-directionprobe.md) |
| 0.28 | 1 | [Divider.Content](../leboncoin-spark-web/spark-ui-components-divider-content.md) |
| 0.28 | 1 | [AccordionDemoCustomItem](../huntabyte-bits-ui/docs-accordiondemocustomitem.md) |
| 0.28 | 1 | [Carousel.Controls](../leboncoin-spark-web/spark-ui-components-carousel-controls.md) |
| 0.28 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.28 | 1 | [Combobox.ItemText](../leboncoin-spark-web/spark-ui-components-combobox-itemtext.md) |
| 0.28 | 1 | [Button.Group](../ant-design-ant-design/antd-button-group.md) |
| 0.28 | 2 | [CircularMeter.Value](../leboncoin-spark-web/spark-ui-components-circularmeter-value.md), [Progress.Value](../leboncoin-spark-web/spark-ui-components-progress-value.md) |
| 0.28 | 1 | [Carousel.Slides](../leboncoin-spark-web/spark-ui-components-carousel-slides.md) |
| 0.28 | 1 | [ScrollingList](../leboncoin-spark-web/spark-ui-components-scrollinglist.md) |
| 0.28 | 1 | [InputIcon](../leboncoin-spark-web/spark-ui-components-inputicon.md) |
| 0.28 | 1 | [Avatar.Placeholder](../leboncoin-spark-web/spark-ui-components-avatar-placeholder.md) |
| 0.28 | 1 | [FocusableProvider](../adobe-react-spectrum/react-aria-interactions-focusableprovider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `feature-react-wrapper/src/Badge/Badge.tsx`
- Read on 2026-12-02
- Fingerprint `baa78a47b740`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
