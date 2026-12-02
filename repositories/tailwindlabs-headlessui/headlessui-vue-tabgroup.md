---
component: tailwindlabs/headlessui#packages/@headlessui-vue/src/components/tabs/tabs.ts:TabGroup
name: TabGroup
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 1.7.22
score: 79.92
dimensions:
  accessibility: null
  api-design: 0.9375
  code-quality: 0.8154
  composition: 0.625
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 1
  resilience: 1
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - input-documentation
  - simple-functions
  - state-coverage
  - style-overrides
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/popover/popover.ts:PopoverPanel
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/popover/popover.ts:PopoverButton
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/tabs/tabs.ts:TabPanel
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/popover/popover.ts:PopoverGroup
  - ant-design/ant-design#components/slider/SliderTooltip.tsx:SliderTooltip
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 76d0b7dbb303
---

# TabGroup

[← all components](../../README.md) · 79.9 · vue · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TabGroup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["TabGroup"]{1.000, 0.938, 0.071, 0.800, 1.000, 0.815, 1.000, 1.000, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 6 of 7 | 94% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 5 of 5 | 100% |
| Code Quality | 0.08 | 70% | 7 of 8 | 82% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, selectedIndex, defaultIndex, vertical, manual, onChange. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 32 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
FocusSentinel  conditionally rendered  ·  onFocus
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [FocusSentinel](headlessui-vue-focussentinel.md) | `../../internal/focus-sentinel` | 69.1 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [TabsInDialog](playground-vue-tabsindialog.md) | 62.7 |
| [Tabs](playground-vue-tabs.md) | 65.4 |
| [SimpleTabs](playground-vue-simpletabs.md) | 66.3 |

## How it compares

```mermaid
quadrantChart
    title TabGroup
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TabGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    PopoverPanel: [0.82, 0.43]
    PopoverButton: [0.79, 0.43]
    TabPanel: [0.48, 0.60]
    PopoverGroup: [0.42, 0.43]
    SliderTooltip: [0.33, 0.34]
    PopoverOverlay: [0.26, 0.53]
    Skeleton: [0.11, 0.10]
    DialogPanel: [0.08, 0.51]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [PopoverPanel](headlessui-vue-popoverpanel.md) |
| 0.28 | 1 | [PopoverButton](headlessui-vue-popoverbutton.md) |
| 0.30 | 1 | [TabPanel](headlessui-vue-tabpanel.md) |
| 0.31 | 1 | [PopoverGroup](headlessui-vue-popovergroup.md) |
| 0.32 | 1 | [SliderTooltip](../ant-design-ant-design/antd-slidertooltip.md) |
| 0.32 | 1 | [PopoverOverlay](headlessui-vue-popoveroverlay.md) |
| 0.33 | 1 | [Skeleton](../tusen-ai-naive-ui/naive-ui-skeleton.md) |
| 0.34 | 1 | [DialogPanel](headlessui-vue-dialogpanel.md) |
| 0.34 | 1 | [Hidden](headlessui-vue-hidden.md) |
| 0.34 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.34 | 1 | [DialogBackdrop](headlessui-vue-dialogbackdrop.md) |
| 0.35 | 1 | [DialogOverlay](headlessui-vue-dialogoverlay.md) |
| 0.35 | 1 | [MenuButton](headlessui-vue-menubutton.md) |
| 0.35 | 1 | [NzSubmenuInlineChild](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsubmenuinlinechild.md) |
| 0.35 | 1 | [CollapseTransition](../tusen-ai-naive-ui/naive-ui-collapsetransition.md) |
| 0.35 | 1 | [Popover](../tusen-ai-naive-ui/naive-ui-popover.md) |
| 0.35 | 2 | [ComboboxLabel](headlessui-vue-comboboxlabel.md), [ListboxLabel](headlessui-vue-listboxlabel.md) |
| 0.35 | 1 | [UploadProgress](../tusen-ai-naive-ui/naive-ui-uploadprogress.md) |
| 0.35 | 1 | [NzTextareaCount](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztextareacount.md) |
| 0.35 | 1 | [DisclosureButton](headlessui-vue-disclosurebutton.md) |
| 0.36 | 1 | [NzTreeDropIndicator](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreedropindicator.md) |
| 0.36 | 1 | [Dropdown](../tusen-ai-naive-ui/naive-ui-dropdown.md) |
| 0.36 | 1 | [ConfirmCancelBtn](../ant-design-ant-design/antd-confirmcancelbtn.md) |
| 0.36 | 1 | [NzTableTitleFooter](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabletitlefooter.md) |
| 0.36 | 1 | [FocusSentinel](headlessui-react-focussentinel.md) |
| 0.36 | 1 | [Disclosure](headlessui-vue-disclosure.md) |
| 0.36 | 1 | [Popselect](../tusen-ai-naive-ui/naive-ui-popselect.md) |
| 0.36 | 1 | [Dialog](headlessui-vue-dialog.md) |
| 0.36 | 1 | [Ellipsis](../tusen-ai-naive-ui/naive-ui-ellipsis.md) |
| 0.36 | 1 | [Equation](../tusen-ai-naive-ui/naive-ui-equation.md) |
| 0.36 | 1 | [NzOptionItemGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzoptionitemgroup.md) |
| 0.36 | 2 | [Collapsible.Content](../leboncoin-spark-web/spark-ui-components-collapsible-content.md), [Collapsible.Trigger](../leboncoin-spark-web/spark-ui-components-collapsible-trigger.md) |
| 0.36 | 1 | [Drawer](../ant-design-ant-design/antd-drawer.md) |
| 0.36 | 1 | [ConfirmOkBtn](../ant-design-ant-design/antd-confirmokbtn.md) |
| 0.36 | 2 | [MenuItemGroup](../react-component-menu/rc-component-menu-menuitemgroup.md), [SubMenu](../react-component-menu/rc-component-menu-submenu.md) |
| 0.36 | 1 | [TransferList](../tusen-ai-naive-ui/naive-ui-src-legacy-transfer-src-transferlist-transferlist.md) |
| 0.36 | 1 | [CollapseItemContent](../tusen-ai-naive-ui/naive-ui-collapseitemcontent.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/@headlessui-vue/src/components/tabs/tabs.ts`
- Read on 2026-12-02
- Fingerprint `76d0b7dbb303`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
