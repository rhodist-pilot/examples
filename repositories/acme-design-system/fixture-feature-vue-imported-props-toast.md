---
component: acme/design-system#feature-vue-imported-props/src/Toast/Toast.vue:Toast
name: Toast
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 1.1.0
score: 84.82
dimensions:
  accessibility: 0.9464
  api-design: 1
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.7292
  i18n: 0.7143
  performance: 0.8333
  resilience: 1
  security: 1
  testing: 0.5692
  token-compliance: 0.6614
  versioning: null
findings: 9
failing:
  - border-tokens
  - component-description
  - edge-case-coverage
  - input-documentation
  - interaction-tests
  - semantic-elements
  - token-resolution-safety
  - tree-shakability
  - visual-regression-baseline
similar:
  - acme/design-system#feature-rhodist-ignore/src/Banner/Banner.vue:Banner
  - vendor/ui-kit#src/Banner.tsx:Banner
  - acme/design-system#feature-vue-scss/src/Callout/Callout.vue:Callout
  - acme/design-system#feature-vue-indirection/src/Chip/Chip.ts:Chip
  - acme/storefront#src/components/PromoBanner.vue:PromoBanner
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e829d7a465ff
---

# Toast

[← all components](../../README.md) · 84.8 · vue · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Toast
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Toast"]{0.946, 0.661, 1.000, 0.729, 0.569, 0.833, 1.000, 1.000, 0.714, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 8 of 9 | 95% |
| Design Token Compliance | 0.12 | 60% | 4 of 6 | 66% |
| API Design | 0.10 | 70% | 5 of 5 | 100% |
| Documentation | 0.10 | 70% | 5 of 7 | 73% |
| Testing | 0.12 | 60% | 2 of 5 | 57%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 2 could not be checked | 83% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 2 of 2 | 71% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Token resolution safety | Design Token Compliance | 0% | Every token the component references renders something sensible if the token is missing. | 9 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; it is published as a module consumers can import from. Publish it so the build can leave the rest behind. |
| Border tokens | Design Token Compliance | 50% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Semantic elements | Accessibility | 50% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Input documentation | Documentation | 67% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onDismiss, onExpire. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).

## What it renders

4 elements, nested 2 deep: 1 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div        role="status"  ·  aria-live="polite"  ·  7 styles, 2 hardcoded
├─ p       text from prop
├─ slot    slot: action
└─ button  name "Dismiss notification"  ·  "×"  ·  when dismissible is true  ·  aria-label="Dismiss notification"  ·  4 styles, 3 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **div** — 2 hardcoded style values that could come from design tokens.
- (~) **button** — 3 hardcoded style values that could come from design tokens.
- (i) **button** — Text written directly into the component, not through translation.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Toast
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Toast · fixture/feature-vue-imported-props: [0.93, 0.50] radius: 8, color: #1a7f37
    Banner · fixture/feature-rhodist-ignore: [0.82, 0.48]
    Banner · vendor/ui-kit: [0.73, 0.18]
    Callout: [0.28, 0.55]
    Chip · fixture/feature-vue-indirection: [0.26, 0.55]
    PromoBanner: [0.18, 0.10]
    AppButton: [0.14, 0.21]
    Button · AcmeButtonUIKit: [0.09, 0.51]
    Button · fixture/feature-react-composition: [0.08, 0.42]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.34 | 1 | [Banner · @fixture/feature-rhodist-ignore](fixture-feature-rhodist-ignore-banner.md) |
| 0.35 | 1 | [Banner · @vendor/ui-kit](../vendor-ui-kit/vendor-ui-kit-banner.md) |
| 0.42 | 1 | [Callout](fixture-feature-vue-scss-callout.md) |
| 0.42 | 1 | [Chip · @fixture/feature-vue-indirection](fixture-feature-vue-indirection-chip.md) |
| 0.43 | 1 | [PromoBanner](../acme-storefront/acme-storefront-promobanner.md) |
| 0.44 | 1 | [AppButton](../acme-storefront/acme-storefront-appbutton.md) |
| 0.44 | 1 | [Button · AcmeButtonUIKit](acmebuttonuikit-button.md) |
| 0.45 | 1 | [Button · @fixture/feature-react-composition](fixture-feature-react-composition-button.md) |
| 0.45 | 1 | [Chip · @fixture/feature-npm-peers](fixture-feature-npm-peers-chip.md) |
| 0.45 | 1 | [Button · @fixture/calibration-vue](fixture-calibration-vue-button.md) |
| 0.45 | 1 | [AcmeButton](../acme-ios/acmeui-acmebutton.md) |
| 0.46 | 1 | [Alert](fixture-feature-vue-jsx-alert.md) |
| 0.46 | 1 | [Banner · @fixture/feature-markdown-outliers](fixture-feature-markdown-outliers-banner.md) |
| 0.46 | 1 | [CartBadge](../acme-storefront/acme-storefront-cartbadge.md) |
| 0.46 | 1 | [ChipUIView](../leboncoin-spark-ios/spark-chipuiview.md) |
| 0.46 | 1 | [Button · @fixture/calibration-angular](fixture-calibration-angular-button.md) |
| 0.46 | 1 | [Button · @acme/react](acme-react-button.md) |
| 0.47 | 1 | [Toast · @fixture/feature-markdown-outliers](fixture-feature-markdown-outliers-toast.md) |
| 0.47 | 2 | [Button · @fixture/calibration-lit](fixture-calibration-lit-button.md), [Button · @fixture/calibration-webcomponents](fixture-calibration-webcomponents-button.md) |
| 0.47 | 1 | [Tag · @fixture/feature-unshipped-demo](fixture-feature-unshipped-demo-tag.md) |
| 0.47 | 1 | [NzCollapsePanel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcollapsepanel.md) |
| 0.47 | 1 | [BadgeView](../leboncoin-spark-ios/sparkcomponentbadge-badgeview.md) |
| 0.47 | 1 | [Button · @fixture/calibration-react](fixture-calibration-react-button.md) |
| 0.48 | 1 | [ButtonUIView](../leboncoin-spark-ios/spark-buttonuiview.md) |
| 0.48 | 1 | [Tag · AcmeTag](acmetag-tag.md) |
| 0.48 | 1 | [ClearButton](../leboncoin-spark-ios/sparkcomponentformfield-clearbutton.md) |
| 0.48 | 1 | [TextLinkUIView](../leboncoin-spark-ios/spark-textlinkuiview.md) |
| 0.48 | 1 | [Dialog](fixture-feature-react-composition-dialog.md) |
| 0.48 | 1 | [NzTdAddOn](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztdaddon.md) |
| 0.48 | 1 | [RatingStar](../leboncoin-spark-android/spark-ratingstar.md) |
| 0.48 | 1 | [NzCascaderOption](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcascaderoption.md) |
| 0.48 | 1 | [Avatar.OnlineBadge](../leboncoin-spark-web/spark-ui-components-avatar-onlinebadge.md) |
| 0.48 | 1 | [Spinner](../leboncoin-spark-web/spark-ui-components-spinner.md) |
| 0.48 | 1 | [IconButton](acme-react-iconbutton.md) |
| 0.48 | 1 | [ConfigedSegmentedControl](../leboncoin-spark-android/spark-catalog-configedsegmentedcontrol.md) |
| 0.48 | 1 | [Button · @fixture/scoring-button-good](../acme-ui-components/fixture-scoring-button-good-button.md) |
| 0.48 | 1 | [WaQrCode](../shoelace-style-webawesome/awesome-me-webawesome-waqrcode.md) |
| 0.48 | 2 | [SparkUIRatingDisplay](../leboncoin-spark-ios/spark-sparkuiratingdisplay.md), [SparkUIXXX](../leboncoin-spark-ios/spark-claude-skills-spark-component-view-template-uikit-sparkuixxx-sparkuixxx.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `feature-vue-imported-props/src/Toast/Toast.vue`
- Read on 2026-12-02
- Fingerprint `e829d7a465ff`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
