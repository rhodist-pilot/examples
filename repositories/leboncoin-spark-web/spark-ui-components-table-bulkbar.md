---
component: leboncoin/spark-web#packages/components/src/table/TableBulkBar.tsx:Table.BulkBar
name: Table.BulkBar
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 78.03
dimensions:
  accessibility: 0.75
  api-design: 0.6667
  code-quality: 1
  composition: 1
  dependencies: 0.6354
  documentation: 0.6875
  i18n: 1
  performance: 0.5671
  resilience: 0
  security: 1
  testing: 0.78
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
  - null-tolerance
  - peer-dependency-correctness
  - semantic-elements
  - small-bundle
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/table/internal/TableRootWrapper.tsx:TableRootWrapper
  - leboncoin/spark-web#packages/components/src/carousel/Carousel.tsx:Carousel
  - leboncoin/spark-web#packages/components/src/pagination/Pagination.tsx:Pagination
  - leboncoin/spark-web#packages/components/src/menu/Menu.tsx:Menu
  - ant-design/ant-design#components/button/ButtonGroup.tsx:Button.Group
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: a89539a28bee
---

# Table.BulkBar

[← all components](../../README.md) · 78.0 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Table.BulkBar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Table.BulkBar"]{0.750, 1.000, 0.667, 0.688, 0.780, 0.567, 1.000, 0.635, 1.000, 0.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 3 of 4 | 75%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 5 of 7 | 69%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 78% |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 57%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow. |
| Input documentation | Documentation | 50% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, className. |
| Bundle size | Performance | 52% | The component's built code stays within the organization's budget for its category. | Raw bundle is 29983 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
TableBulkBarContext
└─ div               text from prop  ·  role="toolbar"  ·  aria-label="(dynamic)"
   └─ children       text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| TableBulkBarContext | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Table.BulkBar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Table.BulkBar: [0.93, 0.50] radius: 8, color: #1a7f37
    TableRootWrapper: [0.82, 0.10]
    Carousel: [0.72, 0.35]
    Pagination: [0.54, 0.40]
    Menu: [0.35, 0.76]
    Button.Group: [0.28, 0.38]
    Combobox +1 tied: [0.18, 0.20]
    Menu.Submenu: [0.11, 0.79]
    LocaleProvider: [0.08, 0.24]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.20 | 1 | [TableRootWrapper](spark-ui-components-tablerootwrapper.md) |
| 0.21 | 1 | [Carousel](spark-ui-components-carousel.md) |
| 0.23 | 1 | [Pagination](spark-ui-components-pagination.md) |
| 0.24 | 1 | [Menu](spark-ui-components-menu.md) |
| 0.25 | 1 | [Button.Group](../ant-design-ant-design/antd-button-group.md) |
| 0.26 | 2 | [Combobox](spark-ui-components-combobox.md), [Dropdown](spark-ui-components-dropdown.md) |
| 0.27 | 1 | [Menu.Submenu](spark-ui-components-menu-submenu.md) |
| 0.27 | 1 | [LocaleProvider](../ant-design-ant-design/antd-localeprovider.md) |
| 0.27 | 1 | [Popover](spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.27 | 2 | [CircularMeter.Value](spark-ui-components-circularmeter-value.md), [Progress.Value](spark-ui-components-progress-value.md) |
| 0.28 | 1 | [InputIcon](spark-ui-components-inputicon.md) |
| 0.28 | 1 | [Tabs](../ant-design-ant-design/antd-tabs.md) |
| 0.28 | 1 | [Layout](../ant-design-ant-design/antd-layout.md) |
| 0.28 | 1 | [PressResponder](../adobe-react-spectrum/react-aria-interactions-pressresponder.md) |
| 0.28 | 1 | [FocusableProvider](../adobe-react-spectrum/react-aria-interactions-focusableprovider.md) |
| 0.28 | 1 | [Toolbar](../radix-ui-primitives/radix-ui-react-toolbar-toolbar.md) |
| 0.28 | 1 | [ToastProvider](spark-ui-components-toastprovider.md) |
| 0.28 | 3 | [Combobox.Portal](spark-ui-components-combobox-portal.md), [Dropdown.Portal](spark-ui-components-dropdown-portal.md), [Popover.Portal](spark-ui-components-popover-portal.md) |
| 0.28 | 1 | [LinkBox.Raised](spark-ui-components-linkbox-raised.md) |
| 0.28 | 1 | [Badge](../acme-design-system/fixture-feature-react-wrapper-badge.md) |
| 0.28 | 1 | [NzLayout](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlayout.md) |
| 0.29 | 2 | [DirectionProvider](../radix-ui-primitives/radix-ui-react-direction-directionprovider.md), [FocusScopeBranchProvider](../radix-ui-primitives/radix-ui-react-focus-scope-focusscopebranchprovider.md) |
| 0.29 | 1 | [SizeContextProvider](../ant-design-ant-design/antd-sizecontextprovider.md) |
| 0.29 | 1 | [MotionWrapper](../ant-design-ant-design/antd-motionwrapper.md) |
| 0.29 | 1 | [Meter.Value](spark-ui-components-meter-value.md) |
| 0.29 | 3 | [ClearPressResponder](../adobe-react-spectrum/react-aria-interactions-clearpressresponder.md), [FormFieldProvider](spark-ui-components-formfieldprovider.md), [RadioGroupProvider](spark-ui-components-radiogroupprovider.md) |
| 0.29 | 1 | [DisabledContextProvider](../ant-design-ant-design/antd-disabledcontextprovider.md) |
| 0.29 | 1 | [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) |
| 0.30 | 1 | [ConfigProvider](../ant-design-ant-design/antd-configprovider.md) |
| 0.30 | 2 | [Table.BulkBarClearButton](spark-ui-components-table-bulkbarclearbutton.md), [Table.BulkBarSelectAllButton](spark-ui-components-table-bulkbarselectallbutton.md) |
| 0.30 | 1 | [Select](spark-ui-components-select.md) |
| 0.30 | 1 | [Card](spark-ui-components-card.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/table/TableBulkBar.tsx`
- Read on 2026-12-02
- Fingerprint `a89539a28bee`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
