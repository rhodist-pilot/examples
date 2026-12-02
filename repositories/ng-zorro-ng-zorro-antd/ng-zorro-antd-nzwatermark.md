---
component: NG-ZORRO/ng-zorro-antd#components/watermark/watermark.component.ts:NzWatermark
name: NzWatermark
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@OriginRing"
ownerSource: codeowners
version: 22.2.1
score: 74.26
dimensions:
  accessibility: null
  api-design: 0.9333
  code-quality: 0.9813
  composition: 0.625
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.8883
  resilience: 0.6667
  security: 1
  testing: 0.4
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - input-defaults
  - input-documentation
  - ssr-compatibility
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/select/option.component.ts:NzOption
  - NG-ZORRO/ng-zorro-antd#components/badge/badge.component.ts:NzBadge
  - NG-ZORRO/ng-zorro-antd#components/splitter/splitter-panel.component.ts:NzSplitterPanel
  - NG-ZORRO/ng-zorro-antd#components/descriptions/descriptions-item.component.ts:NzDescriptionsItem
  - NG-ZORRO/ng-zorro-antd#components/image/image-group.component.ts:NzImageGroup
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 75698f70b0b4
---

# NzWatermark

[← all components](../../README.md) · 74.3 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@OriginRing](https://github.com/OriginRing) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzWatermark
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzWatermark"]{1.000, 0.933, 0.000, 0.400, 0.888, 0.981, 1.000, 0.667, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 93% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
| Performance | 0.05 | 60% | 5 of 6 | 89% |
| Code Quality | 0.08 | 70% | 7 of 7 | 98% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 67% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzWidth, nzHeight, nzRotate, nzZIndex, nzImage, nzContent, nzFont, nzGap, nzOffset. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Input defaults | API Design | 67% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
ng-content  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzWatermark
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzWatermark: [0.93, 0.50] radius: 8, color: #1a7f37
    NzOption: [0.82, 0.43]
    NzBadge: [0.61, 0.39]
    NzSplitterPanel: [0.49, 0.45]
    NzDescriptionsItem: [0.36, 0.57]
    NzImageGroup: [0.29, 0.66]
    NzOptionGroup: [0.27, 0.68]
    NotificationProvider: [0.12, 0.10]
    Tooltip: [0.08, 0.39]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 1 | [NzOption](ng-zorro-antd-nzoption.md) |
| 0.28 | 1 | [NzBadge](ng-zorro-antd-nzbadge.md) |
| 0.29 | 1 | [NzSplitterPanel](ng-zorro-antd-nzsplitterpanel.md) |
| 0.30 | 1 | [NzDescriptionsItem](ng-zorro-antd-nzdescriptionsitem.md) |
| 0.30 | 1 | [NzImageGroup](ng-zorro-antd-nzimagegroup.md) |
| 0.30 | 1 | [NzOptionGroup](ng-zorro-antd-nzoptiongroup.md) |
| 0.32 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.32 | 1 | [Tooltip](../ant-design-ant-design/antd-tooltip.md) |
| 0.32 | 1 | [NzCommentAction](ng-zorro-antd-nzcommentaction.md) |
| 0.32 | 1 | [Circular](../leboncoin-spark-android/spark-circular.md) |
| 0.33 | 1 | [Menu](../tailwindlabs-headlessui/headlessui-vue-menu.md) |
| 0.33 | 1 | [NzGraphEdge](ng-zorro-antd-nzgraphedge.md) |
| 0.33 | 1 | [NzSpaceCompact](ng-zorro-antd-nzspacecompact.md) |
| 0.33 | 1 | [Badge](../leboncoin-spark-android/spark-badge.md) |
| 0.33 | 1 | [NzLayout](ng-zorro-antd-nzlayout.md) |
| 0.33 | 1 | [Affix](../tusen-ai-naive-ui/naive-ui-affix.md) |
| 0.33 | 1 | [MessageProvider](../tusen-ai-naive-ui/naive-ui-messageprovider.md) |
| 0.33 | 1 | [DescriptionsItem](../tusen-ai-naive-ui/naive-ui-descriptionsitem.md) |
| 0.33 | 1 | [NIconWrapper](../tusen-ai-naive-ui/naive-ui-niconwrapper.md) |
| 0.33 | 1 | [TabPanel](../tailwindlabs-headlessui/headlessui-vue-tabpanel.md) |
| 0.33 | 1 | [NzCardTab](ng-zorro-antd-nzcardtab.md) |
| 0.33 | 1 | [NzTreeDropIndicator](ng-zorro-antd-nztreedropindicator.md) |
| 0.33 | 1 | [SparkUIRatingInput](../leboncoin-spark-ios/spark-sparkuiratinginput.md) |
| 0.33 | 5 | [DismissibleDrawerSheet](../leboncoin-spark-android/spark-dismissibledrawersheet.md), [ModalDrawerSheet](../leboncoin-spark-android/spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](../leboncoin-spark-android/spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](../leboncoin-spark-android/spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](../leboncoin-spark-android/spark-sparkpermanentdrawersheet.md) |
| 0.33 | 1 | [Tabs](../acme-design-system/fixture-feature-vue-compound-tabs.md) |
| 0.33 | 1 | [SliderThumb](../radix-ui-primitives/radix-ui-react-slider-sliderthumb.md) |
| 0.34 | 1 | [Timeline](../tusen-ai-naive-ui/naive-ui-timeline.md) |
| 0.34 | 1 | [TooltipProvider](../huntabyte-bits-ui/bits-ui-tooltipprovider.md) |
| 0.34 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.34 | 1 | [NzCollapse](ng-zorro-antd-nzcollapse.md) |
| 0.34 | 1 | [DialogTitle](../tailwindlabs-headlessui/headlessui-vue-dialogtitle.md) |
| 0.34 | 1 | [LoadingBarProvider](../tusen-ai-naive-ui/naive-ui-loadingbarprovider.md) |
| 0.34 | 1 | [SparkUIProgressBar](../leboncoin-spark-ios/spark-sparkuiprogressbar.md) |
| 0.34 | 1 | [NzSliderTrack](ng-zorro-antd-nzslidertrack.md) |
| 0.34 | 1 | [DialogPanel](../tailwindlabs-headlessui/headlessui-vue-dialogpanel.md) |
| 0.34 | 1 | [Slider.Value](../leboncoin-spark-web/spark-ui-components-slider-value.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/watermark/watermark.component.ts`
- Read on 2026-12-02
- Fingerprint `75698f70b0b4`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
