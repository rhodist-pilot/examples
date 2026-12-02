---
component: ant-design/ant-design#components/alert/Alert.tsx:Alert
name: Alert
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 71.03
dimensions:
  accessibility: null
  api-design: 0.6234
  code-quality: 0.8009
  composition: 1
  dependencies: 1
  documentation: 0.2343
  i18n: 0
  performance: 0.5
  resilience: 0.2
  security: 1
  testing: 0.9077
  token-compliance: 1
  versioning: 1
findings: 14
failing:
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
  - simple-functions
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/tag/index.tsx:Tag
  - ant-design/ant-design#components/collapse/Collapse.tsx:Collapse
  - ant-design/ant-design#components/breadcrumb/BreadcrumbItem.tsx:Breadcrumb.Item
  - ant-design/ant-design#components/avatar/Avatar.tsx:Avatar
  - ant-design/ant-design#components/anchor/Anchor.tsx:Anchor
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e353d43afc7c
---

# Alert

[← all components](../../README.md) · 71.0 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Alert
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Alert"]{1.000, 0.623, 0.234, 0.908, 0.500, 0.801, 1.000, 0.000, 0.200, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 6 | 62%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 23%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 91% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 80% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 20%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 3 of 3 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 25 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Complexity | Code Quality | 15% | No function in the component is too complex to follow. | The most complex function scores 27 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Missing optional inputs | Resilience & Error Handling | 20% | Every optional input can be left out without breaking the component. | Add defensive access for the 20 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Input documentation | Documentation | 32% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: closeText, message, onClose, style, prefixCls, className, classNames, styles, rootClassName, banner, icon, closeIcon, action, onMouseEnter, onMouseLeave, onClick, id. |
| Input naming | API Design | 36% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: closeText (slot), title (slot), message (slot), description (slot), icon (slot), closeIcon (slot), action (slot). |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |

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
CSSMotion  text from computed
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| CSSMotion | `@rc-component/motion` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Alert.ErrorBoundary](antd-alert-errorboundary.md) | 59.2 |

## How it compares

```mermaid
quadrantChart
    title Alert
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Alert: [0.93, 0.50] radius: 8, color: #1a7f37
    Tag: [0.82, 0.72]
    Collapse: [0.34, 0.90]
    Breadcrumb.Item: [0.22, 0.75]
    Avatar: [0.17, 0.59]
    Anchor: [0.12, 0.12]
    OverrideProvider: [0.11, 0.59]
    Input.Group: [0.11, 0.89]
    TreeSelect: [0.08, 0.71]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.30 | 1 | [Tag](antd-tag.md) |
| 0.36 | 1 | [Collapse](antd-collapse.md) |
| 0.37 | 1 | [Breadcrumb.Item](antd-breadcrumb-item.md) |
| 0.38 | 1 | [Avatar](antd-avatar.md) |
| 0.38 | 1 | [Anchor](antd-anchor.md) |
| 0.39 | 1 | [OverrideProvider](antd-overrideprovider.md) |
| 0.39 | 1 | [Input.Group](antd-input-group.md) |
| 0.39 | 1 | [TreeSelect](antd-treeselect.md) |
| 0.39 | 1 | [BackTop](antd-components-float-button-backtop-backtop.md) |
| 0.40 | 1 | [Space](antd-space.md) |
| 0.40 | 1 | [Dropdown.Button](antd-dropdown-button.md) |
| 0.41 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.42 | 1 | [Timeline](antd-timeline.md) |
| 0.42 | 1 | [DrawerPanel](antd-drawerpanel.md) |
| 0.42 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.43 | 1 | [Popconfirm](antd-popconfirm.md) |
| 0.44 | 1 | [Cascader](antd-cascader.md) |
| 0.44 | 1 | [ColorTrigger](antd-colortrigger.md) |
| 0.44 | 1 | [FloatButton](antd-floatbutton.md) |
| 0.44 | 1 | [Statistic](antd-statistic.md) |
| 0.44 | 1 | [ConfirmCancelBtn](antd-confirmcancelbtn.md) |
| 0.45 | 1 | [Input.Search](antd-input-search.md) |
| 0.45 | 1 | [Watermark](antd-watermark.md) |
| 0.45 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.45 | 1 | [InternalBreadcrumbItem](antd-internalbreadcrumbitem.md) |
| 0.45 | 1 | [Select](antd-select.md) |
| 0.45 | 1 | [ConfirmOkBtn](antd-confirmokbtn.md) |
| 0.45 | 1 | [Dropdown](antd-dropdown.md) |
| 0.45 | 1 | [Tabs](antd-tabs.md) |
| 0.46 | 1 | [Avatar.Group](antd-avatar-group.md) |
| 0.46 | 1 | [Chip](../leboncoin-spark-android/spark-chip.md) |
| 0.46 | 1 | [PurePanel](antd-components-notification-purepanel-purepanel.md) |
| 0.46 | 1 | [Card](antd-card.md) |
| 0.46 | 1 | [List](antd-list.md) |
| 0.46 | 1 | [List.Item](antd-list-item.md) |
| 0.46 | 1 | [NzFloatButtonGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.46 | 1 | [Badge](antd-badge.md) |
| 0.46 | 1 | [ListItem](antd-components-transfer-listitem-listitem.md) |
| 0.46 | 1 | [Spin](antd-spin.md) |
| 0.47 | 1 | [FileUploadSingleButton](../leboncoin-spark-android/spark-fileuploadsinglebutton.md) |

## Where these numbers came from

- Source: `components/alert/Alert.tsx`
- Read on 2026-12-02
- Fingerprint `e353d43afc7c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
