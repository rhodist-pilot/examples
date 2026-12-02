---
component: leboncoin/spark-web#packages/components/src/table/TableBody.tsx:Table.Body
name: Table.Body
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 75.25
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 1
  composition: 1
  dependencies: 0.6354
  documentation: 0.7292
  i18n: 0
  performance: 0.7403
  resilience: 0
  security: 1
  testing: 0.78
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - peer-dependency-correctness
  - pluralization
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - ant-design/ant-design#components/form/FormList.tsx:Form.List
  - leboncoin/spark-web#packages/components/src/table/TableHeader.tsx:Table.Header
  - ant-design/ant-design#components/form/ErrorList.tsx:Form.ErrorList
  - ant-design/ant-design#components/float-button/PurePanel.tsx:PurePanel
  - NG-ZORRO/ng-zorro-antd#components/resizable/resize-handles.component.ts:NzResizeHandles
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3017ea897d6e
---

# Table.Body

[← all components](../../README.md) · 75.3 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Table.Body
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Table.Body"]{1.000, 0.667, 0.729, 0.780, 0.740, 1.000, 0.635, 0.000, 0.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 5 of 7 | 73% |
| Testing | 0.12 | 60% | 2 of 4 | 78% |
| Performance | 0.05 | 60% | 3 of 5 | 74% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow. |
| Input documentation | Documentation | 67% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
StatelyTableBody
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| StatelyTableBody | `react-stately` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [CssVarsTable](../huntabyte-bits-ui/docs-cssvarstable.md) | 59.9 |
| [DataAttrsTable](../huntabyte-bits-ui/docs-dataattrstable.md) | 59.9 |
| [PropsTable](../huntabyte-bits-ui/docs-propstable.md) | 61.0 |

## How it compares

```mermaid
quadrantChart
    title Table.Body
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Table.Body: [0.93, 0.50] radius: 8, color: #1a7f37
    Form.List: [0.82, 0.36]
    Table.Header: [0.49, 0.62]
    Form.ErrorList: [0.41, 0.39]
    PurePanel: [0.35, 0.18]
    NzResizeHandles: [0.32, 0.35]
    PureList · antd: [0.22, 0.10]
    PureList · antd: [0.09, 0.29]
    LinkBox.Raised: [0.08, 0.61]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.20 | 1 | [Form.List](../ant-design-ant-design/antd-form-list.md) |
| 0.22 | 1 | [Table.Header](spark-ui-components-table-header.md) |
| 0.23 | 1 | [Form.ErrorList](../ant-design-ant-design/antd-form-errorlist.md) |
| 0.23 | 1 | [PurePanel](../ant-design-ant-design/antd-components-float-button-purepanel-purepanel.md) |
| 0.23 | 1 | [NzResizeHandles](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzresizehandles.md) |
| 0.24 | 1 | [PureList · antd](../ant-design-ant-design/antd-components-message-purelist-purelist.md) |
| 0.25 | 1 | [PureList · antd](../ant-design-ant-design/antd-components-notification-purelist-purelist.md) |
| 0.25 | 1 | [LinkBox.Raised](spark-ui-components-linkbox-raised.md) |
| 0.25 | 1 | [CommonGroup](../leboncoin-spark-ios/sparkcomponentselectioncontrols-commongroup.md) |
| 0.25 | 4 | [AlertDialogPortal](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogportal.md), [ContextMenuPortal](../radix-ui-primitives/radix-ui-react-context-menu-contextmenuportal.md), [DropdownMenuPortal](../radix-ui-primitives/radix-ui-react-dropdown-menu-dropdownmenuportal.md), [MenubarPortal](../radix-ui-primitives/radix-ui-react-menubar-menubarportal.md) |
| 0.25 | 1 | [MotionContent](../ant-design-ant-design/antd-motioncontent.md) |
| 0.25 | 2 | [DialogProvider](spark-ui-components-dialogprovider.md), [DrawerProvider](spark-ui-components-drawerprovider.md) |
| 0.25 | 1 | [ComponentViewable](../leboncoin-spark-ios/sparkdemo-componentviewable.md) |
| 0.26 | 1 | [MenubarMenu](../radix-ui-primitives/radix-ui-react-menubar-menubarmenu.md) |
| 0.26 | 1 | [Table.Cell](spark-ui-components-table-cell.md) |
| 0.26 | 1 | [Rate](../ant-design-ant-design/antd-rate.md) |
| 0.26 | 1 | [SwitchGroup](../tailwindlabs-headlessui/headlessui-react-switchgroup.md) |
| 0.26 | 2 | [RedirectErrorBoundary · next](../vercel-next-js/next-redirecterrorboundary.md), [RedirectErrorBoundary · next](../vercel-next-js/next-redirecterrorboundary.md) |
| 0.26 | 1 | [Menu](../ant-design-ant-design/antd-menu.md) |
| 0.26 | 1 | [Legend](../tailwindlabs-headlessui/headlessui-react-legend.md) |
| 0.26 | 1 | [TableCaption](../huntabyte-bits-ui/docs-tablecaption.md) |
| 0.26 | 1 | [MenuSection](../tailwindlabs-headlessui/headlessui-react-menusection.md) |
| 0.27 | 13 | [AlertDialogAction](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogaction.md), [AlertDialogCancel](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogcancel.md), [AlertDialogDescription](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogdescription.md), [AlertDialogOverlay](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogoverlay.md), [AlertDialogTitle](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogtitle.md), [AlertDialogTrigger](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogtrigger.md) and 7 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 13. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/table/TableBody.tsx`
- Read on 2026-12-02
- Fingerprint `3017ea897d6e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
