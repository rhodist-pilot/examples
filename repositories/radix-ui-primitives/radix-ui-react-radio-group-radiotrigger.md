---
component: radix-ui/primitives#packages/react/radio-group/src/radio.tsx:RadioTrigger
name: RadioTrigger
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 1.5.1
score: 68.39
dimensions:
  accessibility: 1
  api-design: 0.8
  code-quality: 0.9902
  composition: 0.6
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.8681
  resilience: 0
  security: 1
  testing: 0.8615
  token-compliance: 0.2743
  versioning: null
findings: 13
failing:
  - component-description
  - composed-content
  - few-runtime-dependencies
  - form-integration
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
  - radix-ui/primitives#packages/react/switch/src/switch.tsx:SwitchTrigger
  - radix-ui/primitives#packages/react/checkbox/src/checkbox.tsx:CheckboxBubbleInput
  - radix-ui/primitives#packages/react/radio-group/src/radio.tsx:RadioBubbleInput
  - radix-ui/primitives#packages/react/switch/src/switch.tsx:SwitchBubbleInput
  - radix-ui/primitives#packages/react/checkbox/src/checkbox.tsx:CheckboxTrigger
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 257a1d79d650
---

# RadioTrigger

[← all components](../../README.md) · 68.4 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title RadioTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["RadioTrigger"]{1.000, 0.274, 0.800, 0.071, 0.862, 0.868, 0.990, 1.000, 0.000, 0.600, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 7 of 7 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 3 | 27%, below threshold |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 86% |
| Performance | 0.05 | 60% | 4 of 5 | 87% |
| Code Quality | 0.08 | 70% | 8 of 8 | 99% |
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
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: __scopeRadio. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Runtime dependencies | Performance | 14% | The component depends on few packages at run time. | The component declares 9 runtime dependencies against a threshold of 3. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Primitive.button  role="radio"  ·  aria-checked="(dynamic)"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **Primitive.button** — Responds to pointer input but not to the keyboard.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Primitive.button | `@radix-ui/react-primitive` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [RadioGroupItemTrigger](radix-ui-react-radio-group-radiogroupitemtrigger.md) | 75.2 |

## How it compares

```mermaid
quadrantChart
    title RadioTrigger
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RadioTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    SwitchTrigger: [0.82, 0.42]
    CheckboxBubbleInput +2 tied: [0.63, 0.35]
    CheckboxTrigger: [0.60, 0.46]
    MenuItem: [0.26, 0.34]
    OneTimePasswordFieldHiddenInput: [0.21, 0.50]
    CollapsibleTrigger: [0.13, 0.69]
    FormControl: [0.09, 0.56]
    LinkButton · repo/ssr-testing +1 tied: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 1 | [SwitchTrigger](radix-ui-react-switch-switchtrigger.md) |
| 0.28 | 3 | [CheckboxBubbleInput](radix-ui-react-checkbox-checkboxbubbleinput.md), [RadioBubbleInput](radix-ui-react-radio-group-radiobubbleinput.md), [SwitchBubbleInput](radix-ui-react-switch-switchbubbleinput.md) |
| 0.28 | 1 | [CheckboxTrigger](radix-ui-react-checkbox-checkboxtrigger.md) |
| 0.32 | 1 | [MenuItem](radix-ui-react-menu-menuitem.md) |
| 0.32 | 1 | [OneTimePasswordFieldHiddenInput](radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.33 | 1 | [CollapsibleTrigger](radix-ui-react-collapsible-collapsibletrigger.md) |
| 0.33 | 1 | [FormControl](radix-ui-react-form-formcontrol.md) |
| 0.33 | 2 | [LinkButton · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-linkbutton.md), [LinkButton · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-linkbutton.md) |
| 0.34 | 1 | [ButtonContainerView](../leboncoin-spark-ios/sparkcomponentbutton-buttoncontainerview.md) |
| 0.34 | 1 | [MenuRadioItem](radix-ui-react-menu-menuradioitem.md) |
| 0.34 | 1 | [MenuCheckboxItem](radix-ui-react-menu-menucheckboxitem.md) |
| 0.34 | 2 | [FileUpload.ItemDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.34 | 1 | [SegmentedControl.Item](../leboncoin-spark-web/spark-ui-components-segmentedcontrol-item.md) |
| 0.34 | 1 | [CloseButton](../tailwindlabs-headlessui/headlessui-react-closebutton.md) |
| 0.35 | 1 | [IconButtonNestedSlottable](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-iconbuttonnestedslottable.md) |
| 0.35 | 1 | [AccordionTrigger](radix-ui-react-accordion-accordiontrigger.md) |
| 0.35 | 1 | [SliderBubbleInput](radix-ui-react-slider-sliderbubbleinput.md) |
| 0.35 | 1 | [TabsContent](radix-ui-react-tabs-tabscontent.md) |
| 0.36 | 1 | [AccordionItem](radix-ui-react-accordion-accordionitem.md) |
| 0.36 | 1 | [TabsTrigger](radix-ui-react-tabs-tabstrigger.md) |
| 0.36 | 1 | [SwitchThumb](radix-ui-react-switch-switchthumb.md) |
| 0.36 | 2 | [DialogClose](radix-ui-react-dialog-dialogclose.md), [PopoverClose](radix-ui-react-popover-popoverclose.md) |
| 0.36 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.36 | 1 | [ScrollAreaScrollbar](radix-ui-react-scroll-area-scrollareascrollbar.md) |
| 0.36 | 1 | [TextArea](../ant-design-x/ant-design-x-textarea.md) |
| 0.36 | 2 | [CheckboxIndicator](radix-ui-react-checkbox-checkboxindicator.md), [RadioIndicator](radix-ui-react-radio-group-radioindicator.md) |
| 0.37 | 2 | [ScrollingList.NextButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-nextbutton.md), [ScrollingList.PrevButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-prevbutton.md) |
| 0.37 | 1 | [ScrollAreaThumb](radix-ui-react-scroll-area-scrollareathumb.md) |
| 0.37 | 1 | [TabsList](radix-ui-react-tabs-tabslist.md) |
| 0.37 | 3 | [CheckboxProvider](radix-ui-react-checkbox-checkboxprovider.md), [RadioProvider](radix-ui-react-radio-group-radioprovider.md), [SwitchProvider](radix-ui-react-switch-switchprovider.md) |
| 0.37 | 1 | [RadioGroupOption](../tailwindlabs-headlessui/headlessui-vue-radiogroupoption.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/radio-group/src/radio.tsx`
- Read on 2026-12-02
- Fingerprint `257a1d79d650`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
