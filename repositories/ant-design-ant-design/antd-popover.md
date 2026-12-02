---
component: ant-design/ant-design#components/popover/index.tsx:Popover
name: Popover
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 74.05
dimensions:
  accessibility: null
  api-design: 0.8333
  code-quality: 0.9763
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: 1
  performance: 0.5
  resilience: 0.2
  security: 1
  testing: 0.6769
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/image/PreviewGroup.tsx:Image.PreviewGroup
  - ant-design/ant-design#components/typography/Text.tsx:Typography.Text
  - ant-design/ant-design#components/typography/Title.tsx:Typography.Title
  - ant-design/ant-design#components/tooltip/index.tsx:Tooltip
  - ant-design/ant-design#components/grid/row.tsx:Row
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 671db8ccf029
---

# Popover

[← all components](../../README.md) · 74.0 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Popover
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Popover"]{1.000, 0.833, 0.143, 0.677, 0.500, 0.976, 1.000, 1.000, 0.200, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 68% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 98% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 20%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: title, content, onOpenChange, classNames, styles. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing optional inputs | Resilience & Error Handling | 20% | Every optional input can be left out without breaking the component. | Add defensive access for the 4 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
Tooltip      text from prop
└─ children  text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Tooltip](antd-tooltip.md) | `../tooltip` | 71.3 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Sources](../ant-design-x/ant-design-x-sources.md) | 58.9 |
| [ColorPicker](antd-colorpicker.md) | 72.5 |
| [Popconfirm](antd-popconfirm.md) | 74.5 |

## How it compares

```mermaid
quadrantChart
    title Popover
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Popover: [0.93, 0.50] radius: 8, color: #1a7f37
    Image.PreviewGroup: [0.82, 0.35]
    Typography.Text: [0.55, 0.52]
    Typography.Title: [0.54, 0.71]
    Tooltip: [0.50, 0.44]
    Row: [0.35, 0.60]
    PurePanel: [0.16, 0.47]
    ComboboxPopup: [0.14, 0.10]
    NzCardMeta: [0.08, 0.57]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [Image.PreviewGroup](antd-image-previewgroup.md) |
| 0.24 | 1 | [Typography.Text](antd-typography-text.md) |
| 0.24 | 1 | [Typography.Title](antd-typography-title.md) |
| 0.24 | 1 | [Tooltip](antd-tooltip.md) |
| 0.25 | 1 | [Row](antd-components-grid-row-row.md) |
| 0.26 | 1 | [PurePanel](antd-components-modal-purepanel-purepanel.md) |
| 0.26 | 1 | [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) |
| 0.27 | 1 | [NzCardMeta](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcardmeta.md) |
| 0.27 | 1 | [Typography.Paragraph](antd-typography-paragraph.md) |
| 0.27 | 1 | [Typography.Link](antd-typography-link.md) |
| 0.27 | 1 | [ComboboxChips](../mui-base-ui/base-ui-react-comboboxchips.md) |
| 0.27 | 1 | [Slider](antd-slider.md) |
| 0.27 | 5 | [AvatarRoot](../mui-base-ui/base-ui-react-avatarroot.md), [ComboboxChip](../mui-base-ui/base-ui-react-comboboxchip.md), [ComboboxRow](../mui-base-ui/base-ui-react-comboboxrow.md), [MenuGroupPlain](../mui-base-ui/base-ui-react-menugroupplain.md), [SelectGroup](../mui-base-ui/base-ui-react-selectgroup.md) |
| 0.27 | 1 | [FieldItem](../mui-base-ui/base-ui-react-fielditem.md) |
| 0.27 | 2 | [FieldsetRoot](../mui-base-ui/base-ui-react-fieldsetroot.md), [ToolbarGroup](../mui-base-ui/base-ui-react-toolbargroup.md) |
| 0.27 | 1 | [NavigationMenuList](../mui-base-ui/base-ui-react-navigationmenulist.md) |
| 0.27 | 1 | [NzOptionItemGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzoptionitemgroup.md) |
| 0.28 | 1 | [NzTableTitleFooter](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabletitlefooter.md) |
| 0.28 | 1 | [ToolbarLink](../mui-base-ui/base-ui-react-toolbarlink.md) |
| 0.28 | 2 | [NzTabAddButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabaddbutton.md), [NzTabCloseButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabclosebutton.md) |
| 0.28 | 1 | [ComboboxGroup](../mui-base-ui/base-ui-react-comboboxgroup.md) |
| 0.28 | 1 | [ScrollAreaRoot](../mui-base-ui/base-ui-react-scrollarearoot.md) |
| 0.28 | 1 | [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) |
| 0.28 | 1 | [ScrollAreaScrollbar](../mui-base-ui/base-ui-react-scrollareascrollbar.md) |
| 0.28 | 1 | [TabsList](../mui-base-ui/base-ui-react-tabslist.md) |
| 0.28 | 1 | [FloatingProvider](../tailwindlabs-headlessui/headlessui-react-floatingprovider.md) |
| 0.28 | 2 | [NavigationMenuLink](../mui-base-ui/base-ui-react-navigationmenulink.md), [ToolbarInput](../mui-base-ui/base-ui-react-toolbarinput.md) |
| 0.28 | 4 | [Menu.Group](../leboncoin-spark-web/spark-ui-components-menu-group.md), [Menu.Portal](../leboncoin-spark-web/spark-ui-components-menu-portal.md), [Menu.Positioner](../leboncoin-spark-web/spark-ui-components-menu-positioner.md), [Menu.RadioGroup](../leboncoin-spark-web/spark-ui-components-menu-radiogroup.md) |
| 0.28 | 1 | [NzMenuGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmenugroup.md) |
| 0.28 | 1 | [ToolbarRoot](../mui-base-ui/base-ui-react-toolbarroot.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/popover/index.tsx`
- Read on 2026-12-02
- Fingerprint `671db8ccf029`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
