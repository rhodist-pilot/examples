---
component: ant-design/ant-design#components/descriptions/Cell.tsx:Cell
name: Cell
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 74.38
dimensions:
  accessibility: null
  api-design: 0.5143
  code-quality: 0.9842
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 0.6667
  performance: 0.8123
  resilience: 0.0909
  security: 1
  testing: 0.84
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - few-inputs
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - input-naming
  - null-tolerance
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/avatar/AvatarGroup.tsx:Avatar.Group
  - ant-design/ant-design#components/space/Item.tsx:Item
  - ant-design/ant-design#components/badge/Ribbon.tsx:Badge.Ribbon
  - ant-design/ant-design#components/notification/PurePanel.tsx:PurePanel
  - ant-design/ant-design#components/divider/index.tsx:Divider
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: b9a70f86c81d
---

# Cell

[← all components](../../README.md) · 74.4 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Cell
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Cell"]{1.000, 0.514, 0.143, 0.840, 0.812, 0.984, 1.000, 0.667, 0.091, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 6 | 51%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 84% |
| Performance | 0.05 | 60% | 4 of 5 | 81% |
| Code Quality | 0.08 | 70% | 8 of 8 | 98% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 67% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 9%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 3 of 3 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: itemPrefixCls, span, className, component, style, labelStyle, contentStyle, classNames, styles, bordered, label, content, colon, type. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: label (slot), content (slot). |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing optional inputs | Resilience & Error Handling | 9% | Every optional input can be left out without breaking the component. | Add defensive access for the 10 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Input count | API Design | 60% | The component takes few enough inputs to be understood at a glance. | The component takes 14 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Component
└─ div      text from computed
   ├─ span  text from prop  ·  when isReactRenderable(…) is true
   └─ span  text from prop  ·  when isReactRenderable(…) is true
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Cell
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Cell: [0.93, 0.50] radius: 8, color: #1a7f37
    Avatar.Group: [0.82, 0.29]
    Item: [0.57, 0.61]
    Badge.Ribbon: [0.44, 0.39]
    PurePanel · antd: [0.26, 0.10]
    Divider: [0.20, 0.41]
    FormItemLabel: [0.19, 0.47]
    Button.Group: [0.14, 0.58]
    Result: [0.08, 0.35]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [Avatar.Group](antd-avatar-group.md) |
| 0.29 | 1 | [Item](antd-item.md) |
| 0.30 | 1 | [Badge.Ribbon](antd-badge-ribbon.md) |
| 0.32 | 1 | [PurePanel · antd](antd-components-notification-purepanel-purepanel.md) |
| 0.32 | 1 | [Divider](antd-divider.md) |
| 0.32 | 1 | [FormItemLabel](antd-formitemlabel.md) |
| 0.33 | 1 | [Button.Group](antd-button-group.md) |
| 0.33 | 1 | [Result](antd-result.md) |
| 0.34 | 1 | [Badge](antd-badge.md) |
| 0.34 | 1 | [ScrollingList](../leboncoin-spark-web/spark-ui-components-scrollinglist.md) |
| 0.34 | 1 | [Space](antd-space.md) |
| 0.34 | 1 | [Indicator](antd-indicator.md) |
| 0.35 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.35 | 1 | [App](antd-app.md) |
| 0.35 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.35 | 1 | [Announce](../radix-ui-primitives/radix-ui-react-announce-announce.md) |
| 0.35 | 1 | [Table.BulkBarSelectedCount](../leboncoin-spark-web/spark-ui-components-table-bulkbarselectedcount.md) |
| 0.35 | 1 | [Empty](antd-components-empty-index-empty.md) |
| 0.35 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.36 | 1 | [IconWrapper](antd-iconwrapper.md) |
| 0.36 | 1 | [Overlay](antd-components-popover-purepanel-overlay.md) |
| 0.36 | 1 | [Spin](antd-spin.md) |
| 0.36 | 1 | [FormItemInput](antd-formiteminput.md) |
| 0.37 | 1 | [LocaleProvider](antd-localeprovider.md) |
| 0.37 | 1 | [ToastBar](../timolins-react-hot-toast/react-hot-toast-toastbar.md) |
| 0.37 | 1 | [PurePanel · antd](antd-components-message-purepanel-purepanel.md) |
| 0.37 | 1 | [DrawerPanel](antd-drawerpanel.md) |
| 0.37 | 1 | [Card.Meta](antd-card-meta.md) |
| 0.37 | 1 | [Carousel](antd-carousel.md) |
| 0.37 | 1 | [Table.Grid](../leboncoin-spark-web/spark-ui-components-table-grid.md) |
| 0.37 | 1 | [Tag](antd-tag.md) |
| 0.37 | 1 | [FilterDropdown](antd-filterdropdown.md) |
| 0.38 | 1 | [PaginationProvider](../leboncoin-spark-web/spark-ui-components-paginationprovider.md) |
| 0.38 | 1 | [NoFormStyle](antd-noformstyle.md) |
| 0.38 | 1 | [DemoContainer](../huntabyte-bits-ui/docs-democontainer.md) |
| 0.38 | 1 | [SparkUIBadge](../leboncoin-spark-ios/spark-sparkuibadge.md) |
| 0.38 | 1 | [Timeline](antd-timeline.md) |
| 0.38 | 1 | [Affix](antd-affix.md) |
| 0.38 | 2 | [DirectionProvider](../radix-ui-primitives/radix-ui-react-direction-directionprovider.md), [FocusScopeBranchProvider](../radix-ui-primitives/radix-ui-react-focus-scope-focusscopebranchprovider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/descriptions/Cell.tsx`
- Read on 2026-12-02
- Fingerprint `b9a70f86c81d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
