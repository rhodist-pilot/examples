---
component: ant-design/ant-design#components/drawer/DrawerPanel.tsx:DrawerPanel
name: DrawerPanel
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 67.56
dimensions:
  accessibility: null
  api-design: 0.4056
  code-quality: 0.9447
  composition: 1
  dependencies: 1
  documentation: 0.0865
  i18n: 0
  performance: 0.5
  resilience: 0.1111
  security: 1
  testing: 0.9077
  token-compliance: 1
  versioning: 1
findings: 15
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
  - simple-functions
  - state-coverage
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/spin/index.tsx:Spin
  - ant-design/ant-design#components/result/index.tsx:Result
  - ant-design/ant-design#components/carousel/index.tsx:Carousel
  - ant-design/ant-design#components/notification/PurePanel.tsx:PurePanel
  - ant-design/ant-design#components/badge/Ribbon.tsx:Badge.Ribbon
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 6a7c535a6ccc
---

# DrawerPanel

[← all components](../../README.md) · 67.6 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title DrawerPanel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["DrawerPanel"]{1.000, 0.406, 0.086, 0.908, 0.500, 0.945, 1.000, 0.000, 0.111, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 5 | 41%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 9%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 91% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 94% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 11%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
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
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input documentation | Documentation | 5% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, ariaId, title, footer, extra, size, closeIcon, onClose, children, classNames, styles, loading, headerStyle, bodyStyle, footerStyle, contentWrapperStyle, maskStyle, drawerStyle. |
| Input count | API Design | 10% | The component takes few enough inputs to be understood at a glance. | The component takes 19 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Missing optional inputs | Resilience & Error Handling | 11% | Every optional input can be left out without breaking the component. | Add defensive access for the 16 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Input naming | API Design | 33% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: title (slot), footer (slot), extra (slot), closeIcon (slot). |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. |
| Documented states | Documentation | 50% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: loading. |
| Complexity | Code Quality | 65% | No function in the component is too complex to follow. | The most complex function scores 17 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
└─ div          text from computed
   └─ Skeleton  name "false"  ·  when loading is true
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Skeleton](antd-skeleton.md) | `../skeleton` | 79.1 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Drawer](antd-drawer.md) | 76.1 |

## How it compares

```mermaid
quadrantChart
    title DrawerPanel
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DrawerPanel: [0.93, 0.50] radius: 8, color: #1a7f37
    Spin: [0.82, 0.90]
    Result: [0.65, 0.70]
    Carousel: [0.39, 0.80]
    PurePanel · antd: [0.37, 0.65]
    Badge.Ribbon: [0.15, 0.71]
    Empty: [0.12, 0.62]
    Watermark: [0.10, 0.57]
    Circle: [0.08, 0.75]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 1 | [Spin](antd-spin.md) |
| 0.29 | 1 | [Result](antd-result.md) |
| 0.30 | 1 | [Carousel](antd-carousel.md) |
| 0.30 | 1 | [PurePanel · antd](antd-components-notification-purepanel-purepanel.md) |
| 0.31 | 1 | [Badge.Ribbon](antd-badge-ribbon.md) |
| 0.31 | 1 | [Empty](antd-components-empty-index-empty.md) |
| 0.31 | 1 | [Watermark](antd-watermark.md) |
| 0.31 | 1 | [Circle](antd-circle.md) |
| 0.31 | 1 | [Card.Meta](antd-card-meta.md) |
| 0.32 | 1 | [Overlay](antd-components-popover-purepanel-overlay.md) |
| 0.32 | 1 | [Space](antd-space.md) |
| 0.33 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.33 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.33 | 1 | [Item](antd-item.md) |
| 0.33 | 1 | [PurePanel · antd](antd-components-message-purepanel-purepanel.md) |
| 0.34 | 1 | [InternalBreadcrumbItem](antd-internalbreadcrumbitem.md) |
| 0.34 | 1 | [Table.Grid](../leboncoin-spark-web/spark-ui-components-table-grid.md) |
| 0.36 | 1 | [Timeline](antd-timeline.md) |
| 0.36 | 1 | [Button.Group](antd-button-group.md) |
| 0.36 | 1 | [BorderBeam](antd-borderbeam.md) |
| 0.36 | 1 | [Meta](antd-meta.md) |
| 0.37 | 1 | [List](antd-list.md) |
| 0.37 | 1 | [Badge](antd-badge.md) |
| 0.37 | 1 | [Tree](antd-tree.md) |
| 0.37 | 1 | [Cell](antd-cell.md) |
| 0.37 | 1 | [Space.Addon](antd-space-addon.md) |
| 0.37 | 1 | [FormItemInput](antd-formiteminput.md) |
| 0.37 | 1 | [Carousel.Slides](../leboncoin-spark-web/spark-ui-components-carousel-slides.md) |
| 0.37 | 1 | [Collapse](antd-collapse.md) |
| 0.37 | 1 | [SlotArea](../leboncoin-spark-android/spark-core-slotarea.md) |
| 0.38 | 1 | [Tag](antd-tag.md) |
| 0.38 | 1 | [TopAppBarLayout](../leboncoin-spark-android/spark-topappbarlayout.md) |
| 0.38 | 1 | [Statistic](antd-statistic.md) |
| 0.38 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.38 | 1 | [AccessibleIcon](../radix-ui-primitives/radix-ui-react-accessible-icon-accessibleicon.md) |
| 0.38 | 1 | [Icon](../leboncoin-spark-web/spark-ui-components-icon.md) |
| 0.38 | 1 | [Breadcrumb.Item](antd-breadcrumb-item.md) |
| 0.38 | 1 | [LabelledDivider](../leboncoin-spark-android/spark-labelleddivider.md) |
| 0.38 | 1 | [Dropdown.Button](antd-dropdown-button.md) |
| 0.38 | 1 | [Skeleton](antd-skeleton.md) |

## Where these numbers came from

- Source: `components/drawer/DrawerPanel.tsx`
- Read on 2026-12-02
- Fingerprint `6a7c535a6ccc`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
