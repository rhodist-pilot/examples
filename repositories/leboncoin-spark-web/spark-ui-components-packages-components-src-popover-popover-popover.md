---
component: leboncoin/spark-web#packages/components/src/popover/Popover.tsx:Popover
name: Popover
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 83
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 1
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.5625
  i18n: 1
  performance: 0.697
  resilience: 1
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 10
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/pagination/Pagination.tsx:Pagination
  - leboncoin/spark-web#packages/components/src/combobox/Combobox.tsx:Combobox
  - leboncoin/spark-web#packages/components/src/dropdown/Dropdown.tsx:Dropdown
  - leboncoin/spark-web#packages/components/src/card/Card.tsx:Card
  - leboncoin/spark-web#packages/components/src/menu/Menu.tsx:Menu
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 4c5e67f2b666
---

# Popover

[← all components](../../README.md) · 83.0 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Popover
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Popover"]{1.000, 0.800, 0.563, 0.700, 0.697, 1.000, 0.635, 1.000, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: intent. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
PopoverProvider
└─ RadixPopover.Root  text from prop
   └─ children        text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [PopoverProvider](spark-ui-components-popoverprovider.md) | `./PopoverContext` | 72.5 |
| RadixPopover.Root | `radix-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Popover
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Popover · spark-ui/components: [0.93, 0.50] radius: 8, color: #1a7f37
    Pagination: [0.82, 0.34]
    Combobox +1 tied: [0.62, 0.24]
    Card: [0.45, 0.55]
    Menu · spark-ui/components: [0.40, 0.54]
    Carousel: [0.25, 0.32]
    TableRootWrapper: [0.16, 0.18]
    Select: [0.14, 0.29]
    Toast: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.12 | 1 | [Pagination](spark-ui-components-pagination.md) |
| 0.14 | 2 | [Combobox](spark-ui-components-combobox.md), [Dropdown](spark-ui-components-dropdown.md) |
| 0.16 | 1 | [Card](spark-ui-components-card.md) |
| 0.16 | 1 | [Menu · @spark-ui/components](spark-ui-components-menu.md) |
| 0.18 | 1 | [Carousel](spark-ui-components-carousel.md) |
| 0.19 | 1 | [TableRootWrapper](spark-ui-components-tablerootwrapper.md) |
| 0.19 | 1 | [Select](spark-ui-components-select.md) |
| 0.20 | 1 | [Toast](spark-ui-components-toast.md) |
| 0.20 | 1 | [TextareaGroup](spark-ui-components-textareagroup.md) |
| 0.20 | 3 | [ContextMenu](../radix-ui-primitives/radix-ui-react-context-menu-contextmenu.md), [DropdownMenu](../radix-ui-primitives/radix-ui-react-dropdown-menu-dropdownmenu.md), [HoverCard](../radix-ui-primitives/radix-ui-react-hover-card-hovercard.md) |
| 0.20 | 1 | [Collapsible](../radix-ui-primitives/radix-ui-react-collapsible-collapsible.md) |
| 0.20 | 1 | [NzTreeView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-components-tree-view-tree-view-nztreeview.md) |
| 0.20 | 1 | [Menu · @radix-ui/react-menu](../radix-ui-primitives/radix-ui-react-menu-menu.md) |
| 0.20 | 4 | [ContextMenuSub](../radix-ui-primitives/radix-ui-react-context-menu-contextmenusub.md), [DropdownMenuSub](../radix-ui-primitives/radix-ui-react-dropdown-menu-dropdownmenusub.md), [MenubarSub](../radix-ui-primitives/radix-ui-react-menubar-menubarsub.md), [MenuSub](../radix-ui-primitives/radix-ui-react-menu-menusub.md) |
| 0.20 | 1 | [NzGraphEdge](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzgraphedge.md) |
| 0.21 | 1 | [PasswordToggleField](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefield.md) |
| 0.21 | 1 | [NzLayout](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlayout.md) |
| 0.21 | 4 | [Menu.Group](spark-ui-components-menu-group.md), [Menu.Portal](spark-ui-components-menu-portal.md), [Menu.Positioner](spark-ui-components-menu-positioner.md), [Menu.RadioGroup](spark-ui-components-menu-radiogroup.md) |
| 0.21 | 1 | [Layout](../ant-design-ant-design/antd-layout.md) |
| 0.21 | 1 | [Tooltip](../radix-ui-primitives/radix-ui-react-tooltip-tooltip.md) |
| 0.22 | 1 | [Accordion](../radix-ui-primitives/radix-ui-react-accordion-accordion.md) |
| 0.22 | 1 | [AlertDialog](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialog.md) |
| 0.22 | 1 | [Skeleton](spark-ui-components-skeleton.md) |
| 0.22 | 1 | [LinkBox](spark-ui-components-linkbox.md) |
| 0.22 | 1 | [TextLink](spark-ui-components-textlink.md) |
| 0.22 | 1 | [Root](spark-ui-components-root.md) |
| 0.22 | 1 | [Menu · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-menu.md) |
| 0.22 | 1 | [Typography.Paragraph](../ant-design-ant-design/antd-typography-paragraph.md) |
| 0.22 | 1 | [Typography.Link](../ant-design-ant-design/antd-typography-link.md) |
| 0.23 | 1 | [NzSpaceCompact](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzspacecompact.md) |
| 0.23 | 1 | [Popover · @radix-ui/react-popover](../radix-ui-primitives/radix-ui-react-popover-popover.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/popover/Popover.tsx`
- Read on 2026-12-02
- Fingerprint `4c5e67f2b666`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
