---
component: react-component/tabs#es/TabNavList/AddButton.js:AddButton
name: AddButton
repository: react-component/tabs
origin: installed
owner: yiminghe@gmail.com
ownerSource: manifest
version: 2.0.0
score: 62.27
dimensions:
  accessibility: 1
  api-design: 0.5
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.2143
  i18n: 0
  performance: 0.4524
  resilience: 0.25
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-documentation
  - required-input-defaults
  - test-existence
  - translatable-text
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - tailwindlabs/headlessui#playgrounds/react/components/button.tsx:Button
  - huntabyte/bits-ui#docs/src/lib/components/copy-code-button.svelte:CopyCodeButton
  - leboncoin/spark-ios#Modules/Components/ProgressTracker/Sources/Core/View/UIKit/ProgressTrackerAccessibilityUIControl.swift:ProgressTrackerAccessibilityUIControl
  - huntabyte/bits-ui#docs/src/lib/components/ui/button/button.svelte:Button
  - tailwindlabs/headlessui#playgrounds/vue/src/components/Button.vue:Button
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 0ceceb44ba43
---

# AddButton

[← all components](../../README.md) · 62.3 · react · react-component/tabs

**Author:** <yiminghe@gmail.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title AddButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["AddButton"]{1.000, 1.000, 0.500, 0.214, 0.000, 0.452, 1.000, 1.000, 0.000, 0.250, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 3 | 50%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 0 of 2 | 45%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 25%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, editable, locale, style. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, editable, locale, style. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Missing required inputs | Resilience & Error Handling | 25% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'prefixCls', 'editable', 'style', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
button  text from computed  ·  aria-label="(dynamic)"
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [TabNavList](rc-component-tabs-tabnavlist.md) | 60.5 |

## How it compares

```mermaid
quadrantChart
    title AddButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    AddButton: [0.93, 0.50] radius: 8, color: #1a7f37
    Button · playground-react: [0.82, 0.36]
    CopyCodeButton: [0.65, 0.51]
    ProgressTrackerAccessibilityUIControl: [0.47, 0.72]
    Button · docs: [0.42, 0.55]
    Button · playground-vue: [0.23, 0.54]
    ProgressTrackerUIControl: [0.16, 0.90]
    DialogClose +1 tied: [0.14, 0.66]
    NzModalClose: [0.08, 0.83]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.11 | 1 | [Button · playground-react](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.14 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.17 | 1 | [ProgressTrackerAccessibilityUIControl](../leboncoin-spark-ios/spark-progresstrackeraccessibilityuicontrol.md) |
| 0.18 | 1 | [Button · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) |
| 0.21 | 1 | [Button · playground-vue](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.22 | 1 | [ProgressTrackerUIControl](../leboncoin-spark-ios/spark-progresstrackeruicontrol.md) |
| 0.22 | 2 | [DialogClose](../radix-ui-primitives/radix-ui-react-dialog-dialogclose.md), [PopoverClose](../radix-ui-primitives/radix-ui-react-popover-popoverclose.md) |
| 0.23 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.24 | 1 | [SliderHandleUIControlDeprecated](../leboncoin-spark-ios/spark-sliderhandleuicontroldeprecated.md) |
| 0.24 | 1 | [Toggle](../radix-ui-primitives/radix-ui-react-toggle-toggle.md) |
| 0.24 | 1 | [SparkUICard](../leboncoin-spark-ios/spark-sparkuicard.md) |
| 0.25 | 1 | [UpNavigationIcon](../leboncoin-spark-android/spark-upnavigationicon.md) |
| 0.25 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |
| 0.25 | 1 | [CollapsibleTrigger](../radix-ui-primitives/radix-ui-react-collapsible-collapsibletrigger.md) |
| 0.25 | 1 | [Combobox.ClearButton](../leboncoin-spark-web/spark-ui-components-combobox-clearbutton.md) |
| 0.26 | 1 | [InputGroup.ClearButton](../leboncoin-spark-web/spark-ui-components-inputgroup-clearbutton.md) |
| 0.26 | 1 | [CollapsibleReplacementTest](../sveltejs-kit/tests-collapsiblereplacementtest.md) |
| 0.26 | 2 | [DialogTrigger](../radix-ui-primitives/radix-ui-react-dialog-dialogtrigger.md), [PopoverTrigger](../radix-ui-primitives/radix-ui-react-popover-popovertrigger.md) |
| 0.26 | 1 | [IconButtonBellShakeScenario](../leboncoin-spark-android/spark-catalog-iconbuttonbellshakescenario.md) |
| 0.26 | 1 | [Input](../tailwindlabs-headlessui/playground-react-input.md) |
| 0.26 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.27 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.27 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.27 | 1 | [ButtonMainUIView](../leboncoin-spark-ios/spark-buttonmainuiview.md) |
| 0.27 | 1 | [PasswordToggleFieldToggle](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefieldtoggle.md) |
| 0.28 | 1 | [TabItemViewDeprecated](../leboncoin-spark-ios/sparkcomponenttab-tabitemviewdeprecated.md) |
| 0.28 | 1 | [ExternalOverlayTrigger](../rhodist-pilot-primitives/repo-storybook-externaloverlaytrigger.md) |
| 0.28 | 1 | [Spacer](../leboncoin-spark-android/spark-core-spacer.md) |
| 0.28 | 1 | [CheckboxUIView](../leboncoin-spark-ios/spark-checkboxuiview.md) |
| 0.28 | 1 | [CloseButton](../tailwindlabs-headlessui/headlessui-react-closebutton.md) |
| 0.28 | 1 | [OneTimePasswordFieldHiddenInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.28 | 1 | [Button · antd](../ant-design-ant-design/antd-button.md) |
| 0.29 | 1 | [DialogShadowRootTest](../sveltejs-kit/tests-dialogshadowroottest.md) |
| 0.29 | 1 | [TooltipTriggerTeardownTest](../sveltejs-kit/tests-tooltiptriggerteardowntest.md) |
| 0.29 | 1 | [Carousel.PageIndicator](../leboncoin-spark-web/spark-ui-components-carousel-pageindicator.md) |
| 0.29 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.29 | 1 | [CarouselArrow](../tusen-ai-naive-ui/naive-ui-carouselarrow.md) |
| 0.29 | 1 | [TextFieldAddonsUIView](../leboncoin-spark-ios/spark-textfieldaddonsuiview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/TabNavList/AddButton.js`
- Read on 2026-12-02
- Fingerprint `0ceceb44ba43`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
