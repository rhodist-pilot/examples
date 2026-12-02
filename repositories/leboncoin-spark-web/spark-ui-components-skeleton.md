---
component: leboncoin/spark-web#packages/components/src/skeleton/Skeleton.tsx:Skeleton
name: Skeleton
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 80.03
dimensions:
  accessibility: 0.6667
  api-design: 0.7
  code-quality: 0.9474
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.8125
  i18n: 1
  performance: 0.7315
  resilience: 0.5
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - peer-dependency-correctness
  - semantic-elements
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/popover/Popover.tsx:Popover
  - leboncoin/spark-web#packages/components/src/pagination/Pagination.tsx:Pagination
  - leboncoin/spark-web#packages/components/src/card/Card.tsx:Card
  - leboncoin/spark-web#packages/components/src/combobox/Combobox.tsx:Combobox
  - leboncoin/spark-web#packages/components/src/dropdown/Dropdown.tsx:Dropdown
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 20697c7cdf52
---

# Skeleton

[← all components](../../README.md) · 80.0 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Skeleton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Skeleton"]{0.667, 1.000, 0.700, 0.813, 0.700, 0.732, 0.947, 0.635, 1.000, 0.500, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 3 | 67%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 70% |
| Documentation | 0.10 | 70% | 6 of 7 | 81% |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 3 of 5 | 73% |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div                text from prop  ·  role="presentation"
├─ children        text from prop  ·  slot: default
└─ VisuallyHidden  text from prop  ·  when label is true
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [VisuallyHidden](spark-ui-components-visuallyhidden.md) | `../visually-hidden` | 64.7 |

## How it compares

```mermaid
quadrantChart
    title Skeleton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Skeleton: [0.93, 0.50] radius: 8, color: #1a7f37
    Popover: [0.82, 0.60]
    Pagination: [0.80, 0.35]
    Card: [0.44, 0.67]
    Combobox +1 tied: [0.37, 0.19]
    Menu · spark-ui/components: [0.19, 0.65]
    Carousel: [0.16, 0.31]
    Layout: [0.16, 0.54]
    TableRootWrapper: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [Popover](spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.22 | 1 | [Pagination](spark-ui-components-pagination.md) |
| 0.25 | 1 | [Card](spark-ui-components-card.md) |
| 0.25 | 2 | [Combobox](spark-ui-components-combobox.md), [Dropdown](spark-ui-components-dropdown.md) |
| 0.27 | 1 | [Menu · @spark-ui/components](spark-ui-components-menu.md) |
| 0.27 | 1 | [Carousel](spark-ui-components-carousel.md) |
| 0.27 | 1 | [Layout](../ant-design-ant-design/antd-layout.md) |
| 0.27 | 1 | [TableRootWrapper](spark-ui-components-tablerootwrapper.md) |
| 0.28 | 1 | [Toast](spark-ui-components-toast.md) |
| 0.28 | 1 | [InternalBackdrop](../mui-base-ui/base-ui-react-internalbackdrop.md) |
| 0.28 | 4 | [Menu.Group](spark-ui-components-menu-group.md), [Menu.Portal](spark-ui-components-menu-portal.md), [Menu.Positioner](spark-ui-components-menu-positioner.md), [Menu.RadioGroup](spark-ui-components-menu-radiogroup.md) |
| 0.28 | 3 | [ContextMenu](../radix-ui-primitives/radix-ui-react-context-menu-contextmenu.md), [DropdownMenu](../radix-ui-primitives/radix-ui-react-dropdown-menu-dropdownmenu.md), [HoverCard](../radix-ui-primitives/radix-ui-react-hover-card-hovercard.md) |
| 0.29 | 1 | [NzTreeView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-components-tree-view-tree-view-nztreeview.md) |
| 0.29 | 3 | [ContextMenuSub](../radix-ui-primitives/radix-ui-react-context-menu-contextmenusub.md), [DropdownMenuSub](../radix-ui-primitives/radix-ui-react-dropdown-menu-dropdownmenusub.md), [MenubarSub](../radix-ui-primitives/radix-ui-react-menubar-menubarsub.md) |
| 0.29 | 1 | [Collapsible](../radix-ui-primitives/radix-ui-react-collapsible-collapsible.md) |
| 0.29 | 1 | [TextareaGroup](spark-ui-components-textareagroup.md) |
| 0.29 | 1 | [PasswordToggleField](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefield.md) |
| 0.29 | 1 | [Menu · @radix-ui/react-menu](../radix-ui-primitives/radix-ui-react-menu-menu.md) |
| 0.29 | 1 | [Select](spark-ui-components-select.md) |
| 0.29 | 1 | [Typography.Link](../ant-design-ant-design/antd-typography-link.md) |
| 0.29 | 1 | [MenuSub](../radix-ui-primitives/radix-ui-react-menu-menusub.md) |
| 0.29 | 1 | [Tooltip](../radix-ui-primitives/radix-ui-react-tooltip-tooltip.md) |
| 0.29 | 1 | [Root](spark-ui-components-root.md) |
| 0.29 | 1 | [NzLayout](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlayout.md) |
| 0.29 | 1 | [TextLink](spark-ui-components-textlink.md) |
| 0.29 | 1 | [LinkBox](spark-ui-components-linkbox.md) |
| 0.29 | 1 | [Typography.Paragraph](../ant-design-ant-design/antd-typography-paragraph.md) |
| 0.30 | 1 | [NzModalTitle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodaltitle.md) |
| 0.30 | 1 | [AlertDialog](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialog.md) |
| 0.30 | 1 | [Accordion](../radix-ui-primitives/radix-ui-react-accordion-accordion.md) |
| 0.30 | 1 | [Table.BulkBar](spark-ui-components-table-bulkbar.md) |
| 0.30 | 1 | [Avatar.User](spark-ui-components-avatar-user.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/skeleton/Skeleton.tsx`
- Read on 2026-12-02
- Fingerprint `20697c7cdf52`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
