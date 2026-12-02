---
component: leboncoin/spark-web#packages/components/src/card/Type.tsx:Card.Type
name: Card.Type
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 87.52
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 1
  composition: 1
  dependencies: 0.6354
  documentation: 0.8125
  i18n: 1
  performance: 0.7385
  resilience: 1
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: 1
findings: 8
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - huntabyte/bits-ui#docs/src/lib/components/page-header/page-header.svelte:PageHeader
  - leboncoin/spark-web#packages/components/src/alert-dialog/AlertDialogFooter.tsx:AlertDialog.Footer
  - leboncoin/spark-web#packages/components/src/alert-dialog/AlertDialogHeader.tsx:AlertDialog.Header
  - leboncoin/spark-web#packages/components/src/dialog/DialogFooter.tsx:Dialog.Footer
  - leboncoin/spark-web#packages/components/src/dialog/DialogHeader.tsx:Dialog.Header
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: a5442441597f
---

# Card.Type

[← all components](../../README.md) · 87.5 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Card.Type
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Card.Type"]{1.000, 0.800, 0.813, 0.740, 0.739, 1.000, 0.635, 1.000, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 6 of 7 | 81% |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 3 of 5 | 74% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
header       text from prop
└─ children  text from prop  ·  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Card.Type
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Card.Type: [0.93, 0.50] radius: 8, color: #1a7f37
    PageHeader: [0.82, 0.10]
    AlertDialog.Footer +4 tied: [0.32, 0.40]
    Menu.Submenu: [0.26, 0.48]
    Carousel.Controls: [0.22, 0.45]
    Popover.Header: [0.15, 0.40]
    A11yKbd: [0.10, 0.13]
    FocusableProvider: [0.09, 0.29]
    PressResponder: [0.08, 0.32]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.18 | 1 | [PageHeader](../huntabyte-bits-ui/docs-pageheader.md) |
| 0.21 | 5 | [AlertDialog.Footer](spark-ui-components-alertdialog-footer.md), [AlertDialog.Header](spark-ui-components-alertdialog-header.md), [Dialog.Footer](spark-ui-components-dialog-footer.md), [Dialog.Header](spark-ui-components-dialog-header.md), [Drawer.Header](spark-ui-components-drawer-header.md) |
| 0.21 | 1 | [Menu.Submenu](spark-ui-components-menu-submenu.md) |
| 0.21 | 1 | [Carousel.Controls](spark-ui-components-carousel-controls.md) |
| 0.22 | 1 | [Popover.Header](spark-ui-components-popover-header.md) |
| 0.22 | 1 | [A11yKbd](spark-a11ykbd.md) |
| 0.22 | 1 | [FocusableProvider](../adobe-react-spectrum/react-aria-interactions-focusableprovider.md) |
| 0.22 | 1 | [PressResponder](../adobe-react-spectrum/react-aria-interactions-pressresponder.md) |
| 0.23 | 3 | [Combobox.Portal](spark-ui-components-combobox-portal.md), [Dropdown.Portal](spark-ui-components-dropdown-portal.md), [Popover.Portal](spark-ui-components-popover-portal.md) |
| 0.23 | 1 | [A11yTag](spark-a11ytag.md) |
| 0.23 | 1 | [A11ySwitch](spark-a11yswitch.md) |
| 0.23 | 1 | [ToastProvider](spark-ui-components-toastprovider.md) |
| 0.24 | 1 | [Meter.Value](spark-ui-components-meter-value.md) |
| 0.24 | 2 | [CircularMeter.Value](spark-ui-components-circularmeter-value.md), [Progress.Value](spark-ui-components-progress-value.md) |
| 0.24 | 3 | [ClearPressResponder](../adobe-react-spectrum/react-aria-interactions-clearpressresponder.md), [FormFieldProvider](spark-ui-components-formfieldprovider.md), [RadioGroupProvider](spark-ui-components-radiogroupprovider.md) |
| 0.24 | 1 | [A11yDivider](spark-a11ydivider.md) |
| 0.24 | 1 | [A11yChip](spark-a11ychip.md) |
| 0.24 | 1 | [MotionWrapper](../ant-design-ant-design/antd-motionwrapper.md) |
| 0.24 | 1 | [SizeContextProvider](../ant-design-ant-design/antd-sizecontextprovider.md) |
| 0.24 | 1 | [DisabledContextProvider](../ant-design-ant-design/antd-disabledcontextprovider.md) |
| 0.24 | 2 | [DirectionProvider](../radix-ui-primitives/radix-ui-react-direction-directionprovider.md), [FocusScopeBranchProvider](../radix-ui-primitives/radix-ui-react-focus-scope-focusscopebranchprovider.md) |
| 0.24 | 1 | [InputIcon](spark-ui-components-inputicon.md) |
| 0.24 | 1 | [A11yToast](spark-a11ytoast.md) |
| 0.24 | 1 | [CircularMeter.Content](spark-ui-components-circularmeter-content.md) |
| 0.24 | 2 | [AnimatedButtons](spark-animatedbuttons.md), [Carousel.Viewport](spark-ui-components-carousel-viewport.md) |
| 0.24 | 1 | [NavBottom](../ng-zorro-ng-zorro-antd/ng-zorro-antd-navbottom.md) |
| 0.24 | 1 | [ScrollingList.Controls](spark-ui-components-scrollinglist-controls.md) |
| 0.25 | 1 | [PortalConsumer](../huntabyte-bits-ui/bits-ui-portalconsumer.md) |
| 0.25 | 1 | [Icon](spark-ui-components-icon.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/card/Type.tsx`
- Read on 2026-12-02
- Fingerprint `a5442441597f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
