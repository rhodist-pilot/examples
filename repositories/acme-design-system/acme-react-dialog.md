---
component: acme/design-system#src/Dialog/Dialog.tsx:Dialog
name: Dialog
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 2.4.0
score: 77.96
dimensions:
  accessibility: 0.5455
  api-design: 0.7143
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.5714
  i18n: 0.6667
  performance: 0.9995
  resilience: 1
  security: 1
  testing: 0.7692
  token-compliance: 0.88
  versioning: null
findings: 13
failing:
  - border-tokens
  - controlled-uncontrolled-support
  - edge-case-coverage
  - element-access
  - focus-management
  - keyboard-operability
  - state-coverage
  - style-overrides
  - text-overflow-handling
  - token-resolution-safety
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - acme/design-system#feature-react-composition/src/Dialog/Dialog.tsx:Dialog
  - acme/design-system#src/Tabs/Tabs.tsx:Tabs
  - acme/design-system#src/Tabs/Tabs.tsx:TabList
  - acme/design-system#src/Tabs/Tabs.tsx:TabPanel
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/dialog/ModalScaffold.kt:DialogScaffold
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 488285693ad8
---

# Dialog

[← all components](../../README.md) · 78.0 · react · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Dialog
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Dialog"]{0.545, 0.880, 0.714, 0.571, 0.769, 1.000, 1.000, 1.000, 0.667, 1.000, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 4 | 55%, below threshold |
| Design Token Compliance | 0.12 | 60% | 6 of 8 | 88% |
| API Design | 0.10 | 70% | 4 of 6 | 71% |
| Documentation | 0.10 | 70% | 3 of 6 | 57%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 6 of 6 | 100% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 67% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Focus management | Accessibility | 0% | A component that shows and hides content moves focus into it when it opens, keeps focus inside while it is open, and returns focus when it closes. | Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Token resolution safety | Design Token Compliance | 0% | Every token the component references renders something sensible if the token is missing. | 10 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Border tokens | Design Token Compliance | 50% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 3 deep: 2 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
dialog          onKeyDown  ·  aria-labelledby="(dynamic)"  ·  7 styles, 1 hardcoded
├─ h2           text from prop  ·  2 styles
├─ div          text from prop
│  └─ children  text from prop  ·  slot: default
└─ div          3 styles, 2 hardcoded
   ├─ Button    text from prop
   └─ Button    text from prop
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **dialog** — 1 hardcoded style value that could come from design tokens.
- (~) **div** — 2 hardcoded style values that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Button](acme-react-button.md) | `../Button/Button.js` | 92.6 |

## How it compares

```mermaid
quadrantChart
    title Dialog
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Dialog · acme/react: [0.93, 0.50] radius: 8, color: #1a7f37
    Dialog · fixture/feature-react-composition: [0.82, 0.43]
    Tabs: [0.49, 0.27]
    TabList: [0.36, 0.26]
    TabPanel: [0.28, 0.26]
    DialogScaffold: [0.17, 0.33]
    ProductCard: [0.09, 0.25]
    CloseIconButton: [0.09, 0.49]
    Button: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.40 | 1 | [Dialog · @fixture/feature-react-composition](fixture-feature-react-composition-dialog.md) |
| 0.45 | 1 | [Tabs](acme-react-tabs.md) |
| 0.47 | 1 | [TabList](acme-react-tablist.md) |
| 0.48 | 1 | [TabPanel](acme-react-tabpanel.md) |
| 0.50 | 1 | [DialogScaffold](../leboncoin-spark-android/spark-dialogscaffold.md) |
| 0.51 | 1 | [ProductCard](../acme-storefront/acme-storefront-productcard.md) |
| 0.51 | 1 | [CloseIconButton](../leboncoin-spark-android/spark-kotlin-com-adevinta-spark-components-chips-chip-46e1f63c-closeiconbutton.md) |
| 0.51 | 1 | [Button](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-roving-focus-group-roving-focus-client-button.md) |
| 0.51 | 1 | [Chip](fixture-feature-npm-peers-chip.md) |
| 0.51 | 1 | [ClearButton](../leboncoin-spark-ios/sparkcomponentformfield-clearbutton.md) |
| 0.51 | 1 | [Tab](acme-react-tab.md) |
| 0.51 | 1 | [Switch](acme-react-switch.md) |
| 0.52 | 1 | [Widget](../rhodist-pilot-known-components/fixture-scoring-button-bad-widget.md) |
| 0.52 | 1 | [ColorInput](../ant-design-ant-design/antd-colorinput.md) |
| 0.52 | 1 | [Tooltip](acme-react-tooltip.md) |
| 0.52 | 1 | [SparkSnackbar](../leboncoin-spark-android/spark-sparksnackbar.md) |
| 0.52 | 1 | [Layout](../rhodist-pilot-primitives/repo-ssr-testing-layout.md) |
| 0.52 | 1 | [Item](../huntabyte-bits-ui/docs-docs-src-lib-components-examples-command-vercel-item-item.md) |
| 0.52 | 2 | [ColorHsbInput](../ant-design-ant-design/antd-colorhsbinput.md), [ColorRgbInput](../ant-design-ant-design/antd-colorrgbinput.md) |
| 0.53 | 2 | [OpenClosedProvider](../tailwindlabs-headlessui/headlessui-react-openclosedprovider.md), [ResetOpenClosedProvider](../tailwindlabs-headlessui/headlessui-react-resetopenclosedprovider.md) |
| 0.53 | 1 | [RovingFocusProvider](../rhodist-pilot-primitives/repo-ssr-testing-rovingfocusprovider.md) |
| 0.53 | 1 | [Tag](fixture-feature-unshipped-demo-tag.md) |
| 0.53 | 1 | [ConfirmCancelBtn](../ant-design-ant-design/antd-confirmcancelbtn.md) |
| 0.53 | 1 | [LocaleProvider](../ant-design-ant-design/antd-localeprovider.md) |
| 0.53 | 2 | [ComboboxItemProvider](../leboncoin-spark-web/spark-ui-components-comboboxitemprovider.md), [DropdownItemProvider](../leboncoin-spark-web/spark-ui-components-dropdownitemprovider.md) |
| 0.53 | 1 | [ConfirmOkBtn](../ant-design-ant-design/antd-confirmokbtn.md) |
| 0.53 | 1 | [Popover](../leboncoin-spark-android/spark-popover.md) |
| 0.53 | 2 | [CloseProvider](../tailwindlabs-headlessui/headlessui-react-closeprovider.md), [DisabledProvider](../tailwindlabs-headlessui/headlessui-react-disabledprovider.md) |
| 0.53 | 1 | [DropShadowItemView](../leboncoin-spark-ios/sparkdemo-dropshadowitemview.md) |
| 0.53 | 1 | [SegmentWrapper](../leboncoin-spark-android/spark-segmentwrapper.md) |
| 0.53 | 1 | [Callout](fixture-feature-vue-scss-callout.md) |
| 0.53 | 2 | [Table.BulkBarClearButton](../leboncoin-spark-web/spark-ui-components-table-bulkbarclearbutton.md), [Table.BulkBarSelectAllButton](../leboncoin-spark-web/spark-ui-components-table-bulkbarselectallbutton.md) |
| 0.53 | 1 | [SubItem](../huntabyte-bits-ui/docs-subitem.md) |
| 0.53 | 1 | [ActionButton](../ant-design-ant-design/antd-actionbutton.md) |
| 0.54 | 1 | [Banner](../vendor-ui-kit/vendor-ui-kit-banner.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/Dialog/Dialog.tsx`
- Read on 2026-12-02
- Fingerprint `488285693ad8`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
