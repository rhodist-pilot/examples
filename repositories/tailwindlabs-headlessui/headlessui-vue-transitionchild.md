---
component: tailwindlabs/headlessui#packages/@headlessui-vue/src/components/transitions/transition.ts:TransitionChild
name: TransitionChild
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 1.7.22
score: 76.94
dimensions:
  accessibility: null
  api-design: 0.7857
  code-quality: 0.7575
  composition: 1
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
  - element-access
  - few-inputs
  - input-documentation
  - simple-functions
  - state-coverage
  - usage-examples
  - usage-guidance
similar:
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/transitions/transition.ts:TransitionRoot
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/disclosure/disclosure.ts:DisclosurePanel
  - tusen-ai/naive-ui#src/config-provider/src/ConfigProvider.ts:ConfigProvider
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/label/label.ts:Label
  - tusen-ai/naive-ui#src/_internal/fade-in-expand-transition/src/FadeInExpandTransition.ts:FadeInExpandTransition
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 3ce9a07001e5
---

# TransitionChild

[← all components](../../README.md) · 76.9 · vue · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TransitionChild
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["TransitionChild"]{1.000, 0.786, 0.071, 0.615, 1.000, 0.757, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 79% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 62% |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 5 of 6 | 76% |
| Dependencies | 0.07 | 70% | 4 of 4 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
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
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, show, unmount, appear, enter, enterFrom, enterTo, entered, leave, leaveFrom, leaveTo, onBeforeEnter, onAfterEnter, onBeforeLeave, onAfterLeave. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Complexity | Code Quality | 15% | No function in the component is too complex to follow. | The most complex function scores 27 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 0% | Fix the 7 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

7 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/@headlessui-vue/src/components/transitions/transition.ts:346` | `no-unused-vars` | error | Variable 'enter' is declared but never used. Unused variables should start with a '_'. |
| `packages/@headlessui-vue/src/components/transitions/transition.ts:347` | `no-unused-vars` | error | Variable 'enterFrom' is declared but never used. Unused variables should start with a '_'. |
| `packages/@headlessui-vue/src/components/transitions/transition.ts:348` | `no-unused-vars` | error | Variable 'enterTo' is declared but never used. Unused variables should start with a '_'. |
| `packages/@headlessui-vue/src/components/transitions/transition.ts:349` | `no-unused-vars` | error | Variable 'entered' is declared but never used. Unused variables should start with a '_'. |
| `packages/@headlessui-vue/src/components/transitions/transition.ts:350` | `no-unused-vars` | error | Variable 'leave' is declared but never used. Unused variables should start with a '_'. |
| `packages/@headlessui-vue/src/components/transitions/transition.ts:351` | `no-unused-vars` | error | Variable 'leaveFrom' is declared but never used. Unused variables should start with a '_'. |
| `packages/@headlessui-vue/src/components/transitions/transition.ts:352` | `no-unused-vars` | error | Variable 'leaveTo' is declared but never used. Unused variables should start with a '_'. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

No elements. Rhodist read the component, and it renders nothing itself, like a provider or a component that only adds behavior.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Dialog](playground-vue-dialog.md) | 50.4 |
| [SlideOver](playground-vue-slideover.md) | 59.9 |

## How it compares

```mermaid
quadrantChart
    title TransitionChild
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TransitionChild: [0.93, 0.50] radius: 8, color: #1a7f37
    TransitionRoot: [0.82, 0.49]
    DisclosurePanel: [0.22, 0.58]
    ConfigProvider: [0.18, 0.10]
    Label: [0.17, 0.61]
    FadeInExpandTransition: [0.12, 0.28]
    Highlight: [0.11, 0.31]
    Description: [0.10, 0.61]
    ForcePortalRoot: [0.08, 0.38]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [TransitionRoot](headlessui-vue-transitionroot.md) |
| 0.37 | 1 | [DisclosurePanel](headlessui-vue-disclosurepanel.md) |
| 0.38 | 1 | [ConfigProvider](../tusen-ai-naive-ui/naive-ui-configprovider.md) |
| 0.38 | 1 | [Label](headlessui-vue-label.md) |
| 0.39 | 1 | [FadeInExpandTransition](../tusen-ai-naive-ui/naive-ui-fadeinexpandtransition.md) |
| 0.40 | 1 | [Highlight](../tusen-ai-naive-ui/naive-ui-highlight.md) |
| 0.40 | 1 | [Description](headlessui-vue-description.md) |
| 0.40 | 1 | [ForcePortalRoot](headlessui-vue-forceportalroot.md) |
| 0.40 | 1 | [DialogTitle](headlessui-vue-dialogtitle.md) |
| 0.41 | 1 | [FileUploadSingleButton](../leboncoin-spark-android/spark-fileuploadsinglebutton.md) |
| 0.41 | 1 | [PortalGroup](headlessui-vue-portalgroup.md) |
| 0.41 | 1 | [NzImageView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzimageview.md) |
| 0.41 | 1 | [FileUploadButton](../leboncoin-spark-android/spark-fileuploadbutton.md) |
| 0.42 | 1 | [CascaderSelectMenu](../tusen-ai-naive-ui/naive-ui-cascaderselectmenu.md) |
| 0.42 | 1 | [Chip](../leboncoin-spark-android/spark-chip.md) |
| 0.42 | 2 | [Portal](headlessui-vue-portal.md), [TabPanels](headlessui-vue-tabpanels.md) |
| 0.42 | 1 | [NumberAnimation](../tusen-ai-naive-ui/naive-ui-numberanimation.md) |
| 0.42 | 1 | [TabPanel](headlessui-vue-tabpanel.md) |
| 0.42 | 1 | [DescriptionsItem](../tusen-ai-naive-ui/naive-ui-descriptionsitem.md) |
| 0.43 | 1 | [ChipSelectable](../leboncoin-spark-android/spark-chipselectable.md) |
| 0.43 | 1 | [NzSplitterPanel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsplitterpanel.md) |
| 0.43 | 1 | [NDialogProvider](../tusen-ai-naive-ui/naive-ui-ndialogprovider.md) |
| 0.43 | 1 | [PopoverPanel](headlessui-vue-popoverpanel.md) |
| 0.44 | 1 | [RenderFilter](../tusen-ai-naive-ui/naive-ui-renderfilter.md) |
| 0.44 | 1 | [SwitchGroup](headlessui-vue-switchgroup.md) |
| 0.44 | 1 | [Time](../tusen-ai-naive-ui/naive-ui-time.md) |
| 0.44 | 1 | [NzFloatButtonGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.44 | 1 | [PopoverOverlay](headlessui-vue-popoveroverlay.md) |
| 0.44 | 1 | [StatisticTimer](../ant-design-ant-design/antd-statistictimer.md) |
| 0.44 | 1 | [ButtonSingleSelect](../leboncoin-spark-android/spark-buttonsingleselect.md) |
| 0.44 | 1 | [WaMutationObserver](../shoelace-style-webawesome/awesome-me-webawesome-wamutationobserver.md) |
| 0.44 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.44 | 1 | [WebAwesomeElement](../shoelace-style-webawesome/awesome-me-webawesome-webawesomeelement.md) |
| 0.44 | 1 | [DialogPanel](headlessui-vue-dialogpanel.md) |
| 0.44 | 1 | [PanelCol](../tusen-ai-naive-ui/naive-ui-panelcol.md) |
| 0.45 | 1 | [Code](../tusen-ai-naive-ui/naive-ui-code.md) |
| 0.45 | 2 | [RadioLabel](../leboncoin-spark-web/spark-ui-components-radiolabel.md), [SwitchLabel](../leboncoin-spark-web/spark-ui-components-switchlabel.md) |
| 0.45 | 1 | [Watermark](../tusen-ai-naive-ui/naive-ui-watermark.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/@headlessui-vue/src/components/transitions/transition.ts`
- Read on 2026-12-02
- Fingerprint `3ce9a07001e5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
