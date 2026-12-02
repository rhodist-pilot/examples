---
component: radix-ui/primitives#packages/react/select/src/select.tsx:SelectBubbleInput
name: SelectBubbleInput
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 2.4.1
score: 63.92
dimensions:
  accessibility: 0.7857
  api-design: 0.8
  code-quality: 0.5667
  composition: 0.3
  dependencies: 1
  documentation: 0.0714
  i18n: 0
  performance: 0.5
  resilience: 0
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: null
findings: 17
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - form-integration
  - input-defaults
  - input-documentation
  - keyboard-operability
  - null-tolerance
  - simple-functions
  - small-files
  - ssr-compatibility
  - state-coverage
  - translatable-text
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/checkbox/src/checkbox.tsx:CheckboxBubbleInput
  - radix-ui/primitives#packages/react/radio-group/src/radio.tsx:RadioBubbleInput
  - radix-ui/primitives#packages/react/switch/src/switch.tsx:SwitchBubbleInput
  - radix-ui/primitives#packages/react/select/src/select.tsx:SelectTrigger
  - radix-ui/primitives#packages/react/select/src/select.tsx:SelectSeparator
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: ce7e8eab8495
---

# SelectBubbleInput

[← all components](../../README.md) · 63.9 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SelectBubbleInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SelectBubbleInput"]{0.786, 1.000, 0.800, 0.071, 0.831, 0.500, 0.567, 1.000, 0.000, 0.000, 0.300, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 5 | 79%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 57%, below threshold |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 1 of 4 | 30%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 20 runtime dependencies against a threshold of 3. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: __scopeSelect. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 43 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1625 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 25% | Fix the 5 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

5 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/react/select/src/select.tsx:456` | `no-unused-vars` | error | Variable 'className' is declared but never used. Unused variables should start with a '_'. |
| `packages/react/select/src/select.tsx:456` | `no-unused-vars` | error | Variable 'style' is declared but never used. Unused variables should start with a '_'. |
| `packages/react/select/src/select.tsx:1235` | `unicorn/no-useless-spread` | error | Using a spread operator here creates a new object unnecessarily. |
| `packages/react/select/src/select.tsx:1547` | `no-unused-vars` | error | Variable 'className' is declared but never used. Unused variables should start with a '_'. |
| `packages/react/select/src/select.tsx:1547` | `no-unused-vars` | error | Variable 'style' is declared but never used. Unused variables should start with a '_'. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 2 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Primitive.select  text from computed  ·  aria-hidden="true"
└─ option         when shouldShowPlaceholder(…) is true and hasEmptyValueOption is false
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **Primitive.select** — Responds to pointer input but not to the keyboard.
- (!) **option** — Interactive, with no accessible name.
- (!) **option** — Responds to pointer input but not to the keyboard.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Primitive.select | `@radix-ui/react-primitive` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title SelectBubbleInput
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SelectBubbleInput: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxBubbleInput +2 tied: [0.82, 0.37]
    SelectTrigger: [0.62, 0.89]
    SelectSeparator: [0.18, 0.90]
    SelectContent: [0.11, 0.47]
    SelectIcon: [0.11, 0.71]
    SelectArrow: [0.10, 0.67]
    SelectItemIndicator: [0.09, 0.90]
    NavigationMenuLink: [0.08, 0.71]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 3 | [CheckboxBubbleInput](radix-ui-react-checkbox-checkboxbubbleinput.md), [RadioBubbleInput](radix-ui-react-radio-group-radiobubbleinput.md), [SwitchBubbleInput](radix-ui-react-switch-switchbubbleinput.md) |
| 0.33 | 1 | [SelectTrigger](radix-ui-react-select-selecttrigger.md) |
| 0.37 | 1 | [SelectSeparator](radix-ui-react-select-selectseparator.md) |
| 0.37 | 1 | [SelectContent](radix-ui-react-select-selectcontent.md) |
| 0.37 | 1 | [SelectIcon](radix-ui-react-select-selecticon.md) |
| 0.37 | 1 | [SelectArrow](radix-ui-react-select-selectarrow.md) |
| 0.37 | 1 | [SelectItemIndicator](radix-ui-react-select-selectitemindicator.md) |
| 0.37 | 1 | [NavigationMenuLink](radix-ui-react-navigation-menu-navigationmenulink.md) |
| 0.38 | 1 | [SelectPortal](radix-ui-react-select-selectportal.md) |
| 0.38 | 3 | [NavigationMenuContent](radix-ui-react-navigation-menu-navigationmenucontent.md), [NavigationMenuIndicator](radix-ui-react-navigation-menu-navigationmenuindicator.md), [NavigationMenuViewport](radix-ui-react-navigation-menu-navigationmenuviewport.md) |
| 0.38 | 1 | [ToastClose](radix-ui-react-toast-toastclose.md) |
| 0.39 | 1 | [SelectLabel](radix-ui-react-select-selectlabel.md) |
| 0.39 | 1 | [ToastAction](radix-ui-react-toast-toastaction.md) |
| 0.39 | 1 | [SelectGroup](radix-ui-react-select-selectgroup.md) |
| 0.39 | 1 | [SwitchTrigger](radix-ui-react-switch-switchtrigger.md) |
| 0.39 | 2 | [SelectScrollDownButton](radix-ui-react-select-selectscrolldownbutton.md), [SelectScrollUpButton](radix-ui-react-select-selectscrollupbutton.md) |
| 0.39 | 1 | [NavigationMenuSub](radix-ui-react-navigation-menu-navigationmenusub.md) |
| 0.39 | 1 | [SelectItem](radix-ui-react-select-selectitem.md) |
| 0.39 | 1 | [Select.Items](../leboncoin-spark-web/spark-ui-components-select-items.md) |
| 0.39 | 1 | [ScrollAreaThumb](radix-ui-react-scroll-area-scrollareathumb.md) |
| 0.39 | 1 | [ScrollAreaScrollbar](radix-ui-react-scroll-area-scrollareascrollbar.md) |
| 0.40 | 1 | [NavigationMenuItem](radix-ui-react-navigation-menu-navigationmenuitem.md) |
| 0.40 | 1 | [SelectValue](radix-ui-react-select-selectvalue.md) |
| 0.40 | 1 | [CarouselItem](../tusen-ai-naive-ui/naive-ui-carouselitem.md) |
| 0.40 | 1 | [RadioTrigger](radix-ui-react-radio-group-radiotrigger.md) |
| 0.40 | 2 | [ToastDescription](radix-ui-react-toast-toastdescription.md), [ToastTitle](radix-ui-react-toast-toasttitle.md) |
| 0.40 | 1 | [MenuItem](radix-ui-react-menu-menuitem.md) |
| 0.40 | 1 | [SelectProvider](radix-ui-react-select-selectprovider.md) |
| 0.40 | 1 | [SelectItemText](radix-ui-react-select-selectitemtext.md) |
| 0.40 | 1 | [NavigationMenuList](radix-ui-react-navigation-menu-navigationmenulist.md) |
| 0.40 | 1 | [CheckboxTrigger](radix-ui-react-checkbox-checkboxtrigger.md) |
| 0.40 | 2 | [DialogClose](radix-ui-react-dialog-dialogclose.md), [PopoverClose](radix-ui-react-popover-popoverclose.md) |
| 0.40 | 1 | [OneTimePasswordFieldHiddenInput](radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/select/src/select.tsx`
- Read on 2026-12-02
- Fingerprint `ce7e8eab8495`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
