---
component: ant-design/ant-design#components/tree-select/index.tsx:TreeSelect
name: TreeSelect
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 73.92
dimensions:
  accessibility: null
  api-design: 0.6738
  code-quality: 0.8389
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.5
  resilience: 0.2174
  security: 1
  testing: 0.8769
  token-compliance: 1
  versioning: 0.963
findings: 12
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - input-naming
  - null-tolerance
  - simple-functions
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/cascader/index.tsx:Cascader
  - ant-design/ant-design#components/select/index.tsx:Select
  - ant-design/ant-design#components/collapse/Collapse.tsx:Collapse
  - ant-design/ant-design#components/input-number/index.tsx:InputNumber
  - ant-design/ant-design#components/dropdown/dropdown.tsx:Dropdown
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: cc12735fefe4
---

# TreeSelect

[← all components](../../README.md) · 73.9 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TreeSelect
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["TreeSelect"]{1.000, 0.674, 0.143, 0.877, 0.500, 0.839, 1.000, 0.217, 1.000, 0.963, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 6 | 67%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 88% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 84% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 22%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 3 of 3 | 96% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 23 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: classNames, styles, suffix, suffixIcon, size, disabled, placement, popupClassName, dropdownClassName, dropdownRender, popupRender, dropdownStyle, onDropdownVisibleChange, onOpenChange, bordered, treeLine, status, switcherIcon, rootClassName, dropdownMatchSelectWidth, popupMatchSelectWidth, showArrow, variant. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input defaults | API Design | 5% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Complexity | Code Quality | 15% | No function in the component is too complex to follow. | The most complex function scores 27 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Missing optional inputs | Resilience & Error Handling | 22% | Every optional input can be left out without breaking the component. | Add defensive access for the 18 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Input naming | API Design | 67% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: suffixIcon (slot). |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
RcTreeSelect
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| RcTreeSelect | `@rc-component/tree-select` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title TreeSelect
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TreeSelect: [0.93, 0.50] radius: 8, color: #1a7f37
    Cascader: [0.82, 0.20]
    Select: [0.55, 0.65]
    Collapse: [0.46, 0.75]
    InputNumber: [0.20, 0.59]
    Dropdown: [0.14, 0.21]
    Tag: [0.10, 0.51]
    Form: [0.10, 0.67]
    RefAutoComplete: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.21 | 1 | [Cascader](antd-cascader.md) |
| 0.27 | 1 | [Select](antd-select.md) |
| 0.29 | 1 | [Collapse](antd-collapse.md) |
| 0.35 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.37 | 1 | [Dropdown](antd-dropdown.md) |
| 0.37 | 1 | [Tag](antd-tag.md) |
| 0.37 | 1 | [Form](antd-form.md) |
| 0.38 | 1 | [RefAutoComplete](antd-refautocomplete.md) |
| 0.39 | 1 | [Anchor](antd-anchor.md) |
| 0.39 | 1 | [Base](antd-base.md) |
| 0.39 | 1 | [Popconfirm](antd-popconfirm.md) |
| 0.39 | 1 | [Alert](antd-alert.md) |
| 0.39 | 1 | [Form.Item](antd-form-item.md) |
| 0.40 | 1 | [Transfer](antd-transfer.md) |
| 0.40 | 1 | [BackTop](antd-components-float-button-backtop-backtop.md) |
| 0.40 | 1 | [OverrideProvider](antd-overrideprovider.md) |
| 0.41 | 1 | [Breadcrumb.Item](antd-breadcrumb-item.md) |
| 0.41 | 1 | [List](antd-list.md) |
| 0.41 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.41 | 1 | [Input.TextArea](antd-input-textarea.md) |
| 0.41 | 1 | [Watermark](antd-watermark.md) |
| 0.41 | 1 | [Segmented](antd-segmented.md) |
| 0.42 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.42 | 1 | [Dropdown.Button](antd-dropdown-button.md) |
| 0.42 | 1 | [Listy](antd-listy.md) |
| 0.42 | 1 | [Popover](antd-popover.md) |
| 0.42 | 1 | [FloatButton](antd-floatbutton.md) |
| 0.42 | 1 | [ListItem](antd-components-transfer-listitem-listitem.md) |
| 0.42 | 1 | [FileUploadSingleButton](../leboncoin-spark-android/spark-fileuploadsinglebutton.md) |
| 0.43 | 1 | [Input](antd-input.md) |
| 0.43 | 1 | [Space](antd-space.md) |
| 0.43 | 1 | [Tree](antd-tree.md) |
| 0.43 | 1 | [FileUploadButton](../leboncoin-spark-android/spark-fileuploadbutton.md) |
| 0.43 | 1 | [Masonry](antd-masonry.md) |
| 0.43 | 1 | [Layout.Sider](antd-layout-sider.md) |
| 0.44 | 1 | [Carousel](antd-carousel.md) |
| 0.44 | 1 | [NoFormStyle](antd-noformstyle.md) |
| 0.44 | 1 | [Badge](antd-badge.md) |
| 0.44 | 1 | [Timeline](antd-timeline.md) |
| 0.44 | 1 | [Tooltip](antd-tooltip.md) |

## Where these numbers came from

- Source: `components/tree-select/index.tsx`
- Read on 2026-12-02
- Fingerprint `cc12735fefe4`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
