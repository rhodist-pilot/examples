---
component: radix-ui/primitives#packages/react/password-toggle-field/src/password-toggle-field.tsx:PasswordToggleFieldToggle
name: PasswordToggleFieldToggle
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 0.2.1
score: 71.45
dimensions:
  accessibility: 0.8421
  api-design: 0.8
  code-quality: 0.785
  composition: 0.375
  dependencies: 1
  documentation: 0.1429
  i18n: 1
  performance: 0.5715
  resilience: 0
  security: 1
  testing: 0.7692
  token-compliance: 1
  versioning: null
findings: 16
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - keyboard-operability
  - loading-state-handling
  - null-tolerance
  - simple-functions
  - ssr-compatibility
  - state-coverage
  - usage-examples
  - visual-regression-baseline
similar:
  - tailwindlabs/headlessui#playgrounds/vue/src/components/Button.vue:Button
  - radix-ui/primitives#packages/react/dialog/src/dialog.tsx:DialogTrigger
  - radix-ui/primitives#packages/react/popover/src/popover.tsx:PopoverTrigger
  - radix-ui/primitives#packages/react/dialog/src/dialog.tsx:DialogClose
  - radix-ui/primitives#packages/react/popover/src/popover.tsx:PopoverClose
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: eae7391f1f8d
---

# PasswordToggleFieldToggle

[← all components](../../README.md) · 71.5 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title PasswordToggleFieldToggle
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["PasswordToggleFieldToggle"]{0.842, 1.000, 0.800, 0.143, 0.769, 0.572, 0.785, 1.000, 1.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 | 84% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 2 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 1 of 2 | 57%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 79% |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: __scopePasswordToggleField. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Runtime dependencies | Performance | 14% | The component depends on few packages at run time. | The component declares 9 runtime dependencies against a threshold of 3. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Complexity | Code Quality | 60% | No function in the component is too complex to follow. | The most complex function scores 18 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 55% | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/react/password-toggle-field/src/password-toggle-field.tsx:255` | `no-unused-vars` | error | Parameter 'onFocus' is declared but never used. Unused parameters should start with a '_'. |
| `packages/react/password-toggle-field/src/password-toggle-field.tsx:260` | `no-unused-vars` | error | Parameter 'tabIndex' is declared but never used. Unused parameters should start with a '_'. |
| `packages/react/password-toggle-field/src/password-toggle-field.tsx:459` | `no-unused-vars` | error | Parameter 'children' is declared but never used. Unused parameters should start with a '_'. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
Primitive.button  text from prop  ·  aria-controls="(dynamic)"  ·  aria-hidden="(dynamic)"  ·  aria-label="(dynamic)"
└─ children       text from prop  ·  slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **Primitive.button** — Responds to pointer input but not to the keyboard.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Primitive.button | `@radix-ui/react-primitive` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title PasswordToggleFieldToggle
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PasswordToggleFieldToggle: [0.93, 0.50] radius: 8, color: #1a7f37
    Button · playground-vue: [0.82, 0.41]
    DialogTrigger +1 tied: [0.65, 0.53]
    DialogClose +1 tied: [0.53, 0.50]
    CollapsibleTrigger: [0.51, 0.56]
    FormControl: [0.43, 0.45]
    CopyCodeButton: [0.12, 0.26]
    Button · playground-react: [0.11, 0.10]
    FormSubmit: [0.08, 0.56]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [Button · playground-vue](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.25 | 2 | [DialogTrigger](radix-ui-react-dialog-dialogtrigger.md), [PopoverTrigger](radix-ui-react-popover-popovertrigger.md) |
| 0.26 | 2 | [DialogClose](radix-ui-react-dialog-dialogclose.md), [PopoverClose](radix-ui-react-popover-popoverclose.md) |
| 0.26 | 1 | [CollapsibleTrigger](radix-ui-react-collapsible-collapsibletrigger.md) |
| 0.26 | 1 | [FormControl](radix-ui-react-form-formcontrol.md) |
| 0.27 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.27 | 1 | [Button · playground-react](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.27 | 1 | [FormSubmit](radix-ui-react-form-formsubmit.md) |
| 0.27 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.29 | 1 | [ProgressTrackerUIControl](../leboncoin-spark-ios/spark-progresstrackeruicontrol.md) |
| 0.29 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.29 | 1 | [SliderHandleUIControlDeprecated](../leboncoin-spark-ios/spark-sliderhandleuicontroldeprecated.md) |
| 0.29 | 1 | [Button · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) |
| 0.30 | 1 | [ProgressTrackerAccessibilityUIControl](../leboncoin-spark-ios/spark-progresstrackeraccessibilityuicontrol.md) |
| 0.31 | 1 | [CarouselArrow](../tusen-ai-naive-ui/naive-ui-carouselarrow.md) |
| 0.31 | 1 | [TextFieldAddonsUIView](../leboncoin-spark-ios/spark-textfieldaddonsuiview.md) |
| 0.31 | 1 | [OneTimePasswordFieldHiddenInput](radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.31 | 2 | [SparkUITab](../leboncoin-spark-ios/spark-sparkuitab.md), [SparkUIXXX](../leboncoin-spark-ios/spark-snapshots-testing-template-code-sparkuixxx-5040afc4-sparkuixxx.md) |
| 0.32 | 1 | [Toggle](radix-ui-react-toggle-toggle.md) |
| 0.32 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.32 | 1 | [TooltipTrigger](radix-ui-react-tooltip-tooltiptrigger.md) |
| 0.32 | 1 | [SparkUIRadioButton](../leboncoin-spark-ios/spark-sparkuiradiobutton.md) |
| 0.33 | 1 | [FormField](radix-ui-react-form-formfield.md) |
| 0.33 | 1 | [ButtonContainerView](../leboncoin-spark-ios/sparkcomponentbutton-buttoncontainerview.md) |
| 0.33 | 1 | [NzTextCopy](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztextcopy.md) |
| 0.33 | 1 | [Combobox.ClearButton](../leboncoin-spark-web/spark-ui-components-combobox-clearbutton.md) |
| 0.33 | 1 | [ExternalOverlayTrigger](../rhodist-pilot-primitives/repo-storybook-externaloverlaytrigger.md) |
| 0.33 | 1 | [CloseButton](../tailwindlabs-headlessui/headlessui-react-closebutton.md) |
| 0.33 | 1 | [InputGroup.ClearButton](../leboncoin-spark-web/spark-ui-components-inputgroup-clearbutton.md) |
| 0.33 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |
| 0.34 | 1 | [CheckboxUIView](../leboncoin-spark-ios/spark-checkboxuiview.md) |
| 0.34 | 1 | [MenuTrigger](../acme-design-system/fixture-feature-barrel-compound-menutrigger.md) |
| 0.34 | 1 | [Button · @fixture/feature-react-composition](../acme-design-system/fixture-feature-react-composition-button.md) |
| 0.34 | 1 | [ToolbarButton](radix-ui-react-toolbar-toolbarbutton.md) |
| 0.34 | 1 | [MicroAnimationContentUIView](../leboncoin-spark-ios/spark-microanimationcontentuiview.md) |
| 0.34 | 1 | [FormMessage](radix-ui-react-form-formmessage.md) |
| 0.34 | 1 | [SparkUICheckbox](../leboncoin-spark-ios/spark-sparkuicheckbox.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/password-toggle-field/src/password-toggle-field.tsx`
- Read on 2026-12-02
- Fingerprint `eae7391f1f8d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
