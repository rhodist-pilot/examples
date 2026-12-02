---
component: leboncoin/spark-web#packages/components/src/popover/PopoverContent.tsx:Popover.Content
name: Popover.Content
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 77.21
dimensions:
  accessibility: 1
  api-design: 0.8333
  code-quality: 1
  composition: 0.75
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
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/popover/PopoverAnchor.tsx:Popover.Anchor
  - leboncoin/spark-web#packages/components/src/popover/PopoverTrigger.tsx:Popover.Trigger
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxPopover.tsx:Combobox.Popover
  - leboncoin/spark-web#packages/components/src/input/InputAddon.tsx:InputAddon
  - leboncoin/spark-web#packages/components/src/alert-dialog/AlertDialogOverlay.tsx:AlertDialog.Overlay
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 69d721ebe0f2
---

# Popover.Content

[← all components](../../README.md) · 77.2 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Popover.Content
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Popover.Content"]{1.000, 1.000, 0.833, 0.563, 0.700, 0.167, 1.000, 0.635, 1.000, 0.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 1 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 32% | The component delivers 211.5 KB of code from outside its repository, most of it from @floating-ui/core, @floating-ui/dom, tslib. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
RadixPopover.Content  text from prop  ·  aria-labelledby="(dynamic)"
└─ children           text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| RadixPopover.Content | `radix-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [A11yPopover](spark-a11ypopover.md) | 52.9 |
| [MobileNav](../huntabyte-bits-ui/docs-mobilenav.md) | 53.5 |
| [PopoverContent](../huntabyte-bits-ui/docs-popovercontent.md) | 54.5 |
| [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-popover-page-page.md) | 57.5 |
| [PopoverDemoTransition](../huntabyte-bits-ui/docs-popoverdemotransition.md) | 57.5 |
| [PopoverDemo](../huntabyte-bits-ui/docs-popoverdemo.md) | 58.3 |
| [PopoverDemoOverlay](../huntabyte-bits-ui/docs-popoverdemooverlay.md) | 58.3 |
| [SubCommand](../huntabyte-bits-ui/docs-subcommand.md) | 61.5 |
| [PopoverDemoHover](../huntabyte-bits-ui/docs-popoverdemohover.md) | 62.3 |
| [TextSelectionLayerTest](../sveltejs-kit/tests-textselectionlayertest.md) | 64.5 |
| [PropCopy](../huntabyte-bits-ui/docs-propcopy.md) | 64.9 |
| [DataAttrsValueContent](../huntabyte-bits-ui/docs-dataattrsvaluecontent.md) | 65.1 |
| [PropsTypeContent](../huntabyte-bits-ui/docs-propstypecontent.md) | 65.1 |
| [RadioGroupPopoverTest](../sveltejs-kit/tests-radiogrouppopovertest.md) | 66.5 |
| [PopoverEditorToolbarTest](../sveltejs-kit/tests-popovereditortoolbartest.md) | 69.5 |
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

## How it compares

```mermaid
quadrantChart
    title Popover.Content
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Popover.Content: [0.93, 0.50] radius: 8, color: #1a7f37
    Popover.Anchor +1 tied: [0.82, 0.33]
    Combobox.Popover: [0.58, 0.36]
    InputAddon: [0.25, 0.36]
    AlertDialog.Overlay +14 tied: [0.21, 0.23]
    Accordion.ItemTrigger: [0.13, 0.56]
    Badge +1 tied: [0.12, 0.10]
    Popover.CloseButton: [0.11, 0.39]
    Slot: [0.08, 0.29]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.04 | 2 | [Popover.Anchor](spark-ui-components-popover-anchor.md), [Popover.Trigger](spark-ui-components-popover-trigger.md) |
| 0.08 | 1 | [Combobox.Popover](spark-ui-components-combobox-popover.md) |
| 0.13 | 1 | [InputAddon](spark-ui-components-inputaddon.md) |
| 0.14 | 15 | [AlertDialog.Overlay](spark-ui-components-alertdialog-overlay.md), [AlertDialog.Title](spark-ui-components-alertdialog-title.md), [Chip.LeadingIcon](spark-ui-components-chip-leadingicon.md), [Chip.TrailingIcon](spark-ui-components-chip-trailingicon.md), [Dialog.Overlay](spark-ui-components-dialog-overlay.md), [Dialog.Title](spark-ui-components-dialog-title.md) and 9 more |
| 0.15 | 1 | [Accordion.ItemTrigger](spark-ui-components-accordion-itemtrigger.md) |
| 0.15 | 2 | [Badge](spark-ui-components-badge.md), [Kbd](spark-ui-components-kbd.md) |
| 0.15 | 1 | [Popover.CloseButton](spark-ui-components-popover-closebutton.md) |
| 0.16 | 1 | [Slot](spark-ui-components-slot.md) |
| 0.17 | 2 | [FormField.Label](spark-ui-components-formfield-label.md), [Slider.Label](spark-ui-components-slider-label.md) |
| 0.17 | 1 | [Accordion.ItemHeader](spark-ui-components-accordion-itemheader.md) |
| 0.18 | 2 | [InputGroup.LeadingAddon](spark-ui-components-inputgroup-leadingaddon.md), [InputGroup.TrailingAddon](spark-ui-components-inputgroup-trailingaddon.md) |
| 0.18 | 1 | [Typography.Paragraph](../ant-design-ant-design/antd-typography-paragraph.md) |
| 0.18 | 4 | [AlertDialog.Description](spark-ui-components-alertdialog-description.md), [CheckboxIndicator](spark-ui-components-checkboxindicator.md), [Dialog.Description](spark-ui-components-dialog-description.md), [Drawer.Description](spark-ui-components-drawer-description.md) |
| 0.18 | 3 | [Combobox.Group](spark-ui-components-combobox-group.md), [Dropdown.Group](spark-ui-components-dropdown-group.md), [Select.Group](spark-ui-components-select-group.md) |
| 0.18 | 1 | [Typography.Link](../ant-design-ant-design/antd-typography-link.md) |
| 0.18 | 2 | [Accordion.Item](spark-ui-components-accordion-item.md), [Accordion.ItemContent](spark-ui-components-accordion-itemcontent.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 15. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/popover/PopoverContent.tsx`
- Read on 2026-12-02
- Fingerprint `69d721ebe0f2`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
