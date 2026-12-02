---
component: leboncoin/spark-web#packages/components/src/select/Select.tsx:Select
name: Select
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 72.68
dimensions:
  accessibility: null
  api-design: 0.4
  code-quality: 0.9354
  composition: 1
  dependencies: 0.6354
  documentation: 0.5625
  i18n: 1
  performance: 0.6544
  resilience: 0
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - input-documentation
  - peer-dependency-correctness
  - required-input-defaults
  - small-dependency-tree
  - tree-shakability
  - typed-inputs
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/combobox/Combobox.tsx:Combobox
  - leboncoin/spark-web#packages/components/src/dropdown/Dropdown.tsx:Dropdown
  - leboncoin/spark-web#packages/components/src/menu/Menu.tsx:Menu
  - leboncoin/spark-web#packages/components/src/carousel/Carousel.tsx:Carousel
  - NG-ZORRO/ng-zorro-antd#components/layout/layout.component.ts:NzLayout
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: dbf6653eb713
---

# Select

[← all components](../../README.md) · 72.7 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Select
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Select"]{1.000, 0.400, 0.563, 0.700, 0.654, 0.935, 0.635, 1.000, 0.000, 1.000, 1.000, 1.000}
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
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 65% |
| Code Quality | 0.08 | 70% | 7 of 8 | 94% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'children', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: children. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SelectProvider  text from prop
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SelectProvider](spark-ui-components-selectprovider.md) | `./SelectContext` | 76.3 |

## How it compares

```mermaid
quadrantChart
    title Select
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Select: [0.93, 0.50] radius: 8, color: #1a7f37
    Combobox +1 tied: [0.82, 0.42]
    Menu · spark-ui/components: [0.60, 0.90]
    Carousel: [0.35, 0.55]
    NzLayout: [0.30, 0.51]
    Popover: [0.29, 0.84]
    TextareaGroup: [0.28, 0.65]
    TableRootWrapper: [0.14, 0.34]
    LinkBox: [0.08, 0.68]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.13 | 2 | [Combobox](spark-ui-components-combobox.md), [Dropdown](spark-ui-components-dropdown.md) |
| 0.15 | 1 | [Menu · @spark-ui/components](spark-ui-components-menu.md) |
| 0.18 | 1 | [Carousel](spark-ui-components-carousel.md) |
| 0.19 | 1 | [NzLayout](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlayout.md) |
| 0.19 | 1 | [Popover](spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.19 | 1 | [TextareaGroup](spark-ui-components-textareagroup.md) |
| 0.21 | 1 | [TableRootWrapper](spark-ui-components-tablerootwrapper.md) |
| 0.22 | 1 | [LinkBox](spark-ui-components-linkbox.md) |
| 0.22 | 1 | [NzSpaceCompact](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzspacecompact.md) |
| 0.22 | 1 | [Pagination](spark-ui-components-pagination.md) |
| 0.22 | 1 | [AlertDialog](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialog.md) |
| 0.22 | 1 | [Root](spark-ui-components-root.md) |
| 0.23 | 1 | [PurePanel · antd](../ant-design-ant-design/antd-components-popover-purepanel-purepanel.md) |
| 0.23 | 1 | [Accordion](../radix-ui-primitives/radix-ui-react-accordion-accordion.md) |
| 0.23 | 1 | [NzGraphEdge](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzgraphedge.md) |
| 0.24 | 1 | [RadioGroupItem](../radix-ui-primitives/radix-ui-react-radio-group-radiogroupitem.md) |
| 0.24 | 1 | [Form](../ant-design-compatible/ant-design-compatible-form.md) |
| 0.24 | 1 | [Menu · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-menu.md) |
| 0.24 | 1 | [MotionContent](../ant-design-ant-design/antd-motioncontent.md) |
| 0.24 | 2 | [DialogProvider](spark-ui-components-dialogprovider.md), [DrawerProvider](spark-ui-components-drawerprovider.md) |
| 0.25 | 1 | [Card](spark-ui-components-card.md) |
| 0.25 | 1 | [Focusable](../adobe-react-spectrum/react-aria-interactions-focusable.md) |
| 0.25 | 1 | [LinkBox.Raised](spark-ui-components-linkbox-raised.md) |
| 0.25 | 1 | [Tabs](../ant-design-ant-design/antd-tabs.md) |
| 0.25 | 1 | [TableCaption](../huntabyte-bits-ui/docs-tablecaption.md) |
| 0.25 | 3 | [Combobox.Portal](spark-ui-components-combobox-portal.md), [Dropdown.Portal](spark-ui-components-dropdown-portal.md), [Popover.Portal](spark-ui-components-popover-portal.md) |
| 0.25 | 1 | [Menu.Separator](spark-ui-components-menu-separator.md) |
| 0.25 | 1 | [ToastProvider](spark-ui-components-toastprovider.md) |
| 0.25 | 1 | [PurePanel · antd](../ant-design-ant-design/antd-components-tour-purepanel-purepanel.md) |
| 0.25 | 1 | [CheckboxLabel](spark-ui-components-checkboxlabel.md) |
| 0.25 | 1 | [NzCommentAction](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcommentaction.md) |
| 0.25 | 2 | [RedirectErrorBoundary · next](../vercel-next-js/next-redirecterrorboundary.md), [RedirectErrorBoundary · next](../vercel-next-js/next-redirecterrorboundary.md) |
| 0.25 | 3 | [NzAvatarGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzavatargroup.md), [NzBreadCrumbSeparator](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbreadcrumbseparator.md), [NzCheckListButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzchecklistbutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/select/Select.tsx`
- Read on 2026-12-02
- Fingerprint `dbf6653eb713`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
