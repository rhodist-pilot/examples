---
component: acme/design-system#src/Tooltip/Tooltip.tsx:Tooltip
name: Tooltip
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 2.4.0
score: 70.91
dimensions:
  accessibility: 0.75
  api-design: 0.8
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.3571
  i18n: 1
  performance: 1
  resilience: null
  security: 0.8261
  testing: 0
  token-compliance: 0.9286
  versioning: null
findings: 11
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - no-raw-markup
  - semantic-elements
  - state-coverage
  - style-overrides
  - test-existence
  - token-resolution-safety
  - usage-examples
  - usage-guidance
similar:
  - acme/design-system#src/Badge/Badge.tsx:Badge
  - acme/storefront#src/components/CartBadge.vue:CartBadge
  - leboncoin/spark-web#packages/components/src/progress-tracker/ProgressTrackerStepLabel.tsx:ProgressTracker.StepLabel
  - leboncoin/spark-web#packages/components/src/table/TableBulkBar.tsx:Table.BulkBarSelectedCount
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Toast/ToastView.swift:ToastView
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 4fbcaad9f745
---

# Tooltip

[← all components](../../README.md) · 70.9 · react · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Tooltip
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["Tooltip"]{0.750, 0.929, 0.800, 0.357, 0.000, 1.000, 1.000, 1.000, 1.000, 0.625, 0.826}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 3 of 4 | 75%, below threshold |
| Design Token Compliance | 0.16 | 60% | 5 of 6 | 93% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 2 of 6 | 36%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 6 of 6 | 100% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 3 of 3 | 100% |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 6 of 7 | 83%, below threshold |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Raw markup | Security | 0% | The component never hands the renderer unsanitized text to interpret as markup. | Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Token resolution safety | Design Token Compliance | 0% | Every token the component references renders something sensible if the token is missing. | 8 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
span         text from prop  ·  onFocus onBlur  ·  aria-describedby="(dynamic)"  ·  2 styles, 2 hardcoded
├─ children  text from prop  ·  slot: default
└─ span      when open is true  ·  role="tooltip"  ·  6 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **span** — 2 hardcoded style values that could come from design tokens.
- (~) **span** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Tooltip
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Tooltip: [0.93, 0.50] radius: 8, color: #1a7f37
    Badge · acme/react: [0.82, 0.10]
    CartBadge: [0.64, 0.38]
    ProgressTracker.StepLabel: [0.48, 0.74]
    Table.BulkBarSelectedCount: [0.20, 0.70]
    ToastView: [0.15, 0.38]
    TextComposable · spark-catalog: [0.12, 0.43]
    Avatar: [0.09, 0.14]
    AvatarLetterState: [0.08, 0.59]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [Badge · @acme/react](acme-react-badge.md) |
| 0.29 | 1 | [CartBadge](../acme-storefront/acme-storefront-cartbadge.md) |
| 0.30 | 1 | [ProgressTracker.StepLabel](../leboncoin-spark-web/spark-ui-components-progresstracker-steplabel.md) |
| 0.32 | 1 | [Table.BulkBarSelectedCount](../leboncoin-spark-web/spark-ui-components-table-bulkbarselectedcount.md) |
| 0.32 | 1 | [ToastView](../leboncoin-spark-ios/sparkdemo-toastview.md) |
| 0.32 | 1 | [TextComposable · spark-catalog](../leboncoin-spark-android/spark-catalog-textcomposable.md) |
| 0.32 | 1 | [Avatar](acme-react-avatar.md) |
| 0.33 | 1 | [AvatarLetterState](../leboncoin-spark-android/spark-avatarletterstate.md) |
| 0.33 | 1 | [LayoutSpacingItemView](../leboncoin-spark-ios/sparkdemo-layoutspacingitemview.md) |
| 0.33 | 1 | [DimItemView](../leboncoin-spark-ios/sparkdemo-dimitemview.md) |
| 0.33 | 1 | [BorderItemView](../leboncoin-spark-ios/sparkdemo-borderitemview.md) |
| 0.33 | 1 | [ProgressTracker.StepIndicator](../leboncoin-spark-web/spark-ui-components-progresstracker-stepindicator.md) |
| 0.33 | 1 | [TextComposable · spark](../leboncoin-spark-android/spark-textcomposable.md) |
| 0.33 | 1 | [ButtonUIView](../leboncoin-spark-ios/spark-buttonuiview.md) |
| 0.33 | 1 | [ProgressTrackerIndicatorView](../leboncoin-spark-ios/sparkcomponentprogresstracker-progresstrackerindicatorview.md) |
| 0.33 | 1 | [Badge · AcmeKit](../acmekit/sources-badge.md) |
| 0.33 | 1 | [BadgeUIView](../leboncoin-spark-ios/spark-badgeuiview.md) |
| 0.33 | 1 | [SnackbarUIView](../leboncoin-spark-ios/spark-snackbaruiview.md) |
| 0.33 | 1 | [TypographyItemView](../leboncoin-spark-ios/sparkdemo-typographyitemview.md) |
| 0.34 | 1 | [CardHeading](../leboncoin-spark-android/spark-cardheading.md) |
| 0.34 | 1 | [PriceTag](installed-pods-sources-storefront-pricetag.md) |
| 0.34 | 1 | [IconWrapper](../ant-design-ant-design/antd-iconwrapper.md) |
| 0.34 | 3 | [CardTexts · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-examples-samples-toggles-checkboxexamples-cec96b75-cardtexts.md), [CardTexts · spark-catalog](../leboncoin-spark-android/spark-catalog-examples-samples-toggles-radiobuttonexamples-dc630b69-cardtexts.md), [CardTexts · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-examples-samples-toggles-switchexamples-3c179788-cardtexts.md) |
| 0.35 | 1 | [Badge · @fixture/feature-react-wrapper](fixture-feature-react-wrapper-badge.md) |
| 0.36 | 1 | [DirectionProbe](../sveltejs-kit/tests-directionprobe.md) |
| 0.36 | 2 | [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-configurator-samples-card-cardconfigurator-6ab910b9-cardcontent.md), [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-samples-card-cardhighlightedconfigurator-5648b5e4-cardcontent.md) |
| 0.36 | 1 | [Field](fixture-feature-react-composition-field.md) |
| 0.36 | 1 | [DropShadowItemView](../leboncoin-spark-ios/sparkdemo-dropshadowitemview.md) |
| 0.36 | 1 | [Chip](fixture-feature-npm-peers-chip.md) |
| 0.36 | 1 | [LocaleProvider](../ant-design-ant-design/antd-localeprovider.md) |
| 0.36 | 1 | [Dropdown.ItemText](../leboncoin-spark-web/spark-ui-components-dropdown-itemtext.md) |
| 0.36 | 1 | [AnimatedHero](../leboncoin-spark-web/spark-animatedhero.md) |
| 0.36 | 1 | [ScenarioShowcase](../leboncoin-spark-android/catalog-scenarioshowcase.md) |
| 0.37 | 1 | [VerticalAlignmentExample](../leboncoin-spark-android/spark-catalog-verticalalignmentexample.md) |
| 0.37 | 1 | [Indent](../react-component-tree/rc-component-tree-indent.md) |
| 0.37 | 1 | [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) |
| 0.37 | 1 | [ClearPressResponder](../adobe-react-spectrum/react-aria-interactions-clearpressresponder.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/Tooltip/Tooltip.tsx`
- Read on 2026-12-02
- Fingerprint `4fbcaad9f745`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
