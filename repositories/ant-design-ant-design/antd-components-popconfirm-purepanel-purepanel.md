---
component: ant-design/ant-design#components/popconfirm/PurePanel.tsx:PurePanel
name: PurePanel
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 68.34
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 0.9474
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.5
  resilience: 0
  security: 1
  testing: 0.58
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/menu/MenuDivider.tsx:Menu.Divider
  - leboncoin/spark-web#packages/components/src/table/TableCell.tsx:Table.Cell
  - ant-design/ant-design#components/modal/PurePanel.tsx:PurePanel
  - leboncoin/spark-web#packages/components/src/alert-dialog/AlertDialogPortal.tsx:AlertDialog.Portal
  - leboncoin/spark-web#packages/components/src/dialog/DialogPortal.tsx:Dialog.Portal
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 6d33daca01a3
---

# PurePanel

[← all components](../../README.md) · 68.3 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title PurePanel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["PurePanel"]{1.000, 0.600, 0.143, 0.580, 0.500, 0.947, 1.000, 0.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 58%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, style, prefixCls. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
PopoverPurePanel
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| PopoverPurePanel | `../popover/PurePanel` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title PurePanel
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PurePanel · antd: [0.93, 0.50] radius: 8, color: #1a7f37
    Menu.Divider: [0.82, 0.73]
    Table.Cell: [0.26, 0.79]
    PurePanel · antd: [0.23, 0.68]
    AlertDialog.Portal +4 tied: [0.19, 0.54]
    Progress.Track: [0.16, 0.53]
    ConfirmDialogWrapper: [0.11, 0.90]
    ToolbarLink: [0.10, 0.19]
    AvatarRoot +4 tied: [0.08, 0.22]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.04 | 1 | [Menu.Divider](antd-menu-divider.md) |
| 0.13 | 1 | [Table.Cell](../leboncoin-spark-web/spark-ui-components-table-cell.md) |
| 0.13 | 1 | [PurePanel · antd](antd-components-modal-purepanel-purepanel.md) |
| 0.14 | 5 | [AlertDialog.Portal](../leboncoin-spark-web/spark-ui-components-alertdialog-portal.md), [Dialog.Portal](../leboncoin-spark-web/spark-ui-components-dialog-portal.md), [Drawer.Portal](../leboncoin-spark-web/spark-ui-components-drawer-portal.md), [InputGroup.LeadingIcon](../leboncoin-spark-web/spark-ui-components-inputgroup-leadingicon.md), [InputGroup.TrailingIcon](../leboncoin-spark-web/spark-ui-components-inputgroup-trailingicon.md) |
| 0.14 | 1 | [Progress.Track](../leboncoin-spark-web/spark-ui-components-progress-track.md) |
| 0.15 | 1 | [ConfirmDialogWrapper](antd-confirmdialogwrapper.md) |
| 0.15 | 1 | [ToolbarLink](../mui-base-ui/base-ui-react-toolbarlink.md) |
| 0.16 | 5 | [AvatarRoot](../mui-base-ui/base-ui-react-avatarroot.md), [ComboboxChip](../mui-base-ui/base-ui-react-comboboxchip.md), [ComboboxRow](../mui-base-ui/base-ui-react-comboboxrow.md), [MenuGroupPlain](../mui-base-ui/base-ui-react-menugroupplain.md), [SelectGroup](../mui-base-ui/base-ui-react-selectgroup.md) |
| 0.16 | 1 | [NavigationMenuList](../mui-base-ui/base-ui-react-navigationmenulist.md) |
| 0.16 | 2 | [FieldsetRoot](../mui-base-ui/base-ui-react-fieldsetroot.md), [ToolbarGroup](../mui-base-ui/base-ui-react-toolbargroup.md) |
| 0.16 | 1 | [ComboboxChips](../mui-base-ui/base-ui-react-comboboxchips.md) |
| 0.16 | 1 | [ComboboxGroup](../mui-base-ui/base-ui-react-comboboxgroup.md) |
| 0.16 | 1 | [ScrollAreaRoot](../mui-base-ui/base-ui-react-scrollarearoot.md) |
| 0.16 | 2 | [NavigationMenuLink](../mui-base-ui/base-ui-react-navigationmenulink.md), [ToolbarInput](../mui-base-ui/base-ui-react-toolbarinput.md) |
| 0.16 | 1 | [SelectionMenu](../tusen-ai-naive-ui/naive-ui-selectionmenu.md) |
| 0.16 | 1 | [FieldItem](../mui-base-ui/base-ui-react-fielditem.md) |
| 0.17 | 1 | [BorderBeamEffect](antd-borderbeameffect.md) |
| 0.17 | 1 | [ScrollAreaScrollbar](../mui-base-ui/base-ui-react-scrollareascrollbar.md) |
| 0.17 | 1 | [TabsList](../mui-base-ui/base-ui-react-tabslist.md) |
| 0.17 | 1 | [DropdownGroup](../tusen-ai-naive-ui/naive-ui-dropdowngroup.md) |
| 0.17 | 1 | [ToolbarButton](../mui-base-ui/base-ui-react-toolbarbutton.md) |
| 0.17 | 1 | [Table.Header](../leboncoin-spark-web/spark-ui-components-table-header.md) |
| 0.18 | 1 | [Menu.Separator](../leboncoin-spark-web/spark-ui-components-menu-separator.md) |
| 0.18 | 1 | [ToolbarRoot](../mui-base-ui/base-ui-react-toolbarroot.md) |
| 0.18 | 1 | [LoadingButton](../ant-design-x/ant-design-x-loadingbutton.md) |
| 0.18 | 1 | [LinkBox.Raised](../leboncoin-spark-web/spark-ui-components-linkbox-raised.md) |
| 0.18 | 1 | [BaseAnchor](../tusen-ai-naive-ui/naive-ui-baseanchor.md) |
| 0.18 | 1 | [TableCaption](../huntabyte-bits-ui/docs-tablecaption.md) |
| 0.18 | 1 | [PurePanel · antd](antd-components-tour-purepanel-purepanel.md) |
| 0.18 | 1 | [CheckboxLabel](../leboncoin-spark-web/spark-ui-components-checkboxlabel.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/popconfirm/PurePanel.tsx`
- Read on 2026-12-02
- Fingerprint `6d33daca01a3`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
