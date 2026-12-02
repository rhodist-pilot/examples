---
component: leboncoin/spark-ios#Modules/Components/Button/Sources/Core/View/Deprecated/UIKit/Main/ButtonMainUIView.swift:ButtonMainUIView
name: ButtonMainUIView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 69.78
dimensions:
  accessibility: 0.7647
  api-design: 0.8333
  code-quality: 0.9875
  composition: 0.625
  dependencies: 1
  documentation: 0.7857
  i18n: 0
  performance: 1
  resilience: 1
  security: 1
  testing: 0.4154
  token-compliance: 0.176
  versioning: 1
findings: 11
failing:
  - accessibility-tests
  - boolean-input-hygiene
  - border-tokens
  - color-tokens
  - edge-case-coverage
  - image-name
  - interaction-tests
  - style-overrides
  - text-overflow-handling
  - theme-compatibility
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Slider/Sources/Core/Deprecated/Handle/View/SliderHandleUIControlDeprecated.swift:SliderHandleUIControlDeprecated
  - leboncoin/spark-ios#Modules/Components/ProgressTracker/Sources/Core/View/UIKit/ProgressTrackerAccessibilityUIControl.swift:ProgressTrackerAccessibilityUIControl
  - leboncoin/spark-ios#Modules/Components/TextInput/Sources/Core/TextField/Addons/View/UIKit/TextFieldAddonsUIView.swift:TextFieldAddonsUIView
  - leboncoin/spark-ios#Modules/Components/ProgressTracker/Sources/Core/View/UIKit/ProgressTrackerIndicatorUIControl.swift:ProgressTrackerIndicatorUIControl
  - react-component/tabs#es/TabNavList/AddButton.js:AddButton
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 6941ef4934fa
---

# ButtonMainUIView

[← all components](../../README.md) · 69.8 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ButtonMainUIView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["ButtonMainUIView"]{0.765, 0.176, 0.833, 0.786, 0.415, 1.000, 0.988, 1.000, 0.000, 1.000, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 5 · 1 could not be checked | 76%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 4 | 18%, below threshold |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 2 of 5 | 42%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 99% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Boolean inputs | API Design | 0% | Booleans that describe one choice between states are a single input listing the states. | Replace mutually exclusive boolean inputs with a single enum: isSelected / isHighlighted / isAnimated. |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Image names | Accessibility | 0% | Every image has a name assistive technology can announce. | Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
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
UIControl       accessibilityElement="true"  ·  2 styles, 2 hardcoded
└─ UIImageView  1 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **UIControl** — Responds to pointer input but not to the keyboard.
- (~) **UIControl** — 2 hardcoded style values that could come from design tokens.
- (~) **UIImageView** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ButtonUIView](spark-buttonuiview.md) | 69.8 |

## How it compares

```mermaid
quadrantChart
    title ButtonMainUIView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ButtonMainUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    SliderHandleUIControlDeprecated: [0.82, 0.42]
    ProgressTrackerAccessibilityUIControl: [0.60, 0.64]
    TextFieldAddonsUIView: [0.37, 0.57]
    ProgressTrackerIndicatorUIControl: [0.35, 0.40]
    AddButton: [0.20, 0.36]
    ProgressTrackerUIControl: [0.13, 0.90]
    Button · playground-vue: [0.12, 0.58]
    Button · playground-react: [0.08, 0.29]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [SliderHandleUIControlDeprecated](spark-sliderhandleuicontroldeprecated.md) |
| 0.24 | 1 | [ProgressTrackerAccessibilityUIControl](spark-progresstrackeraccessibilityuicontrol.md) |
| 0.26 | 1 | [TextFieldAddonsUIView](spark-textfieldaddonsuiview.md) |
| 0.26 | 1 | [ProgressTrackerIndicatorUIControl](spark-progresstrackerindicatoruicontrol.md) |
| 0.27 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.28 | 1 | [ProgressTrackerUIControl](spark-progresstrackeruicontrol.md) |
| 0.28 | 1 | [Button · playground-vue](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.28 | 1 | [Button · playground-react](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.29 | 1 | [Button · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) |
| 0.29 | 1 | [SparkUICard](spark-sparkuicard.md) |
| 0.29 | 1 | [TextFieldClearButton](sparkcomponenttextinput-textfieldclearbutton.md) |
| 0.29 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.29 | 1 | [Button · @fixture/feature-react-composition](../acme-design-system/fixture-feature-react-composition-button.md) |
| 0.30 | 1 | [CheckboxUIView](spark-checkboxuiview.md) |
| 0.31 | 1 | [TabItemViewDeprecated](sparkcomponenttab-tabitemviewdeprecated.md) |
| 0.31 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |
| 0.31 | 1 | [Toggle](../radix-ui-primitives/radix-ui-react-toggle-toggle.md) |
| 0.31 | 1 | [TabUIView](spark-tabuiview.md) |
| 0.31 | 1 | [TextLinkUIView](spark-textlinkuiview.md) |
| 0.32 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.32 | 1 | [ExternalOverlayTrigger](../rhodist-pilot-primitives/repo-storybook-externaloverlaytrigger.md) |
| 0.32 | 1 | [SparkUICheckbox](spark-sparkuicheckbox.md) |
| 0.33 | 1 | [SparkUIRadioButton](spark-sparkuiradiobutton.md) |
| 0.33 | 1 | [RovingFocusToggle](../rhodist-pilot-primitives/repo-ssr-testing-rovingfocustoggle.md) |
| 0.33 | 1 | [IconButton](../acme-design-system/acme-react-iconbutton.md) |
| 0.33 | 2 | [DialogClose](../radix-ui-primitives/radix-ui-react-dialog-dialogclose.md), [PopoverClose](../radix-ui-primitives/radix-ui-react-popover-popoverclose.md) |
| 0.33 | 1 | [InputGroup.ClearButton](../leboncoin-spark-web/spark-ui-components-inputgroup-clearbutton.md) |
| 0.33 | 1 | [MicroAnimationContentUIView](spark-microanimationcontentuiview.md) |
| 0.33 | 1 | [UpNavigationIcon](../leboncoin-spark-android/spark-upnavigationicon.md) |
| 0.33 | 1 | [CollapsibleReplacementTest](../sveltejs-kit/tests-collapsiblereplacementtest.md) |
| 0.33 | 1 | [TabSegmentUIControl](spark-tabsegmentuicontrol.md) |
| 0.33 | 1 | [SteppedSlider](spark-steppedslider.md) |
| 0.34 | 1 | [MenuTrigger](../acme-design-system/fixture-feature-barrel-compound-menutrigger.md) |
| 0.34 | 1 | [SparkUISwitch](spark-sparkuiswitch.md) |
| 0.34 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.34 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.34 | 1 | [Combobox.ClearButton](../leboncoin-spark-web/spark-ui-components-combobox-clearbutton.md) |
| 0.34 | 1 | [CheckboxControlUIView](spark-checkboxcontroluiview.md) |
| 0.34 | 1 | [IconButtonBellShakeScenario](../leboncoin-spark-android/spark-catalog-iconbuttonbellshakescenario.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Button/Sources/Core/View/Deprecated/UIKit/Main/ButtonMainUIView.swift`
- Read on 2026-12-02
- Fingerprint `6941ef4934fa`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
