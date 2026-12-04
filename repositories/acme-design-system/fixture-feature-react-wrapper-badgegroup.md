---
component: acme/design-system#feature-react-wrapper/src/Badge/Badge.tsx:BadgeGroup
name: BadgeGroup
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 1.1.0
score: 76.91
dimensions:
  accessibility: 0.6
  api-design: 1
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.5625
  i18n: 1
  performance: 1
  resilience: 0
  security: 1
  testing: 0.4
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - accessibility-tests
  - component-description
  - edge-case-coverage
  - input-documentation
  - labels-from-page
  - null-tolerance
  - semantic-elements
  - style-overrides
  - usage-examples
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/carousel-item/carousel-item.ts:WaCarouselItem
  - acme/design-system#feature-vue-indirection/src/Chip/Chip.ts:ChipGroup
  - tusen-ai/naive-ui#src/button-group/src/ButtonGroup.tsx:ButtonGroup
  - tusen-ai/naive-ui#src/menu/src/MenuOptionGroup.tsx:NMenuOptionGroup
  - ant-design/ant-design#components/locale/index.tsx:LocaleProvider
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: c436721b4af5
---

# BadgeGroup

[← all components](../../README.md) · 76.9 · react · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title BadgeGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["BadgeGroup"]{0.600, 1.000, 1.000, 0.563, 0.400, 1.000, 1.000, 1.000, 1.000, 0.000, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 3 of 5 | 60%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 4 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there; in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Input documentation | Documentation | 50% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div          text from prop  ·  role="group"  ·  aria-label="(dynamic)"
└─ children  text from prop  ·  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title BadgeGroup
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    BadgeGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    WaCarouselItem: [0.82, 0.39]
    ChipGroup: [0.49, 0.66]
    ButtonGroup: [0.30, 0.23]
    NMenuOptionGroup: [0.16, 0.10]
    LocaleProvider: [0.14, 0.32]
    FloatButtonGroup: [0.12, 0.15]
    ClearPressResponder +2 tied: [0.09, 0.48]
    Skeleton.Node: [0.08, 0.52]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.18 | 1 | [WaCarouselItem](../shoelace-style-webawesome/awesome-me-webawesome-wacarouselitem.md) |
| 0.21 | 1 | [ChipGroup](fixture-feature-vue-indirection-chipgroup.md) |
| 0.23 | 1 | [ButtonGroup](../tusen-ai-naive-ui/naive-ui-buttongroup.md) |
| 0.24 | 1 | [NMenuOptionGroup](../tusen-ai-naive-ui/naive-ui-nmenuoptiongroup.md) |
| 0.24 | 1 | [LocaleProvider](../ant-design-ant-design/antd-localeprovider.md) |
| 0.24 | 1 | [FloatButtonGroup](../tusen-ai-naive-ui/naive-ui-floatbuttongroup.md) |
| 0.24 | 3 | [ClearPressResponder](../adobe-react-spectrum/react-aria-interactions-clearpressresponder.md), [FormFieldProvider](../leboncoin-spark-web/spark-ui-components-formfieldprovider.md), [RadioGroupProvider](../leboncoin-spark-web/spark-ui-components-radiogroupprovider.md) |
| 0.24 | 1 | [Skeleton.Node](../ant-design-ant-design/antd-skeleton-node.md) |
| 0.25 | 2 | [DirectionProvider](../radix-ui-primitives/radix-ui-react-direction-directionprovider.md), [FocusScopeBranchProvider](../radix-ui-primitives/radix-ui-react-focus-scope-focusscopebranchprovider.md) |
| 0.25 | 1 | [MotionWrapper](../ant-design-ant-design/antd-motionwrapper.md) |
| 0.25 | 1 | [SizeContextProvider](../ant-design-ant-design/antd-sizecontextprovider.md) |
| 0.25 | 1 | [DisabledContextProvider](../ant-design-ant-design/antd-disabledcontextprovider.md) |
| 0.25 | 2 | [AnimatedButtons](../leboncoin-spark-web/spark-animatedbuttons.md), [Carousel.Viewport](../leboncoin-spark-web/spark-ui-components-carousel-viewport.md) |
| 0.25 | 1 | [PortalConsumer](../huntabyte-bits-ui/bits-ui-portalconsumer.md) |
| 0.25 | 1 | [Transform](../react-component-color-picker/rc-component-color-picker-transform.md) |
| 0.25 | 1 | [CommandWrapper](../huntabyte-bits-ui/docs-commandwrapper.md) |
| 0.25 | 1 | [FloatingLayer](../huntabyte-bits-ui/bits-ui-floatinglayer.md) |
| 0.25 | 1 | [SubItem](../huntabyte-bits-ui/docs-subitem.md) |
| 0.26 | 1 | [PressResponder](../adobe-react-spectrum/react-aria-interactions-pressresponder.md) |
| 0.26 | 1 | [FocusableProvider](../adobe-react-spectrum/react-aria-interactions-focusableprovider.md) |
| 0.26 | 8 | [Combobox.LeadingIcon](../leboncoin-spark-web/spark-ui-components-combobox-leadingicon.md), [ComboboxGroupProvider](../leboncoin-spark-web/spark-ui-components-comboboxgroupprovider.md), [Dropdown.LeadingIcon](../leboncoin-spark-web/spark-ui-components-dropdown-leadingicon.md), [DropdownGroupProvider](../leboncoin-spark-web/spark-ui-components-dropdowngroupprovider.md), [Select.LeadingIcon](../leboncoin-spark-web/spark-ui-components-select-leadingicon.md), [SelectGroupProvider](../leboncoin-spark-web/spark-ui-components-selectgroupprovider.md) and 2 more |
| 0.26 | 3 | [IdProvider](../tailwindlabs-headlessui/headlessui-react-idprovider.md), [PopoverProvider](../leboncoin-spark-web/spark-ui-components-popoverprovider.md), [PrimitiveNode](../rhodist-pilot-primitives/repo-ssr-testing-primitivenode.md) |
| 0.26 | 5 | [EmphasizeDim1](../leboncoin-spark-android/spark-core-emphasizedim1.md), [EmphasizeDim2](../leboncoin-spark-android/spark-core-emphasizedim2.md), [EmphasizeDim3](../leboncoin-spark-android/spark-core-emphasizedim3.md), [EmphasizeDim4](../leboncoin-spark-android/spark-core-emphasizedim4.md), [EmphasizeDim5](../leboncoin-spark-android/spark-core-emphasizedim5.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `feature-react-wrapper/src/Badge/Badge.tsx`
- Read on 2026-12-04
- Fingerprint `c436721b4af5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
