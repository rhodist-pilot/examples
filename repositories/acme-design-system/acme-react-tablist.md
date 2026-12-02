---
component: acme/design-system#src/Tabs/Tabs.tsx:TabList
name: TabList
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 2.4.0
score: 61.8
dimensions:
  accessibility: 0.6
  api-design: 0.75
  code-quality: 1
  composition: 0.25
  dependencies: 1
  documentation: 0.3571
  i18n: 0.7778
  performance: 1
  resilience: null
  security: 1
  testing: 0
  token-compliance: 0.7021
  versioning: null
findings: 15
failing:
  - border-tokens
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - element-access
  - labels-from-page
  - semantic-elements
  - ssr-compatibility
  - state-coverage
  - style-overrides
  - test-existence
  - text-overflow-handling
  - token-resolution-safety
  - usage-examples
  - usage-guidance
similar:
  - acme/design-system#src/Tabs/Tabs.tsx:Tabs
  - acme/design-system#src/Tabs/Tabs.tsx:TabPanel
  - acme/design-system#src/Tabs/Tabs.tsx:Tab
  - acme/design-system#src/Tooltip/Tooltip.tsx:Tooltip
  - acme/design-system#src/Switch/Switch.tsx:Switch
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 8649a55a78a9
---

# TabList

[← all components](../../README.md) · 61.8 · react · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TabList
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["TabList"]{0.600, 0.702, 0.750, 0.357, 0.000, 1.000, 1.000, 1.000, 0.778, 0.250, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 5 | 60%, below threshold |
| Design Token Compliance | 0.12 | 60% | 5 of 7 | 70% |
| API Design | 0.10 | 70% | 3 of 5 | 75% |
| Documentation | 0.10 | 70% | 2 of 6 | 36%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 6 of 6 | 100% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 2 of 3 | 78% |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 25%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put the attributes the page passes on the element that carries the component's role, or accept aria-label, aria-labelledby and aria-describedby as inputs and set them there. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Token resolution safety | Design Token Compliance | 0% | Every token the component references renders something sensible if the token is missing. | 10 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div          text from prop  ·  onKeyDown  ·  role="tablist"  ·  aria-label="(dynamic)"  ·  2 styles, 1 hardcoded
└─ children  text from prop  ·  slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **div** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title TabList
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TabList · acme/react: [0.93, 0.50] radius: 8, color: #1a7f37
    Tabs: [0.82, 0.51]
    TabPanel: [0.79, 0.50]
    Tab: [0.21, 0.63]
    Tooltip: [0.20, 0.79]
    Switch: [0.12, 0.10]
    OpenClosedProvider +1 tied: [0.12, 0.72]
    Dialog: [0.10, 0.88]
    CardHeading: [0.08, 0.53]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [Tabs](acme-react-tabs.md) |
| 0.26 | 1 | [TabPanel](acme-react-tabpanel.md) |
| 0.37 | 1 | [Tab](acme-react-tab.md) |
| 0.38 | 1 | [Tooltip](acme-react-tooltip.md) |
| 0.39 | 1 | [Switch](acme-react-switch.md) |
| 0.39 | 2 | [OpenClosedProvider](../tailwindlabs-headlessui/headlessui-react-openclosedprovider.md), [ResetOpenClosedProvider](../tailwindlabs-headlessui/headlessui-react-resetopenclosedprovider.md) |
| 0.39 | 1 | [Dialog](fixture-feature-react-composition-dialog.md) |
| 0.40 | 1 | [CardHeading](../leboncoin-spark-android/spark-cardheading.md) |
| 0.40 | 1 | [ScenarioShowcase](../leboncoin-spark-android/catalog-scenarioshowcase.md) |
| 0.40 | 2 | [CloseProvider](../tailwindlabs-headlessui/headlessui-react-closeprovider.md), [DisabledProvider](../tailwindlabs-headlessui/headlessui-react-disabledprovider.md) |
| 0.40 | 2 | [ComboboxItemProvider](../leboncoin-spark-web/spark-ui-components-comboboxitemprovider.md), [DropdownItemProvider](../leboncoin-spark-web/spark-ui-components-dropdownitemprovider.md) |
| 0.41 | 1 | [Badge · @acme/react](acme-react-badge.md) |
| 0.41 | 1 | [LocaleProvider](../ant-design-ant-design/antd-localeprovider.md) |
| 0.41 | 1 | [TabList · @fixture/feature-vue-compound](fixture-feature-vue-compound-tablist.md) |
| 0.41 | 1 | [CheckboxControlUIView](../leboncoin-spark-ios/spark-checkboxcontroluiview.md) |
| 0.41 | 1 | [IconUIView](../leboncoin-spark-ios/spark-iconuiview.md) |
| 0.41 | 3 | [ClearPressResponder](../adobe-react-spectrum/react-aria-interactions-clearpressresponder.md), [FormFieldProvider](../leboncoin-spark-web/spark-ui-components-formfieldprovider.md), [RadioGroupProvider](../leboncoin-spark-web/spark-ui-components-radiogroupprovider.md) |
| 0.41 | 1 | [Skeleton.Node](../ant-design-ant-design/antd-skeleton-node.md) |
| 0.41 | 2 | [DirectionProvider](../radix-ui-primitives/radix-ui-react-direction-directionprovider.md), [FocusScopeBranchProvider](../radix-ui-primitives/radix-ui-react-focus-scope-focusscopebranchprovider.md) |
| 0.41 | 1 | [ProgressBarMainUIViewDeprecated](../leboncoin-spark-ios/spark-progressbarmainuiviewdeprecated.md) |
| 0.41 | 1 | [TabLayout](../leboncoin-spark-android/spark-tablayout.md) |
| 0.41 | 1 | [MotionWrapper](../ant-design-ant-design/antd-motionwrapper.md) |
| 0.41 | 1 | [SizeContextProvider](../ant-design-ant-design/antd-sizecontextprovider.md) |
| 0.41 | 2 | [AnimatedButtons](../leboncoin-spark-web/spark-animatedbuttons.md), [Carousel.Viewport](../leboncoin-spark-web/spark-ui-components-carousel-viewport.md) |
| 0.41 | 1 | [DisabledContextProvider](../ant-design-ant-design/antd-disabledcontextprovider.md) |
| 0.41 | 1 | [SupportingText](../leboncoin-spark-android/spark-supportingtext.md) |
| 0.41 | 1 | [ButtonUIView](../leboncoin-spark-ios/spark-buttonuiview.md) |
| 0.41 | 1 | [ButtonImageView](../leboncoin-spark-ios/sparkcomponentbutton-buttonimageview.md) |
| 0.42 | 1 | [Badge · AcmeKit](../acmekit/sources-badge.md) |
| 0.42 | 1 | [BadgeUIView](../leboncoin-spark-ios/spark-badgeuiview.md) |
| 0.42 | 1 | [FileUploadComponentView](../leboncoin-spark-ios/sparkdemo-fileuploadcomponentview.md) |
| 0.42 | 1 | [SubItem](../huntabyte-bits-ui/docs-subitem.md) |
| 0.42 | 1 | [PortalConsumer](../huntabyte-bits-ui/bits-ui-portalconsumer.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/Tabs/Tabs.tsx`
- Read on 2026-12-02
- Fingerprint `8649a55a78a9`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
