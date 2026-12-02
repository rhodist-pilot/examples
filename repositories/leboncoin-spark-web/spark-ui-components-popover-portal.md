---
component: leboncoin/spark-web#packages/components/src/popover/PopoverPortal.tsx:Popover.Portal
name: Popover.Portal
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 70.47
dimensions:
  accessibility: null
  api-design: 0.4
  code-quality: 1
  composition: 1
  dependencies: 0.6354
  documentation: 0.5625
  i18n: 1
  performance: 0.1667
  resilience: 0
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - peer-dependency-correctness
  - required-input-defaults
  - small-dependency-tree
  - tree-shakability
  - typed-inputs
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxPortal.tsx:Combobox.Portal
  - leboncoin/spark-web#packages/components/src/dropdown/DropdownPortal.tsx:Dropdown.Portal
  - leboncoin/spark-web#packages/components/src/circular-meter/CircularMeterValue.tsx:CircularMeter.Value
  - leboncoin/spark-web#packages/components/src/progress/ProgressValue.tsx:Progress.Value
  - leboncoin/spark-web#packages/components/src/meter/MeterValue.tsx:Meter.Value
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 13d3c1eb7d1b
---

# Popover.Portal

[← all components](../../README.md) · 70.5 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Popover.Portal
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Popover.Portal"]{1.000, 0.400, 0.563, 0.700, 0.167, 1.000, 0.635, 1.000, 0.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 40%, below threshold |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 1 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'children', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: children. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 32% | The component delivers 208.1 KB of code from outside its repository, most of it from @floating-ui/core, @floating-ui/dom, tslib. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
RadixPopover.Portal  text from prop
└─ children          text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| RadixPopover.Portal | `radix-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [A11yPopover](spark-a11ypopover.md) | 52.9 |
| [MobileNav](../huntabyte-bits-ui/docs-mobilenav.md) | 53.5 |
| [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-popover-page-page.md) | 57.5 |
| [PopoverDemoTransition](../huntabyte-bits-ui/docs-popoverdemotransition.md) | 57.5 |
| [PopoverDemo](../huntabyte-bits-ui/docs-popoverdemo.md) | 58.3 |
| [PopoverDemoOverlay](../huntabyte-bits-ui/docs-popoverdemooverlay.md) | 58.3 |
| [SubCommand](../huntabyte-bits-ui/docs-subcommand.md) | 61.5 |
| [PopoverDemoHover](../huntabyte-bits-ui/docs-popoverdemohover.md) | 62.3 |
| [TextSelectionLayerTest](../sveltejs-kit/tests-textselectionlayertest.md) | 64.5 |
| [TooltipPopoverTest](../sveltejs-kit/tests-tooltippopovertest.md) | 69.6 |
| [DialogIntegrationTest](../sveltejs-kit/tests-dialogintegrationtest.md) | 70.2 |
| [PopoverMultipleTriggersTest](../sveltejs-kit/tests-popovermultipletriggerstest.md) | 70.2 |
| [PopoverScrollJitterTest](../sveltejs-kit/tests-popoverscrolljittertest.md) | 70.2 |
| [PopoverSiblingsTest](../sveltejs-kit/tests-popoversiblingstest.md) | 70.2 |
| [BitsConfigDirectionTest](../sveltejs-kit/tests-bitsconfigdirectiontest.md) | 70.3 |
| [ContextMenuIntegrationTest](../sveltejs-kit/tests-contextmenuintegrationtest.md) | 70.6 |
| [PopoverHoverTest](../sveltejs-kit/tests-popoverhovertest.md) | 70.8 |
| [PopoverTest](../sveltejs-kit/tests-popovertest.md) | 71.7 |
| [PopoverForceMountTest](../sveltejs-kit/tests-popoverforcemounttest.md) | 72.0 |
| [PopoverHiddenTriggerTabsTest](../sveltejs-kit/tests-popoverhiddentriggertabstest.md) | 72.3 |
| [PopoverOverlayTest](../sveltejs-kit/tests-popoveroverlaytest.md) | 73.6 |
| [ParentOutroTest](../sveltejs-kit/tests-parentoutrotest.md) | 75.3 |
| [PopoverHideWhenDetachedTest](../sveltejs-kit/tests-popoverhidewhendetachedtest.md) | 75.6 |

## Measures the same as

Rhodist measured this component as identical to 2 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [Combobox.Portal](spark-ui-components-combobox-portal.md) | identical |
| [Dropdown.Portal](spark-ui-components-dropdown-portal.md) | identical |

## How it compares

```mermaid
quadrantChart
    title Popover.Portal
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Popover.Portal +2 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    CircularMeter.Value +1 tied: [0.82, 0.47]
    Meter.Value: [0.72, 0.63]
    InputIcon: [0.69, 0.58]
    Menu.Submenu: [0.42, 0.90]
    Combobox.LeadingIcon +7 tied: [0.14, 0.43]
    IdProvider +2 tied: [0.11, 0.22]
    MainTreeProvider: [0.08, 0.59]
    PressResponder: [0.08, 0.53]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 2 | [Combobox.Portal](spark-ui-components-combobox-portal.md), [Dropdown.Portal](spark-ui-components-dropdown-portal.md) |
| 0.07 | 2 | [CircularMeter.Value](spark-ui-components-circularmeter-value.md), [Progress.Value](spark-ui-components-progress-value.md) |
| 0.07 | 1 | [Meter.Value](spark-ui-components-meter-value.md) |
| 0.07 | 1 | [InputIcon](spark-ui-components-inputicon.md) |
| 0.09 | 1 | [Menu.Submenu](spark-ui-components-menu-submenu.md) |
| 0.11 | 8 | [Combobox.LeadingIcon](spark-ui-components-combobox-leadingicon.md), [ComboboxGroupProvider](spark-ui-components-comboboxgroupprovider.md), [Dropdown.LeadingIcon](spark-ui-components-dropdown-leadingicon.md), [DropdownGroupProvider](spark-ui-components-dropdowngroupprovider.md), [Select.LeadingIcon](spark-ui-components-select-leadingicon.md), [SelectGroupProvider](spark-ui-components-selectgroupprovider.md) and 2 more |
| 0.11 | 3 | [IdProvider](../tailwindlabs-headlessui/headlessui-react-idprovider.md), [PopoverProvider](spark-ui-components-popoverprovider.md), [PrimitiveNode](../rhodist-pilot-primitives/repo-ssr-testing-primitivenode.md) |
| 0.12 | 1 | [MainTreeProvider](../tailwindlabs-headlessui/headlessui-react-maintreeprovider.md) |
| 0.12 | 1 | [PressResponder](../adobe-react-spectrum/react-aria-interactions-pressresponder.md) |
| 0.12 | 1 | [FocusableProvider](../adobe-react-spectrum/react-aria-interactions-focusableprovider.md) |
| 0.12 | 4 | [Menu.Group](spark-ui-components-menu-group.md), [Menu.Portal](spark-ui-components-menu-portal.md), [Menu.Positioner](spark-ui-components-menu-positioner.md), [Menu.RadioGroup](spark-ui-components-menu-radiogroup.md) |
| 0.13 | 1 | [ToastProvider](spark-ui-components-toastprovider.md) |
| 0.14 | 3 | [ClearPressResponder](../adobe-react-spectrum/react-aria-interactions-clearpressresponder.md), [FormFieldProvider](spark-ui-components-formfieldprovider.md), [RadioGroupProvider](spark-ui-components-radiogroupprovider.md) |
| 0.15 | 1 | [MotionWrapper](../ant-design-ant-design/antd-motionwrapper.md) |
| 0.15 | 1 | [Typography.Paragraph](../ant-design-ant-design/antd-typography-paragraph.md) |
| 0.15 | 2 | [DirectionProvider](../radix-ui-primitives/radix-ui-react-direction-directionprovider.md), [FocusScopeBranchProvider](../radix-ui-primitives/radix-ui-react-focus-scope-focusscopebranchprovider.md) |
| 0.15 | 1 | [SizeContextProvider](../ant-design-ant-design/antd-sizecontextprovider.md) |
| 0.15 | 1 | [DisabledContextProvider](../ant-design-ant-design/antd-disabledcontextprovider.md) |
| 0.15 | 2 | [Meter.Label](spark-ui-components-meter-label.md), [Progress.Label](spark-ui-components-progress-label.md) |
| 0.15 | 1 | [Typography.Link](../ant-design-ant-design/antd-typography-link.md) |
| 0.16 | 1 | [TableCaption](../huntabyte-bits-ui/docs-tablecaption.md) |
| 0.16 | 1 | [PurePanel](../ant-design-ant-design/antd-components-popover-purepanel-purepanel.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/popover/PopoverPortal.tsx`
- Read on 2026-12-02
- Fingerprint `13d3c1eb7d1b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
