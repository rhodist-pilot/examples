---
component: radix-ui/primitives#packages/react/popover/src/popover.tsx:PopoverDescription
name: PopoverDescription
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 1.3.1
score: 72.45
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.9202
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.8462
  resilience: 0
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - small-files
  - state-coverage
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/dialog/src/dialog.tsx:DialogDescription
  - radix-ui/primitives#packages/react/avatar/src/avatar.tsx:AvatarFallback
  - NG-ZORRO/ng-zorro-antd#components/skeleton/skeleton-element.component.ts:NzSkeletonElementInput
  - radix-ui/primitives#packages/react/slider/src/slider.tsx:SliderRange
  - radix-ui/primitives#packages/react/slider/src/slider.tsx:SliderTrack
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 9ad06f1cedc2
---

# PopoverDescription

[← all components](../../README.md) · 72.5 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title PopoverDescription
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["PopoverDescription"]{1.000, 0.800, 0.071, 0.700, 0.846, 0.920, 1.000, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 4 of 5 | 85% |
| Code Quality | 0.08 | 70% | 7 of 8 | 92% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 15 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: __scopePopover. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| File size | Code Quality | 64% | The component is small enough to read in one sitting. | The component is 515 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/react/popover/src/popover.tsx:510` | `unicorn/no-useless-spread` | error | Using a spread operator here creates a new object unnecessarily. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Primitive.p
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Primitive.p | `@radix-ui/react-primitive` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [DialogDescription](radix-ui-react-dialog-dialogdescription.md) | identical |

## How it compares

```mermaid
quadrantChart
    title PopoverDescription
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PopoverDescription +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    AvatarFallback: [0.82, 0.52]
    NzSkeletonElementInput: [0.21, 0.65]
    SliderRange +1 tied: [0.20, 0.44]
    NzSkeletonElementAvatar +1 tied: [0.18, 0.65]
    PopperArrow: [0.16, 0.37]
    LogLine: [0.15, 0.44]
    NzHighlight: [0.14, 0.24]
    P: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [DialogDescription](radix-ui-react-dialog-dialogdescription.md) |
| 0.05 | 1 | [AvatarFallback](radix-ui-react-avatar-avatarfallback.md) |
| 0.17 | 1 | [NzSkeletonElementInput](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementinput.md) |
| 0.17 | 2 | [SliderRange](radix-ui-react-slider-sliderrange.md), [SliderTrack](radix-ui-react-slider-slidertrack.md) |
| 0.18 | 2 | [NzSkeletonElementAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementavatar.md), [NzSkeletonElementButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementbutton.md) |
| 0.18 | 1 | [PopperArrow](radix-ui-react-popper-popperarrow.md) |
| 0.19 | 1 | [LogLine](../tusen-ai-naive-ui/naive-ui-logline.md) |
| 0.19 | 1 | [NzHighlight](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzhighlight.md) |
| 0.20 | 1 | [P](../tusen-ai-naive-ui/naive-ui-p.md) |
| 0.20 | 1 | [SwitchThumb](radix-ui-react-switch-switchthumb.md) |
| 0.20 | 1 | [Blockquote](../tusen-ai-naive-ui/naive-ui-blockquote.md) |
| 0.21 | 2 | [Label](radix-ui-react-label-label.md), [VisuallyHidden](radix-ui-react-visually-hidden-visuallyhidden.md) |
| 0.21 | 1 | [A11YLabel](../leboncoin-spark-ios/spark-a11ylabel.md) |
| 0.21 | 1 | [NzSkeletonElementImage](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementimage.md) |
| 0.21 | 1 | [AvatarImage](radix-ui-react-avatar-avatarimage.md) |
| 0.21 | 1 | [GradientText](../tusen-ai-naive-ui/naive-ui-gradienttext.md) |
| 0.21 | 1 | [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) |
| 0.21 | 2 | [PopoverAnchor](radix-ui-react-popover-popoveranchor.md), [PopoverArrow](radix-ui-react-popover-popoverarrow.md) |
| 0.22 | 1 | [DialogOverlay](radix-ui-react-dialog-dialogoverlay.md) |
| 0.22 | 1 | [MenuItemIndicator](radix-ui-react-menu-menuitemindicator.md) |
| 0.22 | 1 | [SelectItemIndicator](radix-ui-react-select-selectitemindicator.md) |
| 0.22 | 1 | [TooltipPanel](../tailwindlabs-headlessui/headlessui-react-tooltippanel.md) |
| 0.22 | 1 | [SelectIcon](radix-ui-react-select-selecticon.md) |
| 0.22 | 1 | [TooltipArrow](radix-ui-react-tooltip-tooltiparrow.md) |
| 0.22 | 2 | [DialogContent](radix-ui-react-dialog-dialogcontent.md), [PopoverContent](radix-ui-react-popover-popovercontent.md) |
| 0.22 | 1 | [FormFieldMessage](../leboncoin-spark-web/spark-ui-components-formfieldmessage.md) |
| 0.22 | 1 | [FocusGuard](../mui-base-ui/base-ui-react-focusguard.md) |
| 0.22 | 1 | [DisclosurePanel](../tailwindlabs-headlessui/headlessui-react-disclosurepanel.md) |
| 0.22 | 1 | [WordCount](../tusen-ai-naive-ui/naive-ui-wordcount.md) |
| 0.22 | 1 | [DialogBackdrop](../tailwindlabs-headlessui/headlessui-react-dialogbackdrop.md) |
| 0.23 | 1 | [RovingFocusGroupItem](radix-ui-react-roving-focus-rovingfocusgroupitem.md) |
| 0.23 | 1 | [DialogPanel](../tailwindlabs-headlessui/headlessui-react-dialogpanel.md) |
| 0.23 | 1 | [TooltipContent](radix-ui-react-tooltip-tooltipcontent.md) |
| 0.23 | 1 | [SelectValue](radix-ui-react-select-selectvalue.md) |
| 0.23 | 1 | [DirectionProbe](../sveltejs-kit/tests-directionprobe.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/popover/src/popover.tsx`
- Read on 2026-12-02
- Fingerprint `9ad06f1cedc2`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
