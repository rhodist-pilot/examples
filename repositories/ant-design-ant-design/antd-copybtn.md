---
component: ant-design/ant-design#components/typography/Base/CopyBtn.tsx:CopyBtn
name: CopyBtn
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 65.07
dimensions:
  accessibility: 1
  api-design: 0.7143
  code-quality: 0.9474
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: 0
  performance: 0.5
  resilience: 0.3333
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 14
failing:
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
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/button/DefaultLoadingIcon.tsx:DefaultLoadingIcon
  - tusen-ai/naive-ui#src/heatmap/src/Rect.tsx:Rect
  - ant-design/ant-design#components/modal/PurePanel.tsx:PurePanel
  - ant-design/ant-design#components/menu/MenuDivider.tsx:Menu.Divider
  - leboncoin/spark-web#packages/components/src/table/TableCell.tsx:Table.Cell
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 2f301cf5ab65
---

# CopyBtn

[← all components](../../README.md) · 65.1 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title CopyBtn
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["CopyBtn"]{1.000, 1.000, 0.714, 0.143, 0.000, 0.500, 0.947, 1.000, 0.000, 0.333, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 71% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 33%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, copied, locale, onCopy, iconOnly, loading, className, style. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Tooltip
└─ button  text from computed  ·  aria-label="(dynamic)"
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Tooltip](antd-tooltip.md) | `../../tooltip` | 71.3 |

## How it compares

```mermaid
quadrantChart
    title CopyBtn
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CopyBtn: [0.93, 0.50] radius: 8, color: #1a7f37
    DefaultLoadingIcon: [0.82, 0.76]
    Rect: [0.41, 0.56]
    PurePanel · antd: [0.37, 0.80]
    Menu.Divider: [0.30, 0.84]
    Table.Cell: [0.20, 0.90]
    Listy: [0.15, 0.70]
    Modal: [0.10, 0.71]
    PurePanel · antd: [0.08, 0.63]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.31 | 1 | [DefaultLoadingIcon](antd-defaultloadingicon.md) |
| 0.34 | 1 | [Rect](../tusen-ai-naive-ui/naive-ui-rect.md) |
| 0.34 | 1 | [PurePanel · antd](antd-components-modal-purepanel-purepanel.md) |
| 0.34 | 1 | [Menu.Divider](antd-menu-divider.md) |
| 0.35 | 1 | [Table.Cell](../leboncoin-spark-web/spark-ui-components-table-cell.md) |
| 0.35 | 1 | [Listy](antd-listy.md) |
| 0.36 | 1 | [Modal](antd-modal.md) |
| 0.36 | 1 | [PurePanel · antd](antd-components-popconfirm-purepanel-purepanel.md) |
| 0.36 | 1 | [Steps](antd-components-steps-index-steps.md) |
| 0.36 | 1 | [NoFormStyle](antd-noformstyle.md) |
| 0.36 | 1 | [ConfirmDialogWrapper](antd-confirmdialogwrapper.md) |
| 0.36 | 1 | [Input.TextArea](antd-input-textarea.md) |
| 0.37 | 1 | [Progressbar](../leboncoin-spark-android/spark-progressbar.md) |
| 0.37 | 1 | [Image.PreviewGroup](antd-image-previewgroup.md) |
| 0.38 | 1 | [ScrollAreaRoot](../mui-base-ui/base-ui-react-scrollarearoot.md) |
| 0.38 | 1 | [ComboboxGroup](../mui-base-ui/base-ui-react-comboboxgroup.md) |
| 0.38 | 1 | [FieldItem](../mui-base-ui/base-ui-react-fielditem.md) |
| 0.38 | 1 | [ComboboxChips](../mui-base-ui/base-ui-react-comboboxchips.md) |
| 0.38 | 1 | [Segmented](antd-segmented.md) |
| 0.38 | 2 | [FieldsetRoot](../mui-base-ui/base-ui-react-fieldsetroot.md), [ToolbarGroup](../mui-base-ui/base-ui-react-toolbargroup.md) |
| 0.38 | 5 | [AvatarRoot](../mui-base-ui/base-ui-react-avatarroot.md), [ComboboxChip](../mui-base-ui/base-ui-react-comboboxchip.md), [ComboboxRow](../mui-base-ui/base-ui-react-comboboxrow.md), [MenuGroupPlain](../mui-base-ui/base-ui-react-menugroupplain.md), [SelectGroup](../mui-base-ui/base-ui-react-selectgroup.md) |
| 0.38 | 1 | [NavigationMenuList](../mui-base-ui/base-ui-react-navigationmenulist.md) |
| 0.38 | 1 | [ToolbarRoot](../mui-base-ui/base-ui-react-toolbarroot.md) |
| 0.38 | 1 | [ScrollAreaScrollbar](../mui-base-ui/base-ui-react-scrollareascrollbar.md) |
| 0.38 | 1 | [TabsList](../mui-base-ui/base-ui-react-tabslist.md) |
| 0.38 | 1 | [Suffix](../tusen-ai-naive-ui/naive-ui-suffix.md) |
| 0.38 | 1 | [ToolbarLink](../mui-base-ui/base-ui-react-toolbarlink.md) |
| 0.38 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.38 | 1 | [NoCompactStyle](antd-nocompactstyle.md) |
| 0.38 | 1 | [ToolbarButton](../mui-base-ui/base-ui-react-toolbarbutton.md) |
| 0.38 | 2 | [NavigationMenuLink](../mui-base-ui/base-ui-react-navigationmenulink.md), [ToolbarInput](../mui-base-ui/base-ui-react-toolbarinput.md) |
| 0.38 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.38 | 1 | [Progress.Track](../leboncoin-spark-web/spark-ui-components-progress-track.md) |
| 0.38 | 1 | [CircularProgressIndicator](../leboncoin-spark-android/spark-circularprogressindicator.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/typography/Base/CopyBtn.tsx`
- Read on 2026-12-02
- Fingerprint `2f301cf5ab65`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
