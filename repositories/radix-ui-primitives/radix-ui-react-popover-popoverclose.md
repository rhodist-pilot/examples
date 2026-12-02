---
component: radix-ui/primitives#packages/react/popover/src/popover.tsx:PopoverClose
name: PopoverClose
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 1.3.1
score: 73.63
dimensions:
  accessibility: 0.8125
  api-design: 0.8
  code-quality: 0.9202
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.8462
  resilience: 0
  security: 1
  testing: 0.7692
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
  - keyboard-operability
  - null-tolerance
  - small-files
  - state-coverage
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/dialog/src/dialog.tsx:DialogClose
  - radix-ui/primitives#packages/react/dialog/src/dialog.tsx:DialogTrigger
  - radix-ui/primitives#packages/react/popover/src/popover.tsx:PopoverTrigger
  - tailwindlabs/headlessui#playgrounds/react/components/button.tsx:Button
  - huntabyte/bits-ui#docs/src/lib/components/copy-code-button.svelte:CopyCodeButton
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: ef7e4efa172b
---

# PopoverClose

[← all components](../../README.md) · 73.6 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title PopoverClose
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["PopoverClose"]{0.813, 1.000, 0.800, 0.071, 0.769, 0.846, 0.920, 1.000, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 5 | 81% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 4 of 5 | 85% |
| Code Quality | 0.08 | 70% | 7 of 8 | 92% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 15 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: __scopePopover. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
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

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Primitive.button
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **Primitive.button** — Responds to pointer input but not to the keyboard.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Primitive.button | `@radix-ui/react-primitive` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [DialogClose](radix-ui-react-dialog-dialogclose.md) | identical |

## How it compares

```mermaid
quadrantChart
    title PopoverClose
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PopoverClose +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    DialogTrigger +1 tied: [0.82, 0.53]
    Button · playground-react: [0.64, 0.10]
    CopyCodeButton: [0.31, 0.11]
    AddButton: [0.26, 0.19]
    CollapsibleTrigger: [0.26, 0.55]
    ProgressTrackerAccessibilityUIControl: [0.19, 0.55]
    Button · playground-vue: [0.13, 0.48]
    Button · docs: [0.08, 0.18]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [DialogClose](radix-ui-react-dialog-dialogclose.md) |
| 0.17 | 2 | [DialogTrigger](radix-ui-react-dialog-dialogtrigger.md), [PopoverTrigger](radix-ui-react-popover-popovertrigger.md) |
| 0.19 | 1 | [Button · playground-react](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.22 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.22 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.22 | 1 | [CollapsibleTrigger](radix-ui-react-collapsible-collapsibletrigger.md) |
| 0.23 | 1 | [ProgressTrackerAccessibilityUIControl](../leboncoin-spark-ios/spark-progresstrackeraccessibilityuicontrol.md) |
| 0.23 | 1 | [Button · playground-vue](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.24 | 1 | [Button · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) |
| 0.24 | 1 | [OneTimePasswordFieldHiddenInput](radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.26 | 1 | [FormSubmit](radix-ui-react-form-formsubmit.md) |
| 0.26 | 1 | [TooltipTrigger](radix-ui-react-tooltip-tooltiptrigger.md) |
| 0.26 | 1 | [PasswordToggleFieldToggle](radix-ui-react-password-toggle-field-passwordtogglefieldtoggle.md) |
| 0.26 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.27 | 1 | [CloseButton](../tailwindlabs-headlessui/headlessui-react-closebutton.md) |
| 0.27 | 1 | [Toggle](radix-ui-react-toggle-toggle.md) |
| 0.28 | 1 | [Combobox.ClearButton](../leboncoin-spark-web/spark-ui-components-combobox-clearbutton.md) |
| 0.28 | 1 | [ToastClose](radix-ui-react-toast-toastclose.md) |
| 0.28 | 1 | [AvatarImage](radix-ui-react-avatar-avatarimage.md) |
| 0.28 | 1 | [InputGroup.ClearButton](../leboncoin-spark-web/spark-ui-components-inputgroup-clearbutton.md) |
| 0.28 | 1 | [FormControl](radix-ui-react-form-formcontrol.md) |
| 0.28 | 2 | [PopoverAnchor](radix-ui-react-popover-popoveranchor.md), [PopoverArrow](radix-ui-react-popover-popoverarrow.md) |
| 0.29 | 1 | [ProgressTrackerUIControl](../leboncoin-spark-ios/spark-progresstrackeruicontrol.md) |
| 0.29 | 1 | [DialogOverlay](radix-ui-react-dialog-dialogoverlay.md) |
| 0.29 | 1 | [SliderHandleUIControlDeprecated](../leboncoin-spark-ios/spark-sliderhandleuicontroldeprecated.md) |
| 0.29 | 1 | [TooltipPanel](../tailwindlabs-headlessui/headlessui-react-tooltippanel.md) |
| 0.29 | 1 | [ToolbarButton](radix-ui-react-toolbar-toolbarbutton.md) |
| 0.29 | 1 | [TooltipArrow](radix-ui-react-tooltip-tooltiparrow.md) |
| 0.29 | 2 | [DialogContent](radix-ui-react-dialog-dialogcontent.md), [PopoverContent](radix-ui-react-popover-popovercontent.md) |
| 0.29 | 1 | [DisclosurePanel](../tailwindlabs-headlessui/headlessui-react-disclosurepanel.md) |
| 0.29 | 1 | [MenuItem](radix-ui-react-menu-menuitem.md) |
| 0.29 | 1 | [DialogBackdrop](../tailwindlabs-headlessui/headlessui-react-dialogbackdrop.md) |
| 0.29 | 1 | [DialogPanel](../tailwindlabs-headlessui/headlessui-react-dialogpanel.md) |
| 0.29 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |
| 0.29 | 1 | [TooltipContent](radix-ui-react-tooltip-tooltipcontent.md) |
| 0.30 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.30 | 1 | [NzTextCopy](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztextcopy.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/popover/src/popover.tsx`
- Read on 2026-12-02
- Fingerprint `ef7e4efa172b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
