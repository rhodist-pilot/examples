---
component: acme/design-system#src/Badge/Badge.tsx:Badge
name: Badge
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 2.4.0
score: 51.84
dimensions:
  accessibility: null
  api-design: 0.8333
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.0714
  i18n: 0.6667
  performance: 1
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 0.06
  versioning: null
findings: 16
failing:
  - border-tokens
  - color-tokens
  - component-description
  - edge-case-coverage
  - element-access
  - few-hardcoded-values
  - input-documentation
  - spacing-tokens
  - state-coverage
  - style-overrides
  - test-existence
  - text-overflow-handling
  - theme-compatibility
  - typography-tokens
  - usage-examples
  - usage-guidance
similar:
  - acme/design-system#src/Avatar/Avatar.tsx:Avatar
  - leboncoin/spark-web#packages/components/src/progress-tracker/ProgressTrackerStepLabel.tsx:ProgressTracker.StepLabel
  - acme/design-system#src/Tooltip/Tooltip.tsx:Tooltip
  - acme/storefront#src/components/CartBadge.vue:CartBadge
  - acme/design-system#feature-swiftui-module/Sources/AcmeTag/Tag.swift:Tag
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 36d30928f8ab
---

# Badge

[← all components](../../README.md) · 51.8 · react · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Badge
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Badge"]{0.060, 0.833, 0.071, 0.000, 1.000, 1.000, 1.000, 0.667, 1.000, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 0 of 6 | 6%, below threshold |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 6 of 6 | 100% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 67% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, tone. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Typography tokens | Design Token Compliance | 0% | Every typography value that a design token could carry comes from one. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Hardcoded values | Design Token Compliance | 48% | The component's styles carry few values that a token change cannot reach. | Reduce the total hardcoded style values (13 found). Each one is a value that cannot respond to a token change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
span         text from prop  ·  6 styles, 6 hardcoded
└─ children  text from prop  ·  slot: default  ·  6 styles, 6 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **span** — 6 hardcoded style values that could come from design tokens.
- (~) **children** — 6 hardcoded style values that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Badge
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Badge · acme/react: [0.93, 0.50] radius: 8, color: #1a7f37
    Avatar: [0.82, 0.52]
    ProgressTracker.StepLabel: [0.60, 0.90]
    Tooltip: [0.42, 0.75]
    CartBadge: [0.34, 0.67]
    Tag: [0.32, 0.69]
    TextComposable · spark: [0.13, 0.83]
    TypographyItemView: [0.10, 0.67]
    TextComposable · spark-catalog: [0.08, 0.71]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.24 | 1 | [Avatar](acme-react-avatar.md) |
| 0.26 | 1 | [ProgressTracker.StepLabel](../leboncoin-spark-web/spark-ui-components-progresstracker-steplabel.md) |
| 0.27 | 1 | [Tooltip](acme-react-tooltip.md) |
| 0.28 | 1 | [CartBadge](../acme-storefront/acme-storefront-cartbadge.md) |
| 0.28 | 1 | [Tag](acmetag-tag.md) |
| 0.30 | 1 | [TextComposable · spark](../leboncoin-spark-android/spark-textcomposable.md) |
| 0.30 | 1 | [TypographyItemView](../leboncoin-spark-ios/sparkdemo-typographyitemview.md) |
| 0.30 | 1 | [TextComposable · spark-catalog](../leboncoin-spark-android/spark-catalog-textcomposable.md) |
| 0.30 | 3 | [CardTexts · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-examples-samples-toggles-checkboxexamples-cec96b75-cardtexts.md), [CardTexts · spark-catalog](../leboncoin-spark-android/spark-catalog-examples-samples-toggles-radiobuttonexamples-dc630b69-cardtexts.md), [CardTexts · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-examples-samples-toggles-switchexamples-3c179788-cardtexts.md) |
| 0.30 | 1 | [ProgressTracker.StepIndicator](../leboncoin-spark-web/spark-ui-components-progresstracker-stepindicator.md) |
| 0.30 | 1 | [ToastView](../leboncoin-spark-ios/sparkdemo-toastview.md) |
| 0.30 | 1 | [Table.BulkBarSelectedCount](../leboncoin-spark-web/spark-ui-components-table-bulkbarselectedcount.md) |
| 0.30 | 1 | [BadgeUIView](../leboncoin-spark-ios/spark-badgeuiview.md) |
| 0.30 | 1 | [BadgeView](../leboncoin-spark-ios/sparkcomponentbadge-badgeview.md) |
| 0.31 | 1 | [AvatarLetterState](../leboncoin-spark-android/spark-avatarletterstate.md) |
| 0.31 | 1 | [LayoutSpacingItemView](../leboncoin-spark-ios/sparkdemo-layoutspacingitemview.md) |
| 0.31 | 1 | [DimItemView](../leboncoin-spark-ios/sparkdemo-dimitemview.md) |
| 0.31 | 1 | [ButtonUIView](../leboncoin-spark-ios/spark-buttonuiview.md) |
| 0.31 | 1 | [BorderItemView](../leboncoin-spark-ios/sparkdemo-borderitemview.md) |
| 0.31 | 2 | [HorizontalDivider](../leboncoin-spark-android/spark-horizontaldivider.md), [VerticalDivider](../leboncoin-spark-android/spark-verticaldivider.md) |
| 0.31 | 1 | [Badge · AcmeKit](../acmekit/sources-badge.md) |
| 0.32 | 1 | [PriceTag · acme/design-system](installed-pods-sources-storefront-pricetag.md) |
| 0.32 | 1 | [ProgressTrackerIndicatorView](../leboncoin-spark-ios/sparkcomponentprogresstracker-progresstrackerindicatorview.md) |
| 0.32 | 1 | [IconView](../leboncoin-spark-ios/sparkcomponenticon-iconview.md) |
| 0.32 | 1 | [PriceTag · @acme/storefront](../acme-storefront/acme-storefront-pricetag.md) |
| 0.33 | 1 | [Badge · @fixture/feature-react-wrapper](fixture-feature-react-wrapper-badge.md) |
| 0.33 | 2 | [InterFilter](../leboncoin-spark-android/spark-catalog-interfilter.md), [UnionFilter](../leboncoin-spark-android/spark-catalog-unionfilter.md) |
| 0.33 | 1 | [SingleFilter](../leboncoin-spark-android/spark-catalog-singlefilter.md) |
| 0.33 | 1 | [CardHeading](../leboncoin-spark-android/spark-cardheading.md) |
| 0.33 | 1 | [HelperText](../leboncoin-spark-android/spark-catalog-helpertext.md) |
| 0.33 | 1 | [DirectionProbe](../sveltejs-kit/tests-directionprobe.md) |
| 0.33 | 1 | [ScrollingList.Controls](../leboncoin-spark-web/spark-ui-components-scrollinglist-controls.md) |
| 0.33 | 1 | [IconWrapper](../ant-design-ant-design/antd-iconwrapper.md) |
| 0.33 | 1 | [SparkBadge](../leboncoin-spark-ios/sparkcomponentbadge-sparkbadge.md) |
| 0.33 | 2 | [Badge · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-badge-badge.md), [Blockquote](../huntabyte-bits-ui/docs-blockquote.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/Badge/Badge.tsx`
- Read on 2026-12-02
- Fingerprint `36d30928f8ab`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
