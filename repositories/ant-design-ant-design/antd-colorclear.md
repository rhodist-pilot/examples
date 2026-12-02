---
component: ant-design/ant-design#components/color-picker/components/ColorClear.tsx:ColorClear
name: ColorClear
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 64.92
dimensions:
  accessibility: 0.7857
  api-design: 0.6429
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.7865
  resilience: 0.2
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - changelog
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - labels-from-page
  - null-tolerance
  - semantic-elements
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/navigation/UpNavigationIcon.kt:UpNavigationIcon
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/navigation/NavigationRailItem.kt:NavigationRailItem
  - ant-design/ant-design#components/color-picker/components/ColorAlphaInput.tsx:ColorAlphaInput
  - ant-design/ant-design#components/color-picker/components/ColorHexInput.tsx:ColorHexInput
  - ant-design/ant-design#components/transfer/search.tsx:Transfer.Search
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 0e80e14a349f
---

# ColorClear

[← all components](../../README.md) · 64.9 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ColorClear
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ColorClear"]{0.786, 1.000, 0.643, 0.143, 0.000, 0.786, 1.000, 1.000, 0.200, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 7 of 9 | 79%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 6 | 64%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 79% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 20%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, value, onChange, className, style, disabled. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put the attributes the page passes on the element that carries the component's role, or accept aria-label, aria-labelledby and aria-describedby as inputs and set them there. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing optional inputs | Resilience & Error Handling | 20% | Every optional input can be left out without breaking the component. | Add defensive access for the 4 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div  name "Clear color"  ·  onKeyDown  ·  role="button"  ·  aria-label="Clear color"  ·  aria-disabled="(dynamic)"
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title ColorClear
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ColorClear: [0.93, 0.50] radius: 8, color: #1a7f37
    UpNavigationIcon: [0.82, 0.74]
    NavigationRailItem: [0.78, 0.90]
    ColorAlphaInput +1 tied: [0.78, 0.43]
    Transfer.Search: [0.71, 0.58]
    AddButton: [0.42, 0.48]
    CopyCodeButton: [0.38, 0.44]
    ColorSteppers: [0.18, 0.43]
    TextFieldIconButton: [0.08, 0.73]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.34 | 1 | [UpNavigationIcon](../leboncoin-spark-android/spark-upnavigationicon.md) |
| 0.34 | 1 | [NavigationRailItem](../leboncoin-spark-android/spark-navigationrailitem.md) |
| 0.34 | 2 | [ColorAlphaInput](antd-coloralphainput.md), [ColorHexInput](antd-colorhexinput.md) |
| 0.34 | 1 | [Transfer.Search](antd-transfer-search.md) |
| 0.35 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.35 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.36 | 1 | [ColorSteppers](antd-colorsteppers.md) |
| 0.37 | 1 | [TextFieldIconButton](../leboncoin-spark-android/spark-textfieldiconbutton.md) |
| 0.37 | 1 | [SparkNavigationRailItem](../leboncoin-spark-android/spark-sparknavigationrailitem.md) |
| 0.37 | 1 | [Button · playground-react](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.37 | 2 | [RadioButton](../leboncoin-spark-android/spark-radiobutton.md), [Standalone · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) |
| 0.37 | 1 | [ConfiguredChip](../leboncoin-spark-android/spark-catalog-configuredchip.md) |
| 0.37 | 1 | [ProgressTrackerUIControl](../leboncoin-spark-ios/spark-progresstrackeruicontrol.md) |
| 0.37 | 1 | [Tab](../leboncoin-spark-android/spark-tab.md) |
| 0.38 | 2 | [Checkbox](../leboncoin-spark-android/spark-checkbox.md), [Standalone · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.38 | 1 | [IconButton](../leboncoin-spark-android/spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |
| 0.38 | 1 | [SwitchLabelled](../leboncoin-spark-android/spark-switchlabelled.md) |
| 0.38 | 1 | [CollapsibleTrigger](../radix-ui-primitives/radix-ui-react-collapsible-collapsibletrigger.md) |
| 0.38 | 1 | [Button · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) |
| 0.39 | 1 | [SparkUICard](../leboncoin-spark-ios/spark-sparkuicard.md) |
| 0.39 | 1 | [SparkSelectTrailingIcon](../leboncoin-spark-android/spark-sparkselecttrailingicon.md) |
| 0.39 | 1 | [RepeatableIconButton](../leboncoin-spark-android/spark-repeatableiconbutton.md) |
| 0.39 | 1 | [NavigationDrawerItem](../leboncoin-spark-android/spark-navigationdraweritem.md) |
| 0.39 | 1 | [ConfigedCheckbox](../leboncoin-spark-android/spark-catalog-configedcheckbox.md) |
| 0.39 | 1 | [ConfiguredRadioButton](../leboncoin-spark-android/spark-catalog-configuredradiobutton.md) |
| 0.40 | 2 | [FilledIconButton](../leboncoin-spark-android/spark-fillediconbutton.md), [FilledTonalIconButton](../leboncoin-spark-android/spark-filledtonaliconbutton.md) |
| 0.40 | 1 | [SparkSwitch](../leboncoin-spark-android/spark-sparkswitch.md) |
| 0.40 | 1 | [Toggle](../radix-ui-primitives/radix-ui-react-toggle-toggle.md) |
| 0.40 | 1 | [ProgressTrackerAccessibilityUIControl](../leboncoin-spark-ios/spark-progresstrackeraccessibilityuicontrol.md) |
| 0.40 | 1 | [SparkRadioButton](../leboncoin-spark-android/spark-sparkradiobutton.md) |
| 0.40 | 1 | [OutlinedIconButton](../leboncoin-spark-android/spark-outlinediconbutton.md) |
| 0.40 | 1 | [Button · antd](antd-button.md) |
| 0.40 | 1 | [Steps](antd-components-steps-index-steps.md) |
| 0.40 | 1 | [Carousel.PageIndicator](../leboncoin-spark-web/spark-ui-components-carousel-pageindicator.md) |
| 0.40 | 2 | [ColorHsbInput](antd-colorhsbinput.md), [ColorRgbInput](antd-colorrgbinput.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/color-picker/components/ColorClear.tsx`
- Read on 2026-12-02
- Fingerprint `0e80e14a349f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
