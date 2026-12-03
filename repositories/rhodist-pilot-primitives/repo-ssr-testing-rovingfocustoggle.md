---
component: rhodist-pilot/primitives#apps/ssr-testing/app/roving-focus-group/roving-focus.client.tsx:RovingFocusToggle
name: RovingFocusToggle
repository: rhodist-pilot/primitives
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 42.42
dimensions:
  accessibility: 0.8125
  api-design: 0.5833
  code-quality: 0.9167
  composition: 0.375
  dependencies: 0.5
  documentation: 0
  i18n: 0
  performance: 0.8571
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 0.1778
  versioning: null
findings: 21
failing:
  - border-tokens
  - changelog
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - element-access
  - import-hygiene
  - input-defaults
  - input-documentation
  - labels-from-page
  - no-known-vulnerabilities
  - null-tolerance
  - spacing-tokens
  - state-coverage
  - style-overrides
  - test-existence
  - theme-compatibility
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - rhodist-pilot/primitives#apps/ssr-testing/app/roving-focus-group/roving-focus.client.tsx:Button
  - leboncoin/spark-ios#Modules/Components/Slider/Sources/Core/Deprecated/Handle/View/SliderHandleUIControlDeprecated.swift:SliderHandleUIControlDeprecated
  - leboncoin/spark-ios#Modules/Components/ProgressTracker/Sources/Core/View/UIKit/ProgressTrackerAccessibilityUIControl.swift:ProgressTrackerAccessibilityUIControl
  - tailwindlabs/headlessui#playgrounds/react/components/button.tsx:Button
  - huntabyte/bits-ui#docs/src/lib/components/copy-code-button.svelte:CopyCodeButton
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 3ffbd7efd3c5
---

# RovingFocusToggle

[← all components](../../README.md) · 42.4 · react · rhodist-pilot/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title RovingFocusToggle
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["RovingFocusToggle"]{0.813, 0.178, 0.583, 0.000, 0.000, 0.857, 0.917, 0.500, 0.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 5 | 81% |
| Design Token Compliance | 0.12 | 60% | 1 of 4 | 18%, below threshold |
| API Design | 0.10 | 70% | 2 of 5 | 58%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 1 | 86% |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: defaultValue. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put what the page passes — its attributes on the web, the modifier in Jetpack Compose — on the element that carries the component's role, or accept a label and a description as inputs and set them there. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 1 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
button  name "Toggle to"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **button** — Text written directly into the component, not through translation.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Page](repo-ssr-testing-apps-ssr-testing-app-roving-focus-group-page-page.md) | 40.7 |

## How it compares

```mermaid
quadrantChart
    title RovingFocusToggle
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RovingFocusToggle: [0.93, 0.50] radius: 8, color: #1a7f37
    Button · repo/ssr-testing: [0.82, 0.54]
    SliderHandleUIControlDeprecated: [0.53, 0.76]
    ProgressTrackerAccessibilityUIControl: [0.47, 0.86]
    Button · playground-react: [0.21, 0.63]
    CopyCodeButton: [0.20, 0.72]
    AddButton: [0.18, 0.72]
    ButtonGroup: [0.15, 0.45]
    Button · fixture/feature-react-composition: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [Button · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-roving-focus-group-roving-focus-client-button.md) |
| 0.29 | 1 | [SliderHandleUIControlDeprecated](../leboncoin-spark-ios/spark-sliderhandleuicontroldeprecated.md) |
| 0.29 | 1 | [ProgressTrackerAccessibilityUIControl](../leboncoin-spark-ios/spark-progresstrackeraccessibilityuicontrol.md) |
| 0.31 | 1 | [Button · playground-react](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.31 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.31 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.31 | 1 | [ButtonGroup](repo-ssr-testing-buttongroup.md) |
| 0.31 | 1 | [Button · @fixture/feature-react-composition](../acme-design-system/fixture-feature-react-composition-button.md) |
| 0.32 | 2 | [LinkButton · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-client-linkbutton.md), [LinkButton · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-slot-server-linkbutton.md) |
| 0.32 | 1 | [Button · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) |
| 0.33 | 1 | [AppIcon](../leboncoin-spark-android/spark-catalog-appicon.md) |
| 0.33 | 1 | [Page](repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |
| 0.33 | 1 | [ButtonMainUIView](../leboncoin-spark-ios/spark-buttonmainuiview.md) |
| 0.33 | 1 | [RovingFocusProvider](repo-ssr-testing-rovingfocusprovider.md) |
| 0.33 | 1 | [CheckboxUIView](../leboncoin-spark-ios/spark-checkboxuiview.md) |
| 0.33 | 1 | [CollapsibleReplacementTest](../sveltejs-kit/tests-collapsiblereplacementtest.md) |
| 0.34 | 1 | [Button · playground-vue](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.34 | 1 | [IconButtonBellShakeScenario](../leboncoin-spark-android/spark-catalog-iconbuttonbellshakescenario.md) |
| 0.34 | 1 | [TabItemViewDeprecated](../leboncoin-spark-ios/sparkcomponenttab-tabitemviewdeprecated.md) |
| 0.34 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.34 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.34 | 1 | [TextFieldClearButton](../leboncoin-spark-ios/sparkcomponenttextinput-textfieldclearbutton.md) |
| 0.35 | 5 | [CustomItemsDropdown · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-examples-samples-text-dropdownexamples-5b36760d-customitemsdropdown.md), [CustomItemsDropdown · spark-catalog](../leboncoin-spark-android/spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-customitemsdropdown.md), [MultiSelectDropdown · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-examples-samples-text-dropdownexamples-5b36760d-multiselectdropdown.md), [SingleSelectDropdown · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-examples-samples-text-dropdownexamples-5b36760d-singleselectdropdown.md), [SingleSelectDropdown · spark-catalog](../leboncoin-spark-android/spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-singleselectdropdown.md) |
| 0.35 | 2 | [DialogClose](../radix-ui-primitives/radix-ui-react-dialog-dialogclose.md), [PopoverClose](../radix-ui-primitives/radix-ui-react-popover-popoverclose.md) |
| 0.35 | 1 | [ExternalOverlayTrigger](repo-storybook-externaloverlaytrigger.md) |
| 0.35 | 5 | [IconsTabsSample](../leboncoin-spark-android/spark-catalog-iconstabssample.md), [MultiSelectDropdown · spark-catalog](../leboncoin-spark-android/spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-multiselectdropdown.md), [ScrollableTabsSample](../leboncoin-spark-android/spark-catalog-scrollabletabssample.md), [TabSimpleSample](../leboncoin-spark-android/spark-catalog-tabsimplesample.md), [TabWithBadgeSample](../leboncoin-spark-android/spark-catalog-tabwithbadgesample.md) |
| 0.35 | 1 | [SparkUICard](../leboncoin-spark-ios/spark-sparkuicard.md) |
| 0.35 | 1 | [ProgressTrackerUIControl](../leboncoin-spark-ios/spark-progresstrackeruicontrol.md) |
| 0.35 | 1 | [Example](../leboncoin-spark-android/spark-catalog-example.md) |
| 0.36 | 1 | [TooltipTriggerTeardownTest](../sveltejs-kit/tests-tooltiptriggerteardowntest.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `apps/ssr-testing/app/roving-focus-group/roving-focus.client.tsx`
- Read on 2026-12-02
- Fingerprint `3ffbd7efd3c5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
