---
component: ant-design/ant-design#components/popconfirm/index.tsx:Popconfirm
name: Popconfirm
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 74.54
dimensions:
  accessibility: null
  api-design: 0.7459
  code-quality: 0.9395
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 1
  performance: 0.5
  resilience: 0.2667
  security: 1
  testing: 0.6769
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - input-naming
  - null-tolerance
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/popover/index.tsx:Popover
  - ant-design/ant-design#components/tree-select/index.tsx:TreeSelect
  - ant-design/ant-design#components/layout/Sider.tsx:Layout.Sider
  - ant-design/ant-design#components/collapse/Collapse.tsx:Collapse
  - ant-design/ant-design#components/input-number/index.tsx:InputNumber
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 46b10f4159b4
---

# Popconfirm

[← all components](../../README.md) · 74.5 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Popconfirm
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Popconfirm"]{1.000, 0.746, 0.143, 0.677, 0.500, 0.940, 1.000, 1.000, 0.267, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 6 | 75% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 68% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 94% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 27%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: title, description, disabled, onConfirm, onCancel, okText, okType, cancelText, okButtonProps, cancelButtonProps, showCancel, icon, onOpenChange, onPopupClick, classNames, styles. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input defaults | API Design | 25% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 27% | Every optional input can be left out without breaking the component. | Add defensive access for the 11 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Input count | API Design | 40% | The component takes few enough inputs to be understood at a glance. | The component takes 16 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input naming | API Design | 57% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: okText (slot), cancelText (slot), icon (slot). |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
Popover      text from prop
└─ children  text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Popover](antd-popover.md) | `../popover` | 74.0 |

## How it compares

```mermaid
quadrantChart
    title Popconfirm
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Popconfirm: [0.93, 0.50] radius: 8, color: #1a7f37
    Popover: [0.82, 0.47]
    TreeSelect: [0.60, 0.46]
    Layout.Sider: [0.55, 0.67]
    Collapse: [0.50, 0.61]
    InputNumber: [0.35, 0.52]
    Breadcrumb.Item: [0.32, 0.49]
    CollapsePanel: [0.08, 0.56]
    DrawerPanel: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.38 | 1 | [Popover](antd-popover.md) |
| 0.39 | 1 | [TreeSelect](antd-treeselect.md) |
| 0.39 | 1 | [Layout.Sider](antd-layout-sider.md) |
| 0.39 | 1 | [Collapse](antd-collapse.md) |
| 0.40 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.40 | 1 | [Breadcrumb.Item](antd-breadcrumb-item.md) |
| 0.41 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.41 | 1 | [DrawerPanel](antd-drawerpanel.md) |
| 0.42 | 1 | [OverrideProvider](antd-overrideprovider.md) |
| 0.42 | 1 | [Dropdown.Button](antd-dropdown-button.md) |
| 0.42 | 1 | [FloatButtonGroup](antd-floatbuttongroup.md) |
| 0.42 | 1 | [Watermark](antd-watermark.md) |
| 0.42 | 1 | [Input.Search](antd-input-search.md) |
| 0.42 | 1 | [BackTop](antd-components-float-button-backtop-backtop.md) |
| 0.42 | 1 | [Spin](antd-spin.md) |
| 0.43 | 1 | [Alert](antd-alert.md) |
| 0.43 | 1 | [Announce](../radix-ui-primitives/radix-ui-react-announce-announce.md) |
| 0.43 | 1 | [Affix](antd-affix.md) |
| 0.43 | 1 | [Tag](antd-tag.md) |
| 0.43 | 1 | [Result](antd-result.md) |
| 0.43 | 1 | [ConfirmCancelBtn](antd-confirmcancelbtn.md) |
| 0.44 | 1 | [PaginationProvider](../leboncoin-spark-web/spark-ui-components-paginationprovider.md) |
| 0.44 | 1 | [Cascader](antd-cascader.md) |
| 0.44 | 1 | [ToastBar](../timolins-react-hot-toast/react-hot-toast-toastbar.md) |
| 0.44 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.44 | 1 | [ConfirmOkBtn](antd-confirmokbtn.md) |
| 0.44 | 1 | [InternalBreadcrumbItem](antd-internalbreadcrumbitem.md) |
| 0.44 | 1 | [Badge](antd-badge.md) |
| 0.44 | 1 | [Button.Group](antd-button-group.md) |
| 0.44 | 1 | [HookModal](antd-hookmodal.md) |
| 0.44 | 1 | [PurePanel](antd-components-notification-purepanel-purepanel.md) |
| 0.44 | 1 | [Empty](antd-components-empty-index-empty.md) |
| 0.44 | 1 | [NzFloatButtonGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.44 | 1 | [List](antd-list.md) |
| 0.45 | 1 | [Carousel](antd-carousel.md) |
| 0.45 | 1 | [Card.Meta](antd-card-meta.md) |
| 0.45 | 1 | [NoFormStyle](antd-noformstyle.md) |
| 0.45 | 1 | [TooltipBox](../leboncoin-spark-android/spark-tooltipbox.md) |
| 0.45 | 1 | [Dropdown](antd-dropdown.md) |
| 0.45 | 1 | [Anchor](antd-anchor.md) |

## Where these numbers came from

- Source: `components/popconfirm/index.tsx`
- Read on 2026-12-02
- Fingerprint `46b10f4159b4`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
