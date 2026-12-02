---
component: leboncoin/spark-ios#Modules/Components/Avatar/Sources/Core/View/Public/User/SparkUserAvatar.swift:SparkUserAvatar
name: SparkUserAvatar
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 67.84
dimensions:
  accessibility: 0.5
  api-design: 0.5
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.7857
  i18n: 0
  performance: 1
  resilience: 0
  security: 1
  testing: 0.4462
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - accessibility-tests
  - edge-case-coverage
  - element-access
  - input-defaults
  - input-naming
  - interaction-tests
  - keyboard-operability
  - null-tolerance
  - style-overrides
  - text-overflow-handling
  - translatable-text
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Avatar/Sources/Core/View/Public/Company/SparkCompanyAvatar.swift:SparkCompanyAvatar
  - ant-design/ant-design#components/modal/components/NormalCancelBtn.tsx:NormalCancelBtn
  - ant-design/ant-design#components/modal/components/NormalOkBtn.tsx:NormalOkBtn
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/menu/DropdownMenu.kt:SectionHeadline
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/close-button/close-button.tsx:CloseButton
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 83e131a4d221
---

# SparkUserAvatar

[← all components](../../README.md) · 67.8 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkUserAvatar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkUserAvatar"]{0.500, 1.000, 0.500, 0.786, 0.446, 1.000, 1.000, 1.000, 0.000, 0.000, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 2 · 1 could not be checked | 50%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 5 | 50%, below threshold |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 2 of 5 | 45%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: action (event), cornerView (slot), image (slot). |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |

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
Avatar
└─ Text  text from computed
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **Avatar** — Interactive, with no accessible name.
- (!) **Avatar** — Responds to pointer input but not to the keyboard.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Avatar | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title SparkUserAvatar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkUserAvatar: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkCompanyAvatar: [0.82, 0.49]
    NormalCancelBtn +1 tied: [0.25, 0.25]
    SectionHeadline: [0.19, 0.76]
    CloseButton: [0.11, 0.38]
    TextFieldAddon: [0.10, 0.90]
    SparkTenantTheme: [0.10, 0.32]
    EmphasizeDim1 +7 tied: [0.10, 0.43]
    FloatingLayerContentStatic: [0.08, 0.49]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.20 | 1 | [SparkCompanyAvatar](sparkcomponentavatar-sparkcompanyavatar.md) |
| 0.33 | 2 | [NormalCancelBtn](../ant-design-ant-design/antd-normalcancelbtn.md), [NormalOkBtn](../ant-design-ant-design/antd-normalokbtn.md) |
| 0.34 | 1 | [SectionHeadline](../leboncoin-spark-android/spark-sectionheadline.md) |
| 0.36 | 1 | [CloseButton](../tailwindlabs-headlessui/headlessui-react-closebutton.md) |
| 0.36 | 1 | [TextFieldAddon](sparkcomponenttextinput-textfieldaddon.md) |
| 0.36 | 1 | [SparkTenantTheme](../leboncoin-spark-android/spark-catalog-sparktenanttheme.md) |
| 0.36 | 8 | [EmphasizeDim1](../leboncoin-spark-android/spark-core-emphasizedim1.md), [EmphasizeDim2](../leboncoin-spark-android/spark-core-emphasizedim2.md), [EmphasizeDim3](../leboncoin-spark-android/spark-core-emphasizedim3.md), [EmphasizeDim4](../leboncoin-spark-android/spark-core-emphasizedim4.md), [EmphasizeDim5](../leboncoin-spark-android/spark-core-emphasizedim5.md), [EmphasizeDisable](../leboncoin-spark-android/spark-core-emphasizedisable.md) and 2 more |
| 0.36 | 1 | [FloatingLayerContentStatic](../huntabyte-bits-ui/bits-ui-floatinglayercontentstatic.md) |
| 0.36 | 1 | [PortalConsumer](../huntabyte-bits-ui/bits-ui-portalconsumer.md) |
| 0.37 | 1 | [FloatingLayer](../huntabyte-bits-ui/bits-ui-floatinglayer.md) |
| 0.37 | 2 | [Table.BulkBarClearButton](../leboncoin-spark-web/spark-ui-components-table-bulkbarclearbutton.md), [Table.BulkBarSelectAllButton](../leboncoin-spark-web/spark-ui-components-table-bulkbarselectallbutton.md) |
| 0.37 | 1 | [IconButtonBellShakeScenario](../leboncoin-spark-android/spark-catalog-iconbuttonbellshakescenario.md) |
| 0.37 | 1 | [TextEditorUIView](spark-texteditoruiview.md) |
| 0.37 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.37 | 1 | [TextFieldUIView](spark-textfielduiview.md) |
| 0.37 | 1 | [Menu.SubMenu](../ant-design-ant-design/antd-menu-submenu.md) |
| 0.37 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.37 | 1 | [SparkTabItem](sparkcomponenttab-sparktabitem.md) |
| 0.37 | 1 | [Menu.Item](../ant-design-ant-design/antd-menu-item.md) |
| 0.37 | 1 | [OneTimePasswordFieldHiddenInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.37 | 2 | [PermanentNavigationDrawer](../leboncoin-spark-android/spark-permanentnavigationdrawer.md), [SparkPermanentNavigationDrawer](../leboncoin-spark-android/spark-sparkpermanentnavigationdrawer.md) |
| 0.37 | 1 | [NavigationRail](../leboncoin-spark-android/spark-navigationrail.md) |
| 0.37 | 1 | [BadgedBox](../leboncoin-spark-android/spark-badgedbox.md) |
| 0.37 | 1 | [FormItemInput](../ant-design-ant-design/antd-formiteminput.md) |
| 0.37 | 1 | [FormItemLabel](../ant-design-ant-design/antd-formitemlabel.md) |
| 0.37 | 1 | [ProgressTracker.StepLabel](../leboncoin-spark-web/spark-ui-components-progresstracker-steplabel.md) |
| 0.37 | 1 | [SparkSegmentedControlItem](sparkcomponentsegmentedcontrol-sparksegmentedcontrolitem.md) |
| 0.38 | 1 | [Decoration](../leboncoin-spark-android/spark-decoration.md) |
| 0.38 | 1 | [IconButtonView](sparkcomponentbutton-iconbuttonview.md) |
| 0.38 | 1 | [Input.Password](../ant-design-ant-design/antd-input-password.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Avatar/Sources/Core/View/Public/User/SparkUserAvatar.swift`
- Read on 2026-12-02
- Fingerprint `83e131a4d221`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
