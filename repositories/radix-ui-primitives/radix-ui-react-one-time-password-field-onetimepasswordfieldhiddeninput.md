---
component: radix-ui/primitives#packages/react/one-time-password-field/src/one-time-password-field.tsx:OneTimePasswordFieldHiddenInput
name: OneTimePasswordFieldHiddenInput
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 0.2.1
score: 68.41
dimensions:
  accessibility: 0.6667
  api-design: 0.8
  code-quality: 0.6853
  composition: 0.375
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.8462
  resilience: 0
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: null
findings: 15
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - few-todos
  - input-defaults
  - input-documentation
  - keyboard-operability
  - null-tolerance
  - simple-functions
  - small-files
  - ssr-compatibility
  - state-coverage
  - usage-examples
  - visual-regression-baseline
similar:
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/close-button/close-button.tsx:CloseButton
  - radix-ui/primitives#packages/react/form/src/form.tsx:FormControl
  - radix-ui/primitives#packages/react/menu/src/menu.tsx:MenuItem
  - ant-design/ant-design#components/steps/index.tsx:Steps
  - ant-design/ant-design#components/date-picker/PickerButton.tsx:PickerButton
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 2c02320ca117
---

# OneTimePasswordFieldHiddenInput

[← all components](../../README.md) · 68.4 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title OneTimePasswordFieldHiddenInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["OneTimePasswordFieldHiddenInput"]{0.667, 1.000, 0.800, 0.143, 0.800, 0.846, 0.685, 1.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 3 | 67%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 2 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 4 of 5 | 85% |
| Code Quality | 0.08 | 70% | 5 of 8 | 69%, below threshold |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 12 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: __scopeOneTimePasswordField. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 59 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Deferred work | Code Quality | 20% | The component's source records little deferred work in comments. | Resolve or file issues for the 4 TODO/FIXME/HACK comment(s). Deferred work belongs in the issue tracker, not the source. |
| File size | Code Quality | 21% | The component is small enough to read in one sitting. | The component is 774 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/react/one-time-password-field/src/one-time-password-field.tsx:476` | `jsx-a11y/no-autofocus` | error | The `autoFocus` attribute is found here, which can cause usability issues for sighted and non-sighted users. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
input
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **input** — Rhodist could not tell what kind of element \<input> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title OneTimePasswordFieldHiddenInput
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    OneTimePasswordFieldHiddenInput: [0.93, 0.50] radius: 8, color: #1a7f37
    CloseButton: [0.82, 0.31]
    FormControl: [0.52, 0.58]
    MenuItem: [0.37, 0.29]
    Steps: [0.31, 0.41]
    PickerButton: [0.11, 0.55]
    PanelPresets: [0.11, 0.10]
    AlertDialogAction +33 tied: [0.08, 0.61]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.12 | 1 | [CloseButton](../tailwindlabs-headlessui/headlessui-react-closebutton.md) |
| 0.15 | 1 | [FormControl](radix-ui-react-form-formcontrol.md) |
| 0.16 | 1 | [MenuItem](radix-ui-react-menu-menuitem.md) |
| 0.17 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.19 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.19 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.19 | 34 | [AlertDialogAction](radix-ui-react-alert-dialog-alertdialogaction.md), [AlertDialogCancel](radix-ui-react-alert-dialog-alertdialogcancel.md), [AlertDialogDescription](radix-ui-react-alert-dialog-alertdialogdescription.md), [AlertDialogOverlay](radix-ui-react-alert-dialog-alertdialogoverlay.md), [AlertDialogTitle](radix-ui-react-alert-dialog-alertdialogtitle.md), [AlertDialogTrigger](radix-ui-react-alert-dialog-alertdialogtrigger.md) and 28 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 34. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/one-time-password-field/src/one-time-password-field.tsx`
- Read on 2026-12-02
- Fingerprint `2c02320ca117`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
