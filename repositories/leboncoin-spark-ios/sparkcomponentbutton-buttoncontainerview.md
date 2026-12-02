---
component: leboncoin/spark-ios#Modules/Components/Button/Sources/Core/View/Deprecated/SwiftUI/Internal/ButtonContainerView.swift:ButtonContainerView
name: ButtonContainerView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 64.45
dimensions:
  accessibility: 0.75
  api-design: 0.5
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.4
  i18n: null
  performance: 1
  resilience: null
  security: 1
  testing: 0.4154
  token-compliance: 0.2222
  versioning: 1
findings: 10
failing:
  - accessibility-tests
  - button-name
  - color-tokens
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - interaction-tests
  - spacing-tokens
  - usage-examples
similar:
  - radix-ui/primitives#packages/react/collapsible/src/collapsible.tsx:CollapsibleTrigger
  - leboncoin/spark-ios#Modules/Components/Tab/Sources/Core/View/Deprecated/SwiftUI/TabItemViewDeprecated.swift:TabItemViewDeprecated
  - huntabyte/bits-ui#docs/src/lib/components/copy-code-button.svelte:CopyCodeButton
  - radix-ui/primitives#packages/react/checkbox/src/checkbox.tsx:CheckboxBubbleInput
  - radix-ui/primitives#packages/react/radio-group/src/radio.tsx:RadioBubbleInput
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: be0df4ef3413
---

# ButtonContainerView

[← all components](../../README.md) · 64.5 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ButtonContainerView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["ButtonContainerView"]{0.750, 0.222, 0.500, 0.400, 0.415, 1.000, 1.000, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 5 · 1 could not be checked | 75%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 3 | 22%, below threshold |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 3 of 5 | 40%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 42%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Button names | Accessibility | 0% | Every button has a name assistive technology can announce. | Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Button   disabled="(dynamic)"  ·  accessibilityIdentifier="(dynamic)"  ·  trait.isButton="true"  ·  1 styles
└─ self  2 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **Button** — Interactive, with no accessible name.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ButtonView](sparkcomponentbutton-buttonview.md) | 66.7 |
| [IconButtonView](sparkcomponentbutton-iconbuttonview.md) | 66.7 |

## How it compares

```mermaid
quadrantChart
    title ButtonContainerView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ButtonContainerView: [0.93, 0.50] radius: 8, color: #1a7f37
    CollapsibleTrigger: [0.82, 0.90]
    TabItemViewDeprecated: [0.76, 0.70]
    CopyCodeButton: [0.27, 0.39]
    CheckboxBubbleInput +2 tied: [0.24, 0.45]
    TextFieldClearButton: [0.20, 0.48]
    AddButton: [0.17, 0.48]
    DialogTrigger +1 tied: [0.13, 0.88]
    DialogClose +1 tied: [0.08, 0.85]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [CollapsibleTrigger](../radix-ui-primitives/radix-ui-react-collapsible-collapsibletrigger.md) |
| 0.28 | 1 | [TabItemViewDeprecated](sparkcomponenttab-tabitemviewdeprecated.md) |
| 0.31 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.31 | 3 | [CheckboxBubbleInput](../radix-ui-primitives/radix-ui-react-checkbox-checkboxbubbleinput.md), [RadioBubbleInput](../radix-ui-primitives/radix-ui-react-radio-group-radiobubbleinput.md), [SwitchBubbleInput](../radix-ui-primitives/radix-ui-react-switch-switchbubbleinput.md) |
| 0.32 | 1 | [TextFieldClearButton](sparkcomponenttextinput-textfieldclearbutton.md) |
| 0.32 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.32 | 2 | [DialogTrigger](../radix-ui-primitives/radix-ui-react-dialog-dialogtrigger.md), [PopoverTrigger](../radix-ui-primitives/radix-ui-react-popover-popovertrigger.md) |
| 0.32 | 2 | [DialogClose](../radix-ui-primitives/radix-ui-react-dialog-dialogclose.md), [PopoverClose](../radix-ui-primitives/radix-ui-react-popover-popoverclose.md) |
| 0.33 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.33 | 1 | [PasswordToggleFieldToggle](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefieldtoggle.md) |
| 0.33 | 1 | [Button · playground-react](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.33 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |
| 0.34 | 1 | [RadioTrigger](../radix-ui-primitives/radix-ui-react-radio-group-radiotrigger.md) |
| 0.34 | 1 | [ProgressTrackerAccessibilityUIControl](spark-progresstrackeraccessibilityuicontrol.md) |
| 0.34 | 2 | [FileUpload.ItemDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.34 | 1 | [TextFieldAddonsUIView](spark-textfieldaddonsuiview.md) |
| 0.34 | 2 | [LinkButton · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-linkbutton.md), [LinkButton · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-linkbutton.md) |
| 0.34 | 1 | [MenuItem](../radix-ui-primitives/radix-ui-react-menu-menuitem.md) |
| 0.34 | 1 | [Button · @fixture/feature-react-composition](../acme-design-system/fixture-feature-react-composition-button.md) |
| 0.34 | 1 | [Button · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) |
| 0.34 | 1 | [ProgressTrackerUIControl](spark-progresstrackeruicontrol.md) |
| 0.35 | 1 | [CloseButton](../tailwindlabs-headlessui/headlessui-react-closebutton.md) |
| 0.35 | 1 | [Button · antd](../ant-design-ant-design/antd-button.md) |
| 0.35 | 1 | [OneTimePasswordFieldHiddenInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.35 | 1 | [FormControl](../radix-ui-primitives/radix-ui-react-form-formcontrol.md) |
| 0.35 | 1 | [ButtonMainUIView](spark-buttonmainuiview.md) |
| 0.35 | 1 | [Button · playground-vue](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.35 | 1 | [SwitchTrigger](../radix-ui-primitives/radix-ui-react-switch-switchtrigger.md) |
| 0.35 | 2 | [ScrollingList.NextButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-nextbutton.md), [ScrollingList.PrevButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-prevbutton.md) |
| 0.35 | 1 | [Avatar](sparkcomponentavatar-avatar.md) |
| 0.35 | 1 | [TabUIView](spark-tabuiview.md) |
| 0.35 | 1 | [SliderHandleUIControlDeprecated](spark-sliderhandleuicontroldeprecated.md) |
| 0.36 | 1 | [SparkUICard](spark-sparkuicard.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Button/Sources/Core/View/Deprecated/SwiftUI/Internal/ButtonContainerView.swift`
- Read on 2026-12-02
- Fingerprint `be0df4ef3413`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
