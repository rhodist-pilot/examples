---
component: ant-design/ant-design#components/collapse/Collapse.tsx:Collapse
name: Collapse
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 76.42
dimensions:
  accessibility: null
  api-design: 0.7222
  code-quality: 0.9079
  composition: 1
  dependencies: 1
  documentation: 0.1571
  i18n: 1
  performance: 0.5
  resilience: 0.25
  security: 1
  testing: 0.8462
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/anchor/Anchor.tsx:Anchor
  - ant-design/ant-design#components/tree-select/index.tsx:TreeSelect
  - ant-design/ant-design#components/input-number/index.tsx:InputNumber
  - ant-design/ant-design#components/collapse/CollapsePanel.tsx:CollapsePanel
  - ant-design/ant-design#components/tag/index.tsx:Tag
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 022401a69985
---

# Collapse

[← all components](../../README.md) · 76.4 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Collapse
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Collapse"]{1.000, 0.722, 0.157, 0.846, 0.500, 0.908, 1.000, 1.000, 0.250, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 72% |
| Documentation | 0.10 | 70% | 1 of 6 | 16%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 85% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 91% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 25%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 3 of 3 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 20 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input documentation | Documentation | 5% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: activeKey, defaultActiveKey, destroyInactivePanel, destroyOnHidden, onChange, style, className, rootClassName, bordered, prefixCls, expandIcon, expandIconPlacement, expandIconPosition, ghost, size, collapsible, children, classNames, styles. |
| Input defaults | API Design | 6% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 25% | Every optional input can be left out without breaking the component. | Add defensive access for the 15 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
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
RcCollapse  text from prop
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| RcCollapse | `@rc-component/collapse` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ColorPresets](antd-colorpresets.md) | 55.9 |

## How it compares

```mermaid
quadrantChart
    title Collapse
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Collapse: [0.93, 0.50] radius: 8, color: #1a7f37
    Anchor: [0.82, 0.10]
    TreeSelect: [0.68, 0.41]
    InputNumber: [0.48, 0.44]
    CollapsePanel: [0.48, 0.47]
    Tag: [0.42, 0.41]
    Dropdown: [0.23, 0.29]
    Tree: [0.13, 0.43]
    Form: [0.08, 0.47]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [Anchor](antd-anchor.md) |
| 0.29 | 1 | [TreeSelect](antd-treeselect.md) |
| 0.31 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.31 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.31 | 1 | [Tag](antd-tag.md) |
| 0.32 | 1 | [Dropdown](antd-dropdown.md) |
| 0.33 | 1 | [Tree](antd-tree.md) |
| 0.33 | 1 | [Form](antd-form.md) |
| 0.33 | 1 | [Form.Item](antd-form-item.md) |
| 0.34 | 1 | [Watermark](antd-watermark.md) |
| 0.34 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.34 | 1 | [FloatButton](antd-floatbutton.md) |
| 0.34 | 1 | [NoFormStyle](antd-noformstyle.md) |
| 0.34 | 1 | [BackTop](antd-components-float-button-backtop-backtop.md) |
| 0.34 | 1 | [OverrideProvider](antd-overrideprovider.md) |
| 0.35 | 1 | [Space](antd-space.md) |
| 0.35 | 1 | [Breadcrumb.Item](antd-breadcrumb-item.md) |
| 0.35 | 1 | [FileUploadSingleButton](../leboncoin-spark-android/spark-fileuploadsinglebutton.md) |
| 0.36 | 1 | [Alert](antd-alert.md) |
| 0.36 | 1 | [Dropdown.Button](antd-dropdown-button.md) |
| 0.36 | 1 | [Badge](antd-badge.md) |
| 0.36 | 1 | [List](antd-list.md) |
| 0.36 | 1 | [FileUploadButton](../leboncoin-spark-android/spark-fileuploadbutton.md) |
| 0.36 | 1 | [Carousel](antd-carousel.md) |
| 0.37 | 1 | [Skeleton](antd-skeleton.md) |
| 0.37 | 1 | [Cascader](antd-cascader.md) |
| 0.37 | 1 | [Timeline](antd-timeline.md) |
| 0.37 | 1 | [Tooltip](antd-tooltip.md) |
| 0.37 | 1 | [Input.TextArea](antd-input-textarea.md) |
| 0.37 | 1 | [List.Item](antd-list-item.md) |
| 0.37 | 1 | [SwitcherIconCom](antd-switchericoncom.md) |
| 0.37 | 1 | [DefaultLoadingIcon](antd-defaultloadingicon.md) |
| 0.37 | 1 | [DrawerPanel](antd-drawerpanel.md) |
| 0.37 | 1 | [Image](antd-image.md) |
| 0.37 | 1 | [NzBadge](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbadge.md) |
| 0.37 | 1 | [Affix](antd-affix.md) |
| 0.37 | 1 | [Indicator](antd-indicator.md) |
| 0.37 | 1 | [Segmented](antd-segmented.md) |
| 0.38 | 1 | [Spin](antd-spin.md) |
| 0.38 | 1 | [SparkUserAvatar](../leboncoin-spark-android/spark-sparkuseravatar.md) |

## Where these numbers came from

- Source: `components/collapse/Collapse.tsx`
- Read on 2026-12-02
- Fingerprint `022401a69985`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
