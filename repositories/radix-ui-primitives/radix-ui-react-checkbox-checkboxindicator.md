---
component: radix-ui/primitives#packages/react/checkbox/src/checkbox.tsx:CheckboxIndicator
name: CheckboxIndicator
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 1.4.1
score: 58.68
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.9537
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.9121
  resilience: 0
  security: 1
  testing: 0.7
  token-compliance: 0.2743
  versioning: null
findings: 13
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - spacing-tokens
  - state-coverage
  - theme-compatibility
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/radio-group/src/radio.tsx:RadioIndicator
  - radix-ui/primitives#packages/react/menu/src/menu.tsx:MenuItemIndicator
  - radix-ui/primitives#packages/react/slider/src/slider.tsx:SliderBubbleInput
  - radix-ui/primitives#packages/react/tabs/src/tabs.tsx:TabsContent
  - radix-ui/primitives#packages/react/switch/src/switch.tsx:SwitchThumb
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3df2e15e74d5
---

# CheckboxIndicator

[← all components](../../README.md) · 58.7 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title CheckboxIndicator
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["CheckboxIndicator"]{0.274, 0.800, 0.071, 0.700, 0.912, 0.954, 1.000, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 3 | 27%, below threshold |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 4 of 5 | 91% |
| Code Quality | 0.08 | 70% | 8 of 8 | 95% |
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
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: __scopeCheckbox. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Runtime dependencies | Performance | 43% | The component depends on few packages at run time. | The component declares 7 runtime dependencies against a threshold of 3. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Presence
└─ Primitive.span
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Presence | `@radix-ui/react-presence` | _not audited_ |
| Primitive.span | `@radix-ui/react-primitive` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [RadioIndicator](radix-ui-react-radio-group-radioindicator.md) | identical |

## How it compares

```mermaid
quadrantChart
    title CheckboxIndicator
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CheckboxIndicator +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuItemIndicator: [0.82, 0.46]
    SliderBubbleInput: [0.72, 0.90]
    TabsContent: [0.62, 0.88]
    SwitchThumb: [0.38, 0.51]
    ScrollAreaThumb: [0.20, 0.69]
    PopperArrow: [0.20, 0.82]
    ScrollAreaScrollbar: [0.15, 0.69]
    CheckboxProvider +2 tied: [0.08, 0.30]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [RadioIndicator](radix-ui-react-radio-group-radioindicator.md) |
| 0.16 | 1 | [MenuItemIndicator](radix-ui-react-menu-menuitemindicator.md) |
| 0.16 | 1 | [SliderBubbleInput](radix-ui-react-slider-sliderbubbleinput.md) |
| 0.17 | 1 | [TabsContent](radix-ui-react-tabs-tabscontent.md) |
| 0.18 | 1 | [SwitchThumb](radix-ui-react-switch-switchthumb.md) |
| 0.19 | 1 | [ScrollAreaThumb](radix-ui-react-scroll-area-scrollareathumb.md) |
| 0.19 | 1 | [PopperArrow](radix-ui-react-popper-popperarrow.md) |
| 0.19 | 1 | [ScrollAreaScrollbar](radix-ui-react-scroll-area-scrollareascrollbar.md) |
| 0.19 | 3 | [CheckboxProvider](radix-ui-react-checkbox-checkboxprovider.md), [RadioProvider](radix-ui-react-radio-group-radioprovider.md), [SwitchProvider](radix-ui-react-switch-switchprovider.md) |
| 0.20 | 1 | [ComboboxOptions](../tailwindlabs-headlessui/headlessui-react-comboboxoptions.md) |
| 0.20 | 2 | [SliderRange](radix-ui-react-slider-sliderrange.md), [SliderTrack](radix-ui-react-slider-slidertrack.md) |
| 0.20 | 2 | [LinkSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-linkslottable.md), [LinkSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-linkslottable.md) |
| 0.21 | 2 | [HoverCardContent](radix-ui-react-hover-card-hovercardcontent.md), [MenuRadioGroup](radix-ui-react-menu-menuradiogroup.md) |
| 0.21 | 1 | [ToolbarToggleItem](radix-ui-react-toolbar-toolbartoggleitem.md) |
| 0.21 | 1 | [OneTimePasswordFieldInput](radix-ui-react-one-time-password-field-onetimepasswordfieldinput.md) |
| 0.21 | 20 | [AlertDialogAction](radix-ui-react-alert-dialog-alertdialogaction.md), [AlertDialogCancel](radix-ui-react-alert-dialog-alertdialogcancel.md), [AlertDialogDescription](radix-ui-react-alert-dialog-alertdialogdescription.md), [AlertDialogOverlay](radix-ui-react-alert-dialog-alertdialogoverlay.md), [AlertDialogTitle](radix-ui-react-alert-dialog-alertdialogtitle.md), [AlertDialogTrigger](radix-ui-react-alert-dialog-alertdialogtrigger.md) and 14 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 20. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/checkbox/src/checkbox.tsx`
- Read on 2026-12-02
- Fingerprint `3df2e15e74d5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
