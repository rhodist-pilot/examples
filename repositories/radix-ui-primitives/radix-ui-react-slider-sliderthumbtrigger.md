---
component: radix-ui/primitives#packages/react/slider/src/slider.tsx:SliderThumbTrigger
name: SliderThumbTrigger
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 1.6.1
score: 74.5
dimensions:
  accessibility: 1
  api-design: 0.8
  code-quality: 0.7642
  composition: 0.6
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.8462
  resilience: 0
  security: 1
  testing: 0.7692
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - form-integration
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
  - radix-ui/primitives#packages/react/popper/src/popper.tsx:PopperArrow
  - radix-ui/primitives#packages/react/slider/src/slider.tsx:SliderRange
  - radix-ui/primitives#packages/react/slider/src/slider.tsx:SliderTrack
  - radix-ui/primitives#packages/react/switch/src/switch.tsx:SwitchThumb
  - radix-ui/primitives#packages/react/checkbox/src/checkbox.tsx:CheckboxIndicator
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: d704def56a34
---

# SliderThumbTrigger

[← all components](../../README.md) · 74.5 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SliderThumbTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SliderThumbTrigger"]{1.000, 1.000, 0.800, 0.071, 0.769, 0.846, 0.764, 1.000, 0.000, 0.600, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 8 of 8 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 4 of 5 | 85% |
| Code Quality | 0.08 | 70% | 6 of 8 | 76% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 60% |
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
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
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

3 elements, nested 3 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
span                    2 styles, 1 hardcoded
└─ Collection.ItemSlot
   └─ Primitive.span    onFocus  ·  role="slider"  ·  aria-label="(dynamic)"  ·  aria-valuemin="(dynamic)"  ·  aria-valuenow="(dynamic)"  ·  aria-valuemax="(dynamic)"  ·  aria-orientation="(dynamic)"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **span** — 1 hardcoded style value that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Primitive.span | `@radix-ui/react-primitive` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title SliderThumbTrigger
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SliderThumbTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    PopperArrow: [0.82, 0.35]
    SliderRange +1 tied: [0.56, 0.40]
    SwitchThumb: [0.35, 0.14]
    CheckboxIndicator +1 tied: [0.20, 0.15]
    NzSkeletonElementImage: [0.16, 0.54]
    RovingFocusGroupItem: [0.16, 0.10]
    SelectValue: [0.11, 0.25]
    TabsList: [0.08, 0.54]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 1 | [PopperArrow](radix-ui-react-popper-popperarrow.md) |
| 0.28 | 2 | [SliderRange](radix-ui-react-slider-sliderrange.md), [SliderTrack](radix-ui-react-slider-slidertrack.md) |
| 0.29 | 1 | [SwitchThumb](radix-ui-react-switch-switchthumb.md) |
| 0.30 | 2 | [CheckboxIndicator](radix-ui-react-checkbox-checkboxindicator.md), [RadioIndicator](radix-ui-react-radio-group-radioindicator.md) |
| 0.31 | 1 | [NzSkeletonElementImage](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementimage.md) |
| 0.31 | 1 | [RovingFocusGroupItem](radix-ui-react-roving-focus-rovingfocusgroupitem.md) |
| 0.31 | 1 | [SelectValue](radix-ui-react-select-selectvalue.md) |
| 0.31 | 1 | [TabsList](radix-ui-react-tabs-tabslist.md) |
| 0.31 | 1 | [AvatarFallback](radix-ui-react-avatar-avatarfallback.md) |
| 0.31 | 1 | [TabsTrigger](radix-ui-react-tabs-tabstrigger.md) |
| 0.31 | 1 | [MenuSubContent](radix-ui-react-menu-menusubcontent.md) |
| 0.32 | 1 | [MenuItemIndicator](radix-ui-react-menu-menuitemindicator.md) |
| 0.32 | 1 | [TooltipTrigger](radix-ui-react-tooltip-tooltiptrigger.md) |
| 0.32 | 1 | [MenubarContent](radix-ui-react-menubar-menubarcontent.md) |
| 0.32 | 1 | [WordCount](../tusen-ai-naive-ui/naive-ui-wordcount.md) |
| 0.32 | 1 | [MenuSubTrigger](radix-ui-react-menu-menusubtrigger.md) |
| 0.32 | 1 | [SelectItemIndicator](radix-ui-react-select-selectitemindicator.md) |
| 0.33 | 1 | [SelectIcon](radix-ui-react-select-selecticon.md) |
| 0.33 | 2 | [DialogDescription](radix-ui-react-dialog-dialogdescription.md), [PopoverDescription](radix-ui-react-popover-popoverdescription.md) |
| 0.33 | 1 | [SliderBubbleInput](radix-ui-react-slider-sliderbubbleinput.md) |
| 0.33 | 1 | [TabsContent](radix-ui-react-tabs-tabscontent.md) |
| 0.33 | 1 | [NzSkeletonElementInput](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementinput.md) |
| 0.33 | 1 | [Progress · @radix-ui/react-progress](radix-ui-react-progress-progress.md) |
| 0.33 | 1 | [RadioGroupItemTrigger](radix-ui-react-radio-group-radiogroupitemtrigger.md) |
| 0.33 | 1 | [NzHighlight](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzhighlight.md) |
| 0.33 | 2 | [NzSkeletonElementAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementavatar.md), [NzSkeletonElementButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementbutton.md) |
| 0.34 | 1 | [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) |
| 0.34 | 1 | [LogLine](../tusen-ai-naive-ui/naive-ui-logline.md) |
| 0.34 | 1 | [MenubarTrigger](radix-ui-react-menubar-menubartrigger.md) |
| 0.34 | 1 | [DropdownMenuContent](radix-ui-react-dropdown-menu-dropdownmenucontent.md) |
| 0.34 | 1 | [MenuRadioItem](radix-ui-react-menu-menuradioitem.md) |
| 0.34 | 1 | [MenuCheckboxItem](radix-ui-react-menu-menucheckboxitem.md) |
| 0.34 | 1 | [Progress · antd](../ant-design-ant-design/antd-components-spin-indicator-progress-progress.md) |
| 0.34 | 1 | [ContextMenuTrigger](radix-ui-react-context-menu-contextmenutrigger.md) |
| 0.34 | 1 | [ScrollAreaThumb](radix-ui-react-scroll-area-scrollareathumb.md) |
| 0.34 | 1 | [FocusGuard](../mui-base-ui/base-ui-react-focusguard.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/slider/src/slider.tsx`
- Read on 2026-12-02
- Fingerprint `d704def56a34`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
