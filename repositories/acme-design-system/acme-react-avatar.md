---
component: acme/design-system#src/Avatar/Avatar.tsx:Avatar
name: Avatar
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 2.4.0
score: 53.65
dimensions:
  accessibility: 0
  api-design: 0.7
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.2619
  i18n: 0.0833
  performance: 1
  resilience: 1
  security: 0.8696
  testing: 0
  token-compliance: 0.6799
  versioning: null
findings: 17
failing:
  - border-tokens
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - image-name
  - input-defaults
  - input-documentation
  - state-coverage
  - style-overrides
  - test-existence
  - text-overflow-handling
  - token-resolution-safety
  - translatable-text
  - usage-examples
  - usage-guidance
  - validated-urls
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/toggles/CheckboxExamples.kt:CardTexts
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/toggles/RadioButtonExamples.kt:CardTexts
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/toggles/SwitchExamples.kt:CardTexts
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/divider/DivivderConfigurator.kt:TextComposable
  - acme/design-system#src/Badge/Badge.tsx:Badge
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e88ad471bc13
---

# Avatar

[← all components](../../README.md) · 53.6 · react · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Avatar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Avatar"]{0.000, 0.680, 0.700, 0.262, 0.000, 1.000, 1.000, 1.000, 0.083, 1.000, 0.375, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 0 of 1 | 0%, below threshold |
| Design Token Compliance | 0.16 | 60% | 4 of 6 | 68% |
| API Design | 0.10 | 70% | 2 of 4 | 70% |
| Documentation | 0.10 | 70% | 1 of 6 | 26%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 6 of 6 | 100% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 8%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Image names | Accessibility | 0% | Every image has a name assistive technology can announce. | Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Token resolution safety | Design Token Compliance | 0% | Every token the component references renders something sensible if the token is missing. | 5 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Text overflow | Internationalization | 25% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 67% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: size. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
span    text from computed  ·  6 styles, 3 hardcoded
└─ img  when src is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **span** — 3 hardcoded style values that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Avatar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Avatar: [0.93, 0.50] radius: 8, color: #1a7f37
    CardTexts · spark-catalog +2 tied: [0.82, 0.70]
    TextComposable · spark-catalog: [0.78, 0.74]
    Badge · acme/react: [0.59, 0.47]
    ToastView: [0.51, 0.70]
    TextComposable · spark: [0.49, 0.90]
    DirectionProbe: [0.18, 0.82]
    AvatarLetterState: [0.11, 0.87]
    HelperText: [0.08, 0.59]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 3 | [CardTexts · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-examples-samples-toggles-checkboxexamples-cec96b75-cardtexts.md), [CardTexts · spark-catalog](../leboncoin-spark-android/spark-catalog-examples-samples-toggles-radiobuttonexamples-dc630b69-cardtexts.md), [CardTexts · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-examples-samples-toggles-switchexamples-3c179788-cardtexts.md) |
| 0.23 | 1 | [TextComposable · spark-catalog](../leboncoin-spark-android/spark-catalog-textcomposable.md) |
| 0.24 | 1 | [Badge · @acme/react](acme-react-badge.md) |
| 0.25 | 1 | [ToastView](../leboncoin-spark-ios/sparkdemo-toastview.md) |
| 0.25 | 1 | [TextComposable · spark](../leboncoin-spark-android/spark-textcomposable.md) |
| 0.27 | 1 | [DirectionProbe](../sveltejs-kit/tests-directionprobe.md) |
| 0.28 | 1 | [AvatarLetterState](../leboncoin-spark-android/spark-avatarletterstate.md) |
| 0.28 | 1 | [HelperText](../leboncoin-spark-android/spark-catalog-helpertext.md) |
| 0.29 | 1 | [SectionHeader](../leboncoin-spark-android/spark-catalog-sectionheader.md) |
| 0.30 | 1 | [TypographyItemView](../leboncoin-spark-ios/sparkdemo-typographyitemview.md) |
| 0.30 | 1 | [PriceTag · @acme/storefront](../acme-storefront/acme-storefront-pricetag.md) |
| 0.30 | 1 | [TextFieldText](../leboncoin-spark-android/spark-textfieldtext.md) |
| 0.30 | 1 | [LayoutSpacingItemView](../leboncoin-spark-ios/sparkdemo-layoutspacingitemview.md) |
| 0.30 | 2 | [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-configurator-samples-card-cardconfigurator-6ab910b9-cardcontent.md), [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-samples-card-cardhighlightedconfigurator-5648b5e4-cardcontent.md) |
| 0.30 | 1 | [DimItemView](../leboncoin-spark-ios/sparkdemo-dimitemview.md) |
| 0.30 | 2 | [Label](../radix-ui-primitives/radix-ui-react-label-label.md), [VisuallyHidden](../radix-ui-primitives/radix-ui-react-visually-hidden-visuallyhidden.md) |
| 0.30 | 1 | [A11YLabel](../leboncoin-spark-ios/spark-a11ylabel.md) |
| 0.31 | 1 | [BadgeView](../leboncoin-spark-ios/sparkcomponentbadge-badgeview.md) |
| 0.31 | 1 | [SingleNumber](../ant-design-ant-design/antd-singlenumber.md) |
| 0.31 | 1 | [BorderItemView](../leboncoin-spark-ios/sparkdemo-borderitemview.md) |
| 0.31 | 1 | [NzHighlight](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzhighlight.md) |
| 0.31 | 1 | [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) |
| 0.31 | 1 | [Indent](../react-component-tree/rc-component-tree-indent.md) |
| 0.31 | 1 | [LogLine](../tusen-ai-naive-ui/naive-ui-logline.md) |
| 0.31 | 1 | [CartBadge](../acme-storefront/acme-storefront-cartbadge.md) |
| 0.31 | 1 | [ProgressTrackerIndicatorView](../leboncoin-spark-ios/sparkcomponentprogresstracker-progresstrackerindicatorview.md) |
| 0.31 | 1 | [FocusGuard](../mui-base-ui/base-ui-react-focusguard.md) |
| 0.31 | 1 | [Badge · AcmeKit](../acmekit/sources-badge.md) |
| 0.32 | 1 | [SparkBadge](../leboncoin-spark-ios/sparkcomponentbadge-sparkbadge.md) |
| 0.32 | 1 | [PriceTag · @fixture/installed-storefront](../acme-storefront/fixture-installed-storefront-pricetag.md) |
| 0.32 | 1 | [PriceTag · acme/design-system](installed-pods-sources-storefront-pricetag.md) |
| 0.32 | 1 | [Tooltip](acme-react-tooltip.md) |
| 0.33 | 1 | [NzSkeletonElementInput](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementinput.md) |
| 0.33 | 1 | [BenchmarkExampleItem](../leboncoin-spark-android/catalog-benchmarkexampleitem.md) |
| 0.33 | 1 | [BadgeUIView](../leboncoin-spark-ios/spark-badgeuiview.md) |
| 0.33 | 1 | [Element](../ant-design-ant-design/antd-element.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/Avatar/Avatar.tsx`
- Read on 2026-12-02
- Fingerprint `e88ad471bc13`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
