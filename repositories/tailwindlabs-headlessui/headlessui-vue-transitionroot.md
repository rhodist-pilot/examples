---
component: tailwindlabs/headlessui#packages/@headlessui-vue/src/components/transitions/transition.ts:TransitionRoot
name: TransitionRoot
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 1.7.22
score: 77.29
dimensions:
  accessibility: null
  api-design: 0.9286
  code-quality: 0.8468
  composition: 0.625
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 1
  resilience: 1
  security: 1
  testing: 0.6154
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - accessibility-tests
  - component-description
  - edge-case-coverage
  - few-inputs
  - input-documentation
  - simple-functions
  - state-coverage
  - style-overrides
  - usage-examples
  - usage-guidance
similar:
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/transitions/transition.ts:TransitionChild
  - tusen-ai/naive-ui#src/_internal/fade-in-expand-transition/src/FadeInExpandTransition.ts:FadeInExpandTransition
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/popover/popover.ts:PopoverPanel
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/tabs/tabs.ts:TabPanel
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/popover/popover.ts:PopoverButton
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: f457021b8c7e
---

# TransitionRoot

[← all components](../../README.md) · 77.3 · vue · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TransitionRoot
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["TransitionRoot"]{1.000, 0.929, 0.071, 0.615, 1.000, 0.847, 1.000, 1.000, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 93% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 62% |
| Performance | 0.05 | 60% | 5 of 5 | 100% |
| Code Quality | 0.08 | 70% | 7 of 8 | 85% |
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
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, show, unmount, appear, enter, enterFrom, enterTo, entered, leave, leaveFrom, leaveTo, onBeforeEnter, onAfterEnter, onBeforeLeave, onAfterLeave. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Complexity | Code Quality | 15% | No function in the component is too complex to follow. | The most complex function scores 27 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
component
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **component** — Rhodist could not tell what kind of element \<component> is.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Dialog](playground-vue-dialog.md) | 52.8 |
| [Disclosure](playground-vue-disclosure.md) | 63.5 |
| [SlideOver](playground-vue-slideover.md) | 67.4 |
| [TransitionChild](headlessui-react-transitionchild.md) | 72.8 |

## How it compares

```mermaid
quadrantChart
    title TransitionRoot
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TransitionRoot: [0.93, 0.50] radius: 8, color: #1a7f37
    TransitionChild: [0.82, 0.43]
    FadeInExpandTransition: [0.27, 0.10]
    PopoverPanel: [0.21, 0.50]
    TabPanel: [0.14, 0.76]
    PopoverButton: [0.14, 0.50]
    NzFloatButtonGroup: [0.10, 0.34]
    Dialog: [0.09, 0.33]
    Time: [0.08, 0.15]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [TransitionChild](headlessui-vue-transitionchild.md) |
| 0.36 | 1 | [FadeInExpandTransition](../tusen-ai-naive-ui/naive-ui-fadeinexpandtransition.md) |
| 0.38 | 1 | [PopoverPanel](headlessui-vue-popoverpanel.md) |
| 0.40 | 1 | [TabPanel](headlessui-vue-tabpanel.md) |
| 0.40 | 1 | [PopoverButton](headlessui-vue-popoverbutton.md) |
| 0.41 | 1 | [NzFloatButtonGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.41 | 1 | [Dialog](headlessui-vue-dialog.md) |
| 0.41 | 1 | [Time](../tusen-ai-naive-ui/naive-ui-time.md) |
| 0.41 | 1 | [TabGroup](headlessui-vue-tabgroup.md) |
| 0.41 | 1 | [PopoverOverlay](headlessui-vue-popoveroverlay.md) |
| 0.42 | 1 | [ConfirmCancelBtn](../ant-design-ant-design/antd-confirmcancelbtn.md) |
| 0.42 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.42 | 1 | [Skeleton](../tusen-ai-naive-ui/naive-ui-skeleton.md) |
| 0.42 | 1 | [DialogPanel](headlessui-vue-dialogpanel.md) |
| 0.42 | 1 | [Countdown](../ant-design-ant-design/antd-countdown.md) |
| 0.42 | 1 | [PopoverGroup](headlessui-vue-popovergroup.md) |
| 0.42 | 1 | [NzImageView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzimageview.md) |
| 0.43 | 1 | [TabsButton](../tusen-ai-naive-ui/naive-ui-tabsbutton.md) |
| 0.43 | 1 | [NzColorBlock](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcolorblock.md) |
| 0.43 | 1 | [DialogBackdrop](headlessui-vue-dialogbackdrop.md) |
| 0.43 | 1 | [OverrideProvider](../ant-design-ant-design/antd-overrideprovider.md) |
| 0.43 | 1 | [DialogOverlay](headlessui-vue-dialogoverlay.md) |
| 0.43 | 1 | [NzCountdown](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcountdown.md) |
| 0.43 | 1 | [DisclosurePanel](headlessui-vue-disclosurepanel.md) |
| 0.43 | 1 | [CollapseTransition](../tusen-ai-naive-ui/naive-ui-collapsetransition.md) |
| 0.43 | 1 | [StatisticTimer](../ant-design-ant-design/antd-statistictimer.md) |
| 0.43 | 1 | [ConfirmOkBtn](../ant-design-ant-design/antd-confirmokbtn.md) |
| 0.43 | 1 | [PopoverBody](../tusen-ai-naive-ui/naive-ui-popoverbody.md) |
| 0.43 | 1 | [BackTop](../ant-design-ant-design/antd-components-float-button-backtop-backtop.md) |
| 0.43 | 2 | [ComboboxLabel](headlessui-vue-comboboxlabel.md), [ListboxLabel](headlessui-vue-listboxlabel.md) |
| 0.43 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.43 | 1 | [RadioGroup](headlessui-vue-radiogroup.md) |
| 0.43 | 1 | [ScrollNumber](../ant-design-ant-design/antd-scrollnumber.md) |
| 0.43 | 1 | [FileUploadSingleButton](../leboncoin-spark-android/spark-fileuploadsinglebutton.md) |
| 0.43 | 1 | [NScrollbar](../tusen-ai-naive-ui/naive-ui-nscrollbar.md) |
| 0.44 | 1 | [ConfigProvider](../tusen-ai-naive-ui/naive-ui-configprovider.md) |
| 0.44 | 1 | [NzFloatButtonTop](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzfloatbuttontop.md) |
| 0.44 | 2 | [RadioLabel](../leboncoin-spark-web/spark-ui-components-radiolabel.md), [SwitchLabel](../leboncoin-spark-web/spark-ui-components-switchlabel.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/@headlessui-vue/src/components/transitions/transition.ts`
- Read on 2026-12-02
- Fingerprint `f457021b8c7e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
