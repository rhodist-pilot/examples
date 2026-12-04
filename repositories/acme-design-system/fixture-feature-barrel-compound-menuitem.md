---
component: acme/design-system#feature-barrel-compound/src/Menu/MenuItem.tsx:MenuItem
name: MenuItem
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 1.0.0
score: 71.09
dimensions:
  accessibility: 0.8333
  api-design: 0.5
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.5
  i18n: 1
  performance: 1
  resilience: 0.6667
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - input-documentation
  - labels-from-page
  - required-input-defaults
  - style-overrides
  - test-existence
  - typed-inputs
  - usage-examples
similar:
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/menu/menu.ts:MenuItem
  - leboncoin/spark-web#packages/components/src/scrolling-list/ScrollingListSkipButton.tsx:ScrollingList.SkipButton
  - ant-design/ant-design#components/modal/components/NormalCancelBtn.tsx:NormalCancelBtn
  - ant-design/ant-design#components/modal/components/NormalOkBtn.tsx:NormalOkBtn
  - acme/design-system#feature-barrel-compound/src/Menu/MenuTrigger.tsx:MenuTrigger
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: ecd3b7084a8f
---

# MenuItem

[← all components](../../README.md) · 71.1 · react · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title MenuItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["MenuItem"]{0.833, 1.000, 0.500, 0.500, 0.000, 1.000, 1.000, 1.000, 1.000, 0.667, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 | 83% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 50%, below threshold |
| Documentation | 0.10 | 70% | 4 of 7 | 50%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 67% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: disabled, onSelect, children. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there; in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'onSelect', 'children', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: disabled, onSelect, children. |
| Usage examples | Documentation | 67% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 2 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
li           text from prop  ·  role="menuitem"  ·  aria-disabled="(dynamic)"
└─ children  text from prop  ·  slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **li** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title MenuItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    MenuItem · fixture/feature-barrel-compound: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuItem · headlessui/vue: [0.82, 0.80]
    ScrollingList.SkipButton: [0.64, 0.60]
    NormalCancelBtn +1 tied: [0.38, 0.11]
    MenuTrigger: [0.34, 0.48]
    ScrollingList.NextButton +1 tied: [0.20, 0.46]
    FileUpload.ItemDeleteTrigger +1 tied: [0.10, 0.68]
    PickerButton: [0.09, 0.46]
    PanelPresets: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.31 | 1 | [MenuItem · @headlessui/vue](../tailwindlabs-headlessui/headlessui-vue-menuitem.md) |
| 0.32 | 1 | [ScrollingList.SkipButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-skipbutton.md) |
| 0.33 | 2 | [NormalCancelBtn](../ant-design-ant-design/antd-normalcancelbtn.md), [NormalOkBtn](../ant-design-ant-design/antd-normalokbtn.md) |
| 0.34 | 1 | [MenuTrigger](fixture-feature-barrel-compound-menutrigger.md) |
| 0.34 | 2 | [ScrollingList.NextButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-nextbutton.md), [ScrollingList.PrevButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-prevbutton.md) |
| 0.35 | 2 | [FileUpload.ItemDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.35 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.35 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.35 | 1 | [IconButtonBellShakeScenario](../leboncoin-spark-android/spark-catalog-iconbuttonbellshakescenario.md) |
| 0.35 | 3 | [IdProvider](../tailwindlabs-headlessui/headlessui-react-idprovider.md), [PopoverProvider](../leboncoin-spark-web/spark-ui-components-popoverprovider.md), [PrimitiveNode](../rhodist-pilot-primitives/repo-ssr-testing-primitivenode.md) |
| 0.35 | 1 | [MainTreeProvider](../tailwindlabs-headlessui/headlessui-react-maintreeprovider.md) |
| 0.35 | 8 | [Combobox.LeadingIcon](../leboncoin-spark-web/spark-ui-components-combobox-leadingicon.md), [ComboboxGroupProvider](../leboncoin-spark-web/spark-ui-components-comboboxgroupprovider.md), [Dropdown.LeadingIcon](../leboncoin-spark-web/spark-ui-components-dropdown-leadingicon.md), [DropdownGroupProvider](../leboncoin-spark-web/spark-ui-components-dropdowngroupprovider.md), [Select.LeadingIcon](../leboncoin-spark-web/spark-ui-components-select-leadingicon.md), [SelectGroupProvider](../leboncoin-spark-web/spark-ui-components-selectgroupprovider.md) and 2 more |
| 0.35 | 1 | [NMenuOption](../tusen-ai-naive-ui/naive-ui-nmenuoption.md) |
| 0.35 | 2 | [Table.BulkBarClearButton](../leboncoin-spark-web/spark-ui-components-table-bulkbarclearbutton.md), [Table.BulkBarSelectAllButton](../leboncoin-spark-web/spark-ui-components-table-bulkbarselectallbutton.md) |
| 0.35 | 1 | [ExternalOverlayTrigger](../rhodist-pilot-primitives/repo-storybook-externaloverlaytrigger.md) |
| 0.36 | 1 | [Providers](../rhodist-pilot-primitives/repo-ssr-testing-providers.md) |
| 0.36 | 1 | [TextArea](../ant-design-x/ant-design-x-textarea.md) |
| 0.36 | 1 | [AjaxUploader](../react-component-upload/rc-component-upload-ajaxuploader.md) |
| 0.36 | 1 | [Anchor.Link](../ant-design-ant-design/antd-anchor-link.md) |
| 0.36 | 1 | [Button](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.36 | 1 | [Select.Items](../leboncoin-spark-web/spark-ui-components-select-items.md) |
| 0.36 | 1 | [SteppedSlider](../leboncoin-spark-ios/spark-steppedslider.md) |
| 0.36 | 1 | [AvatarDemo](../huntabyte-bits-ui/docs-avatardemo.md) |
| 0.36 | 1 | [SliderHandleUIControlDeprecated](../leboncoin-spark-ios/spark-sliderhandleuicontroldeprecated.md) |
| 0.36 | 1 | [SelectDemoCustomAnchor](../huntabyte-bits-ui/docs-selectdemocustomanchor.md) |
| 0.36 | 1 | [Transform](../react-component-color-picker/rc-component-color-picker-transform.md) |
| 0.36 | 1 | [ClearPressResponder](../adobe-react-spectrum/react-aria-interactions-clearpressresponder.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `feature-barrel-compound/src/Menu/MenuItem.tsx`
- Read on 2026-12-04
- Fingerprint `ecd3b7084a8f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
