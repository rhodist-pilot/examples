---
component: leboncoin/spark-web#packages/components/src/carousel/Carousel.tsx:Carousel
name: Carousel
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 74.15
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 0.7523
  composition: 1
  dependencies: 0.6354
  documentation: 0.5625
  i18n: 1
  performance: 0.67
  resilience: 0
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - no-debug-output
  - null-tolerance
  - peer-dependency-correctness
  - small-dependency-tree
  - small-files
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/menu/Menu.tsx:Menu
  - leboncoin/spark-web#packages/components/src/combobox/Combobox.tsx:Combobox
  - leboncoin/spark-web#packages/components/src/dropdown/Dropdown.tsx:Dropdown
  - leboncoin/spark-web#packages/components/src/table/internal/TableRootWrapper.tsx:TableRootWrapper
  - leboncoin/spark-web#packages/components/src/pagination/Pagination.tsx:Pagination
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 6e629d105381
---

# Carousel

[← all components](../../README.md) · 74.2 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Carousel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Carousel"]{1.000, 0.667, 0.563, 0.700, 0.670, 0.752, 0.635, 1.000, 0.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 67% |
| Code Quality | 0.08 | 70% | 6 of 8 | 75% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, className. |
| Debug leftovers | Code Quality | 0% | The component ships no debugging output. | Remove the 1 debug artifact(s). They pollute the console, risk leaking information, and signal unfinished work. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| File size | Code Quality | 25% | The component is small enough to read in one sitting. | The component is 752 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/components/src/carousel/Carousel.stories.tsx:205` | `jsx-a11y/anchor-is-valid` | error | Use of incorrect `href` for the 'a' element. |
| `packages/components/src/carousel/Carousel.stories.tsx:653` | `jsx-a11y/anchor-is-valid` | error | Use of incorrect `href` for the 'a' element. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
CarouselContext
└─ div           text from prop
   └─ children   text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| CarouselContext | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Carousel
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Carousel: [0.93, 0.50] radius: 8, color: #1a7f37
    Menu: [0.82, 0.90]
    Combobox +1 tied: [0.61, 0.36]
    TableRootWrapper: [0.42, 0.26]
    Pagination: [0.30, 0.55]
    Popover: [0.28, 0.83]
    Select: [0.25, 0.44]
    ToastProvider: [0.15, 0.75]
    Table.BulkBar: [0.08, 0.65]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.09 | 1 | [Menu](spark-ui-components-menu.md) |
| 0.13 | 2 | [Combobox](spark-ui-components-combobox.md), [Dropdown](spark-ui-components-dropdown.md) |
| 0.16 | 1 | [TableRootWrapper](spark-ui-components-tablerootwrapper.md) |
| 0.18 | 1 | [Pagination](spark-ui-components-pagination.md) |
| 0.18 | 1 | [Popover](spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.18 | 1 | [Select](spark-ui-components-select.md) |
| 0.20 | 1 | [ToastProvider](spark-ui-components-toastprovider.md) |
| 0.21 | 1 | [Table.BulkBar](spark-ui-components-table-bulkbar.md) |
| 0.23 | 1 | [Menu.Submenu](spark-ui-components-menu-submenu.md) |
| 0.24 | 1 | [Card](spark-ui-components-card.md) |
| 0.24 | 2 | [CircularMeter.Value](spark-ui-components-circularmeter-value.md), [Progress.Value](spark-ui-components-progress-value.md) |
| 0.25 | 1 | [NzLayout](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlayout.md) |
| 0.25 | 1 | [FocusableProvider](../adobe-react-spectrum/react-aria-interactions-focusableprovider.md) |
| 0.25 | 1 | [PressResponder](../adobe-react-spectrum/react-aria-interactions-pressresponder.md) |
| 0.25 | 1 | [InputIcon](spark-ui-components-inputicon.md) |
| 0.25 | 1 | [Layout](../ant-design-ant-design/antd-layout.md) |
| 0.25 | 3 | [Combobox.Portal](spark-ui-components-combobox-portal.md), [Dropdown.Portal](spark-ui-components-dropdown-portal.md), [Popover.Portal](spark-ui-components-popover-portal.md) |
| 0.26 | 1 | [LocaleProvider](../ant-design-ant-design/antd-localeprovider.md) |
| 0.26 | 1 | [MotionWrapper](../ant-design-ant-design/antd-motionwrapper.md) |
| 0.26 | 1 | [Button.Group](../ant-design-ant-design/antd-button-group.md) |
| 0.26 | 1 | [LinkBox.Raised](spark-ui-components-linkbox-raised.md) |
| 0.26 | 1 | [Meter.Value](spark-ui-components-meter-value.md) |
| 0.26 | 1 | [Avatar](spark-ui-components-avatar.md) |
| 0.26 | 3 | [ClearPressResponder](../adobe-react-spectrum/react-aria-interactions-clearpressresponder.md), [FormFieldProvider](spark-ui-components-formfieldprovider.md), [RadioGroupProvider](spark-ui-components-radiogroupprovider.md) |
| 0.26 | 1 | [Tabs](../ant-design-ant-design/antd-tabs.md) |
| 0.26 | 1 | [SizeContextProvider](../ant-design-ant-design/antd-sizecontextprovider.md) |
| 0.26 | 1 | [DisabledContextProvider](../ant-design-ant-design/antd-disabledcontextprovider.md) |
| 0.26 | 2 | [DirectionProvider](../radix-ui-primitives/radix-ui-react-direction-directionprovider.md), [FocusScopeBranchProvider](../radix-ui-primitives/radix-ui-react-focus-scope-focusscopebranchprovider.md) |
| 0.27 | 1 | [Icon](spark-ui-components-icon.md) |
| 0.27 | 1 | [TextareaGroup](spark-ui-components-textareagroup.md) |
| 0.27 | 1 | [Skeleton](spark-ui-components-skeleton.md) |
| 0.27 | 1 | [Toast](spark-ui-components-toast.md) |
| 0.27 | 1 | [ScrollingList](spark-ui-components-scrollinglist.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/carousel/Carousel.tsx`
- Read on 2026-12-02
- Fingerprint `6e629d105381`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
