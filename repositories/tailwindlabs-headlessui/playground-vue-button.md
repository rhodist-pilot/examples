---
component: tailwindlabs/headlessui#playgrounds/vue/src/components/Button.vue:Button
name: Button
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 64.8
dimensions:
  accessibility: 1
  api-design: 1
  code-quality: 1
  composition: 1
  dependencies: 0.432
  documentation: 0
  i18n: null
  performance: 0
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - no-known-vulnerabilities
  - small-dependency-tree
  - state-coverage
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/ui/button/button.svelte:Button
  - tailwindlabs/headlessui#playgrounds/react/components/button.tsx:Button
  - leboncoin/spark-ios#Modules/Components/ProgressTracker/Sources/Core/View/UIKit/ProgressTrackerAccessibilityUIControl.swift:ProgressTrackerAccessibilityUIControl
  - leboncoin/spark-ios#Modules/Components/Slider/Sources/Core/Deprecated/Handle/View/SliderHandleUIControlDeprecated.swift:SliderHandleUIControlDeprecated
  - huntabyte/bits-ui#docs/src/lib/components/copy-code-button.svelte:CopyCodeButton
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 7df4fe1b1d25
---

# Button

[← all components](../../README.md) · 64.8 · vue · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["Button"]{1.000, 1.000, 1.000, 0.000, 0.000, 0.000, 1.000, 0.432, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 0 of 1 | 0%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 1 could not be checked | 43%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 10 runtime dependencies against a threshold of 3. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: postcss 8.5.3 (high, GHSA-6g55-p6wh-862q, fixed in 8.5.12); postcss 8.5.3 (high, GHSA-r28c-9q8g-f849, fixed in 8.5.18); postcss 8.5.3 (moderate, GHSA-fxqj-rqcc-2cmp, fixed in 8.5.23); and 1 more. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Dependency tree size | Dependencies | 59% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 79 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
button
└─ slot  slot: default
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Dialog](playground-vue-dialog.md) | 50.4 |

## How it compares

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Button · playground-vue: [0.93, 0.50] radius: 8, color: #1a7f37
    Button · docs: [0.82, 0.51]
    Button · playground-react: [0.75, 0.25]
    ProgressTrackerAccessibilityUIControl: [0.74, 0.75]
    SliderHandleUIControlDeprecated: [0.56, 0.54]
    CopyCodeButton: [0.42, 0.45]
    AddButton: [0.31, 0.44]
    NzModalClose: [0.13, 0.90]
    ExternalOverlayTrigger: [0.08, 0.62]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.16 | 1 | [Button · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) |
| 0.17 | 1 | [Button · playground-react](playground-react-button.md) |
| 0.17 | 1 | [ProgressTrackerAccessibilityUIControl](../leboncoin-spark-ios/spark-progresstrackeraccessibilityuicontrol.md) |
| 0.18 | 1 | [SliderHandleUIControlDeprecated](../leboncoin-spark-ios/spark-sliderhandleuicontroldeprecated.md) |
| 0.20 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.21 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.22 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.23 | 1 | [ExternalOverlayTrigger](../rhodist-pilot-primitives/repo-storybook-externaloverlaytrigger.md) |
| 0.23 | 1 | [CheckboxUIView](../leboncoin-spark-ios/spark-checkboxuiview.md) |
| 0.23 | 2 | [DialogClose](../radix-ui-primitives/radix-ui-react-dialog-dialogclose.md), [PopoverClose](../radix-ui-primitives/radix-ui-react-popover-popoverclose.md) |
| 0.25 | 1 | [PasswordToggleFieldToggle](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefieldtoggle.md) |
| 0.25 | 1 | [ScrollingList.SkipButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-skipbutton.md) |
| 0.25 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.25 | 1 | [MicroAnimationContentUIView](../leboncoin-spark-ios/spark-microanimationcontentuiview.md) |
| 0.25 | 1 | [Combobox.ClearButton](../leboncoin-spark-web/spark-ui-components-combobox-clearbutton.md) |
| 0.26 | 1 | [MenuTrigger](../acme-design-system/fixture-feature-barrel-compound-menutrigger.md) |
| 0.26 | 1 | [InputGroup.ClearButton](../leboncoin-spark-web/spark-ui-components-inputgroup-clearbutton.md) |
| 0.26 | 1 | [SparkUIRadioButton](../leboncoin-spark-ios/spark-sparkuiradiobutton.md) |
| 0.26 | 1 | [Toggle](../radix-ui-primitives/radix-ui-react-toggle-toggle.md) |
| 0.26 | 1 | [ProgressTrackerUIControl](../leboncoin-spark-ios/spark-progresstrackeruicontrol.md) |
| 0.26 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |
| 0.26 | 1 | [CarouselArrow](../tusen-ai-naive-ui/naive-ui-carouselarrow.md) |
| 0.27 | 1 | [Carousel.PageIndicator](../leboncoin-spark-web/spark-ui-components-carousel-pageindicator.md) |
| 0.27 | 1 | [Button · @fixture/feature-react-composition](../acme-design-system/fixture-feature-react-composition-button.md) |
| 0.27 | 1 | [TextFieldAddonsUIView](../leboncoin-spark-ios/spark-textfieldaddonsuiview.md) |
| 0.27 | 1 | [CollapsibleTrigger](../radix-ui-primitives/radix-ui-react-collapsible-collapsibletrigger.md) |
| 0.28 | 1 | [ButtonMainUIView](../leboncoin-spark-ios/spark-buttonmainuiview.md) |
| 0.28 | 2 | [MenubarTrigger](../huntabyte-bits-ui/bits-ui-menubartrigger.md), [SelectTrigger](../huntabyte-bits-ui/bits-ui-selecttrigger.md) |
| 0.28 | 1 | [A](../huntabyte-bits-ui/docs-a.md) |
| 0.28 | 1 | [SparkUICheckbox](../leboncoin-spark-ios/spark-sparkuicheckbox.md) |
| 0.29 | 1 | [MobileLink](../huntabyte-bits-ui/docs-mobilelink.md) |
| 0.29 | 1 | [TooltipScrollContainerTest](../sveltejs-kit/tests-tooltipscrollcontainertest.md) |
| 0.29 | 1 | [SparkUICard](../leboncoin-spark-ios/spark-sparkuicard.md) |
| 0.29 | 1 | [TabItemViewDeprecated](../leboncoin-spark-ios/sparkcomponenttab-tabitemviewdeprecated.md) |
| 0.29 | 1 | [CollapsibleReplacementTest](../sveltejs-kit/tests-collapsiblereplacementtest.md) |
| 0.29 | 1 | [UpNavigationIcon](../leboncoin-spark-android/spark-upnavigationicon.md) |
| 0.29 | 1 | [Button · antd](../ant-design-ant-design/antd-button.md) |
| 0.29 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `playgrounds/vue/src/components/Button.vue`
- Read on 2026-12-02
- Fingerprint `7df4fe1b1d25`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
