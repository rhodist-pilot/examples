---
component: radix-ui/primitives#packages/react/slider/src/slider.tsx:SliderThumb
name: SliderThumb
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 1.6.1
score: 70.36
dimensions:
  accessibility: null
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
  - radix-ui/primitives#packages/react/checkbox/src/checkbox.tsx:Checkbox
  - radix-ui/primitives#packages/react/radio-group/src/radio.tsx:Radio
  - radix-ui/primitives#packages/react/switch/src/switch.tsx:Switch
  - radix-ui/primitives#packages/react/tabs/src/tabs.tsx:Tabs
  - radix-ui/primitives#packages/react/radio-group/src/radio-group.tsx:RadioGroupItem
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 767c454f1c72
---

# SliderThumb

[← all components](../../README.md) · 70.4 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SliderThumb
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SliderThumb"]{1.000, 0.800, 0.071, 0.700, 0.762, 0.764, 1.000, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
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

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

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

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SliderThumbProvider
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SliderThumbProvider](radix-ui-react-slider-sliderthumbprovider.md) | — | 63.3 |

## How it compares

```mermaid
quadrantChart
    title SliderThumb
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SliderThumb: [0.93, 0.50] radius: 8, color: #1a7f37
    Checkbox +2 tied: [0.82, 0.10]
    Tabs: [0.54, 0.61]
    RadioGroupItem: [0.37, 0.68]
    Toast: [0.17, 0.27]
    Accordion: [0.16, 0.51]
    SliderBubbleInput: [0.15, 0.50]
    TabsContent: [0.10, 0.48]
    AlertDialog: [0.08, 0.53]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.10 | 3 | [Checkbox](radix-ui-react-checkbox-checkbox.md), [Radio](radix-ui-react-radio-group-radio.md), [Switch](radix-ui-react-switch-switch.md) |
| 0.12 | 1 | [Tabs](radix-ui-react-tabs-tabs.md) |
| 0.13 | 1 | [RadioGroupItem](radix-ui-react-radio-group-radiogroupitem.md) |
| 0.15 | 1 | [Toast](radix-ui-react-toast-toast.md) |
| 0.15 | 1 | [Accordion](radix-ui-react-accordion-accordion.md) |
| 0.15 | 1 | [SliderBubbleInput](radix-ui-react-slider-sliderbubbleinput.md) |
| 0.15 | 1 | [TabsContent](radix-ui-react-tabs-tabscontent.md) |
| 0.15 | 1 | [AlertDialog](radix-ui-react-alert-dialog-alertdialog.md) |
| 0.16 | 1 | [ScrollArea](radix-ui-react-scroll-area-scrollarea.md) |
| 0.16 | 1 | [Menu](../tailwindlabs-headlessui/headlessui-react-menu.md) |
| 0.16 | 1 | [Slider](radix-ui-react-slider-slider.md) |
| 0.17 | 1 | [Collapsible](radix-ui-react-collapsible-collapsible.md) |
| 0.18 | 1 | [Table](../ant-design-ant-design/antd-table.md) |
| 0.18 | 1 | [Typography](../ant-design-ant-design/antd-typography.md) |
| 0.18 | 1 | [ScrollAreaScrollbar](radix-ui-react-scroll-area-scrollareascrollbar.md) |
| 0.18 | 1 | [NzTreeView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-components-tree-view-tree-view-nztreeview.md) |
| 0.19 | 1 | [ScrollAreaThumb](radix-ui-react-scroll-area-scrollareathumb.md) |
| 0.19 | 1 | [Portal](../tailwindlabs-headlessui/headlessui-react-portal.md) |
| 0.19 | 1 | [Tooltip](../tailwindlabs-headlessui/headlessui-react-tooltip.md) |
| 0.20 | 19 | [AlertDialogAction](radix-ui-react-alert-dialog-alertdialogaction.md), [AlertDialogCancel](radix-ui-react-alert-dialog-alertdialogcancel.md), [AlertDialogDescription](radix-ui-react-alert-dialog-alertdialogdescription.md), [AlertDialogOverlay](radix-ui-react-alert-dialog-alertdialogoverlay.md), [AlertDialogTitle](radix-ui-react-alert-dialog-alertdialogtitle.md), [AlertDialogTrigger](radix-ui-react-alert-dialog-alertdialogtrigger.md) and 13 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 19. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/slider/src/slider.tsx`
- Read on 2026-12-02
- Fingerprint `767c454f1c72`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
