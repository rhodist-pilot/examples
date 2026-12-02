---
component: ant-design/ant-design#components/statistic/Statistic.tsx:Statistic
name: Statistic
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 73.38
dimensions:
  accessibility: null
  api-design: 0.5857
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 0.6
  performance: 0.5
  resilience: 0.1333
  security: 1
  testing: 0.8769
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - changelog
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - input-naming
  - null-tolerance
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/result/index.tsx:Result
  - ant-design/ant-design#components/badge/Ribbon.tsx:Badge.Ribbon
  - ant-design/ant-design#components/drawer/DrawerPanel.tsx:DrawerPanel
  - ant-design/ant-design#components/empty/index.tsx:Empty
  - ant-design/ant-design#components/color-picker/components/ColorTrigger.tsx:ColorTrigger
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: fb23ffe52afc
---

# Statistic

[← all components](../../README.md) · 73.4 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Statistic
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Statistic"]{1.000, 0.586, 0.143, 0.877, 0.500, 1.000, 1.000, 0.600, 0.133, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 6 | 59%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 88% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 60% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 13%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 3 of 3 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, classNames, styles, rootClassName, style, value, valueStyle, valueRender, title, prefix, suffix, loading, onMouseEnter, onMouseLeave. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing optional inputs | Resilience & Error Handling | 13% | Every optional input can be left out without breaking the component. | Add defensive access for the 13 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Input defaults | API Design | 20% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input naming | API Design | 40% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: title (slot), prefix (slot), suffix (slot). |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 4 deep: 0 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div            text from computed
├─ div         when isReactRenderable(…) is true
│  └─ div      text from prop
└─ Skeleton
   └─ div      text from computed
      ├─ span  text from prop  ·  when isReactRenderable(…) is true
      └─ span  text from prop  ·  when isReactRenderable(…) is true
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Skeleton](antd-skeleton.md) | `../skeleton` | 79.1 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [StatisticTimer](antd-statistictimer.md) | 81.0 |

## How it compares

```mermaid
quadrantChart
    title Statistic
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Statistic: [0.93, 0.50] radius: 8, color: #1a7f37
    Result: [0.82, 0.50]
    Badge.Ribbon: [0.74, 0.51]
    DrawerPanel: [0.65, 0.25]
    Empty: [0.55, 0.40]
    ColorTrigger: [0.54, 0.10]
    InternalBreadcrumbItem: [0.40, 0.54]
    Item: [0.29, 0.57]
    Card.Meta: [0.08, 0.67]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.36 | 1 | [Result](antd-result.md) |
| 0.37 | 1 | [Badge.Ribbon](antd-badge-ribbon.md) |
| 0.38 | 1 | [DrawerPanel](antd-drawerpanel.md) |
| 0.38 | 1 | [Empty](antd-components-empty-index-empty.md) |
| 0.38 | 1 | [ColorTrigger](antd-colortrigger.md) |
| 0.39 | 1 | [InternalBreadcrumbItem](antd-internalbreadcrumbitem.md) |
| 0.40 | 1 | [Item](antd-item.md) |
| 0.42 | 1 | [Card.Meta](antd-card-meta.md) |
| 0.42 | 1 | [Dropdown.Button](antd-dropdown-button.md) |
| 0.42 | 1 | [Spin](antd-spin.md) |
| 0.43 | 1 | [PurePanel · antd](antd-components-notification-purepanel-purepanel.md) |
| 0.43 | 1 | [Affix](antd-affix.md) |
| 0.43 | 1 | [Watermark](antd-watermark.md) |
| 0.43 | 1 | [Breadcrumb.Item](antd-breadcrumb-item.md) |
| 0.43 | 1 | [Cell](antd-cell.md) |
| 0.44 | 1 | [Overlay](antd-components-popover-purepanel-overlay.md) |
| 0.44 | 1 | [Input.Search](antd-input-search.md) |
| 0.44 | 1 | [PurePanel · antd](antd-components-message-purepanel-purepanel.md) |
| 0.44 | 1 | [List](antd-list.md) |
| 0.44 | 1 | [Badge](antd-badge.md) |
| 0.44 | 1 | [Alert](antd-alert.md) |
| 0.45 | 1 | [OverrideProvider](antd-overrideprovider.md) |
| 0.45 | 1 | [Meta](antd-meta.md) |
| 0.45 | 1 | [Field](../acme-design-system/fixture-feature-react-composition-field.md) |
| 0.45 | 1 | [Carousel](antd-carousel.md) |
| 0.45 | 1 | [FloatButtonGroup](antd-floatbuttongroup.md) |
| 0.45 | 1 | [Table.Grid](../leboncoin-spark-web/spark-ui-components-table-grid.md) |
| 0.45 | 1 | [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.45 | 1 | [Space](antd-space.md) |
| 0.45 | 1 | [Sources](../ant-design-x/ant-design-x-sources.md) |
| 0.45 | 1 | [Popconfirm](antd-popconfirm.md) |
| 0.46 | 1 | [Select.Trigger](../leboncoin-spark-web/spark-ui-components-select-trigger.md) |
| 0.46 | 1 | [Input.Group](antd-input-group.md) |
| 0.46 | 1 | [BackTop](antd-components-float-button-backtop-backtop.md) |
| 0.46 | 1 | [Editable](antd-editable.md) |
| 0.46 | 1 | [Space.Addon](antd-space-addon.md) |
| 0.46 | 1 | [Announce](../radix-ui-primitives/radix-ui-react-announce-announce.md) |
| 0.46 | 1 | [ConfirmContent](antd-confirmcontent.md) |
| 0.46 | 1 | [ItemHolder](antd-itemholder.md) |
| 0.46 | 1 | [Think](../ant-design-x/ant-design-x-think.md) |

## Where these numbers came from

- Source: `components/statistic/Statistic.tsx`
- Read on 2026-12-02
- Fingerprint `fb23ffe52afc`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
