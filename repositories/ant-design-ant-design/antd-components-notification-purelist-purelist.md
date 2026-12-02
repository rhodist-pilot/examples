---
component: ant-design/ant-design#components/notification/PureList.tsx:PureList
name: PureList
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 70.16
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: 0
  performance: 0.5
  resilience: 0.1667
  security: 1
  testing: 0.78
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - pluralization
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - ant-design/ant-design#components/message/PureList.tsx:PureList
  - ant-design/ant-design#components/float-button/PurePanel.tsx:PurePanel
  - ant-design/ant-design#components/modal/PurePanel.tsx:PurePanel
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/ComponentsScreen.kt:ComponentsListScreen
  - ant-design/ant-design#components/modal/ConfirmDialog.tsx:ConfirmDialogWrapper
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: a15e699c52fd
---

# PureList

[← all components](../../README.md) · 70.2 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title PureList
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["PureList"]{1.000, 0.667, 0.143, 0.780, 0.500, 1.000, 1.000, 0.000, 0.167, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 67%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 78% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 17%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: items, placement, classNames, style. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 33% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 33% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. |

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
NotificationList
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| NotificationList | `@rc-component/notification` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title PureList
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PureList · antd: [0.93, 0.50] radius: 8, color: #1a7f37
    PureList · antd: [0.82, 0.36]
    PurePanel · antd: [0.42, 0.43]
    PurePanel · antd: [0.20, 0.58]
    ComponentsListScreen: [0.19, 0.10]
    ConfirmDialogWrapper: [0.15, 0.74]
    ConfiguratorComponentsScreen: [0.15, 0.16]
    NzResizeHandles: [0.13, 0.55]
    Image.PreviewGroup: [0.08, 0.43]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.04 | 1 | [PureList · antd](antd-components-message-purelist-purelist.md) |
| 0.15 | 1 | [PurePanel · antd](antd-components-float-button-purepanel-purepanel.md) |
| 0.20 | 1 | [PurePanel · antd](antd-components-modal-purepanel-purepanel.md) |
| 0.20 | 1 | [ComponentsListScreen](../leboncoin-spark-android/spark-catalog-spark-catalog-configurator-componentsscreen-b250e923-componentslistscreen.md) |
| 0.21 | 1 | [ConfirmDialogWrapper](antd-confirmdialogwrapper.md) |
| 0.21 | 1 | [ConfiguratorComponentsScreen](../leboncoin-spark-android/spark-catalog-configuratorcomponentsscreen.md) |
| 0.22 | 1 | [NzResizeHandles](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzresizehandles.md) |
| 0.23 | 1 | [Image.PreviewGroup](antd-image-previewgroup.md) |
| 0.24 | 1 | [Table.Cell](../leboncoin-spark-web/spark-ui-components-table-cell.md) |
| 0.25 | 1 | [ComponentsScreen](../leboncoin-spark-android/spark-catalog-componentsscreen.md) |
| 0.25 | 1 | [LoadingButton](../ant-design-x/ant-design-x-loadingbutton.md) |
| 0.25 | 5 | [AlertDialog.Portal](../leboncoin-spark-web/spark-ui-components-alertdialog-portal.md), [Dialog.Portal](../leboncoin-spark-web/spark-ui-components-dialog-portal.md), [Drawer.Portal](../leboncoin-spark-web/spark-ui-components-drawer-portal.md), [InputGroup.LeadingIcon](../leboncoin-spark-web/spark-ui-components-inputgroup-leadingicon.md), [InputGroup.TrailingIcon](../leboncoin-spark-web/spark-ui-components-inputgroup-trailingicon.md) |
| 0.25 | 1 | [Progress.Track](../leboncoin-spark-web/spark-ui-components-progress-track.md) |
| 0.25 | 1 | [Rate](antd-rate.md) |
| 0.25 | 1 | [Table.Body](../leboncoin-spark-web/spark-ui-components-table-body.md) |
| 0.25 | 1 | [Slider](antd-slider.md) |
| 0.25 | 1 | [ToolbarLink](../mui-base-ui/base-ui-react-toolbarlink.md) |
| 0.25 | 5 | [AvatarRoot](../mui-base-ui/base-ui-react-avatarroot.md), [ComboboxChip](../mui-base-ui/base-ui-react-comboboxchip.md), [ComboboxRow](../mui-base-ui/base-ui-react-comboboxrow.md), [MenuGroupPlain](../mui-base-ui/base-ui-react-menugroupplain.md), [SelectGroup](../mui-base-ui/base-ui-react-selectgroup.md) |
| 0.25 | 1 | [Input.TextArea](antd-input-textarea.md) |
| 0.25 | 1 | [NavigationMenuList](../mui-base-ui/base-ui-react-navigationmenulist.md) |
| 0.25 | 2 | [FieldsetRoot](../mui-base-ui/base-ui-react-fieldsetroot.md), [ToolbarGroup](../mui-base-ui/base-ui-react-toolbargroup.md) |
| 0.25 | 1 | [PurePanel · antd](antd-components-popconfirm-purepanel-purepanel.md) |
| 0.26 | 2 | [NavigationMenuLink](../mui-base-ui/base-ui-react-navigationmenulink.md), [ToolbarInput](../mui-base-ui/base-ui-react-toolbarinput.md) |
| 0.26 | 1 | [ComboboxGroup](../mui-base-ui/base-ui-react-comboboxgroup.md) |
| 0.26 | 1 | [ComboboxChips](../mui-base-ui/base-ui-react-comboboxchips.md) |
| 0.26 | 1 | [ScrollAreaScrollbar](../mui-base-ui/base-ui-react-scrollareascrollbar.md) |
| 0.26 | 1 | [ScrollAreaRoot](../mui-base-ui/base-ui-react-scrollarearoot.md) |
| 0.26 | 1 | [FieldItem](../mui-base-ui/base-ui-react-fielditem.md) |
| 0.26 | 1 | [TabsList](../mui-base-ui/base-ui-react-tabslist.md) |
| 0.26 | 1 | [Menu.Divider](antd-menu-divider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/notification/PureList.tsx`
- Read on 2026-12-02
- Fingerprint `a15e699c52fd`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
