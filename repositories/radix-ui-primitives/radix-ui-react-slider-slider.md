---
component: radix-ui/primitives#packages/react/slider/src/slider.tsx:Slider
name: Slider
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 1.6.1
score: 73.65
dimensions:
  accessibility: 1
  api-design: 0.8
  code-quality: 0.7642
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.7622
  resilience: 0
  security: 1
  testing: 0.7
  token-compliance: 1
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
  - simple-functions
  - small-files
  - state-coverage
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/slider/src/slider.tsx:SliderThumb
  - radix-ui/primitives#packages/react/tabs/src/tabs.tsx:Tabs
  - radix-ui/primitives#packages/react/checkbox/src/checkbox.tsx:Checkbox
  - radix-ui/primitives#packages/react/radio-group/src/radio.tsx:Radio
  - radix-ui/primitives#packages/react/switch/src/switch.tsx:Switch
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: b4f813beceb3
---

# Slider

[← all components](../../README.md) · 73.7 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Slider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Slider"]{1.000, 1.000, 0.800, 0.071, 0.700, 0.762, 0.764, 1.000, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 4 of 5 | 76% |
| Code Quality | 0.08 | 70% | 6 of 8 | 76% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 10 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: __scopeSlider. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| File size | Code Quality | 4% | The component is small enough to read in one sitting. | The component is 879 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Complexity | Code Quality | 15% | No function in the component is too complex to follow. | The most complex function scores 27 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 4 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SliderProvider
└─ Collection.Provider
   └─ Collection.Slot
      └─ SliderOrientation  aria-disabled="(dynamic)"
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Slider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Slider: [0.93, 0.50] radius: 8, color: #1a7f37
    SliderThumb: [0.82, 0.41]
    Tabs: [0.54, 0.49]
    Checkbox +2 tied: [0.48, 0.10]
    Menu: [0.32, 0.48]
    Accordion: [0.26, 0.42]
    Toast: [0.22, 0.23]
    RadioGroupItem: [0.15, 0.54]
    ScrollArea: [0.08, 0.23]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.16 | 1 | [SliderThumb](radix-ui-react-slider-sliderthumb.md) |
| 0.18 | 1 | [Tabs](radix-ui-react-tabs-tabs.md) |
| 0.18 | 3 | [Checkbox](radix-ui-react-checkbox-checkbox.md), [Radio](radix-ui-react-radio-group-radio.md), [Switch](radix-ui-react-switch-switch.md) |
| 0.19 | 1 | [Menu](../tailwindlabs-headlessui/headlessui-react-menu.md) |
| 0.20 | 1 | [Accordion](radix-ui-react-accordion-accordion.md) |
| 0.20 | 1 | [Toast](radix-ui-react-toast-toast.md) |
| 0.20 | 1 | [RadioGroupItem](radix-ui-react-radio-group-radiogroupitem.md) |
| 0.21 | 1 | [ScrollArea](radix-ui-react-scroll-area-scrollarea.md) |
| 0.21 | 1 | [Tooltip](../tailwindlabs-headlessui/headlessui-react-tooltip.md) |
| 0.22 | 1 | [NzTreeView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-components-tree-view-tree-view-nztreeview.md) |
| 0.22 | 1 | [AlertDialog](radix-ui-react-alert-dialog-alertdialog.md) |
| 0.22 | 1 | [Menubar](radix-ui-react-menubar-menubar.md) |
| 0.22 | 1 | [Collapsible](radix-ui-react-collapsible-collapsible.md) |
| 0.22 | 1 | [AccordionTrigger](radix-ui-react-accordion-accordiontrigger.md) |
| 0.22 | 1 | [Toolbar](radix-ui-react-toolbar-toolbar.md) |
| 0.22 | 1 | [AccordionItem](radix-ui-react-accordion-accordionitem.md) |
| 0.23 | 1 | [Popover](../tailwindlabs-headlessui/headlessui-react-popover.md) |
| 0.23 | 1 | [SliderBubbleInput](radix-ui-react-slider-sliderbubbleinput.md) |
| 0.23 | 1 | [TabsContent](radix-ui-react-tabs-tabscontent.md) |
| 0.23 | 1 | [Table](../ant-design-ant-design/antd-table.md) |
| 0.23 | 1 | [Typography](../ant-design-ant-design/antd-typography.md) |
| 0.24 | 1 | [RadioGroup](radix-ui-react-radio-group-radiogroup.md) |
| 0.24 | 1 | [Dialog](../tailwindlabs-headlessui/headlessui-react-dialog.md) |
| 0.24 | 1 | [Avatar](radix-ui-react-avatar-avatar.md) |
| 0.24 | 1 | [OneTimePasswordField](radix-ui-react-one-time-password-field-onetimepasswordfield.md) |
| 0.25 | 1 | [ScrollAreaThumb](radix-ui-react-scroll-area-scrollareathumb.md) |
| 0.25 | 1 | [Popper](radix-ui-react-popper-popper.md) |
| 0.25 | 1 | [NavigationMenu](radix-ui-react-navigation-menu-navigationmenu.md) |
| 0.25 | 1 | [Portal](../tailwindlabs-headlessui/headlessui-react-portal.md) |
| 0.25 | 1 | [Mentions](../ant-design-ant-design/antd-mentions.md) |
| 0.25 | 1 | [ComboboxOptions](../tailwindlabs-headlessui/headlessui-react-comboboxoptions.md) |
| 0.25 | 1 | [Select](radix-ui-react-select-select.md) |
| 0.26 | 1 | [TabsList](radix-ui-react-tabs-tabslist.md) |
| 0.26 | 1 | [ScrollAreaScrollbar](radix-ui-react-scroll-area-scrollareascrollbar.md) |
| 0.26 | 2 | [HoverCardContent](radix-ui-react-hover-card-hovercardcontent.md), [MenuRadioGroup](radix-ui-react-menu-menuradiogroup.md) |
| 0.26 | 1 | [ToolbarToggleItem](radix-ui-react-toolbar-toolbartoggleitem.md) |
| 0.26 | 1 | [NzLayout](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlayout.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/slider/src/slider.tsx`
- Read on 2026-12-02
- Fingerprint `b4f813beceb3`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
