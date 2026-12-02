---
component: ant-design/ant-design#components/float-button/FloatButton.tsx:FloatButton
name: FloatButton
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 69.54
dimensions:
  accessibility: 0.5
  api-design: 0.6083
  code-quality: 0.9395
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 1
  performance: 0.5
  resilience: 0.2778
  security: 1
  testing: 0.6769
  token-compliance: 1
  versioning: 1
findings: 14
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
  - keyboard-operability
  - null-tolerance
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/input/Input.tsx:Input
  - ant-design/ant-design#components/input-number/index.tsx:InputNumber
  - ant-design/ant-design#components/tag/index.tsx:Tag
  - ant-design/ant-design#components/collapse/CollapsePanel.tsx:CollapsePanel
  - ant-design/ant-design#components/breadcrumb/BreadcrumbItem.tsx:Breadcrumb.Item
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 13dbc888726b
---

# FloatButton

[← all components](../../README.md) · 69.5 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title FloatButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["FloatButton"]{0.500, 1.000, 0.608, 0.143, 0.677, 0.500, 0.940, 1.000, 1.000, 0.278, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 2 | 50%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 5 | 61%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 68% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 94% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 28%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 3 of 3 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, rootClassName, style, classNames, styles, icon, description, content, type, shape, tooltip, href, target, badge, disabled, htmlType, aria-label. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input count | API Design | 20% | The component takes few enough inputs to be understood at a glance. | The component takes 18 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input defaults | API Design | 20% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input naming | API Design | 25% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: icon (slot), description (slot), content (slot). |
| Missing optional inputs | Resilience & Error Handling | 28% | Every optional input can be left out without breaking the component. | Add defensive access for the 13 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Button  text from prop
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Button](antd-button.md) | `../button/Button` | 82.3 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [FloatButtonGroup](antd-floatbuttongroup.md) | 69.2 |

## How it compares

```mermaid
quadrantChart
    title FloatButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FloatButton: [0.93, 0.50] radius: 8, color: #1a7f37
    Input: [0.82, 0.90]
    InputNumber: [0.48, 0.70]
    Tag: [0.42, 0.67]
    CollapsePanel: [0.34, 0.73]
    Breadcrumb.Item: [0.19, 0.68]
    Collapse: [0.15, 0.76]
    Space: [0.11, 0.60]
    List.Item: [0.08, 0.60]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [Input](antd-input.md) |
| 0.31 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.31 | 1 | [Tag](antd-tag.md) |
| 0.32 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.34 | 1 | [Breadcrumb.Item](antd-breadcrumb-item.md) |
| 0.34 | 1 | [Collapse](antd-collapse.md) |
| 0.35 | 1 | [Space](antd-space.md) |
| 0.35 | 1 | [List.Item](antd-list-item.md) |
| 0.35 | 1 | [Badge](antd-badge.md) |
| 0.35 | 1 | [Timeline](antd-timeline.md) |
| 0.36 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.36 | 1 | [Tabs](antd-tabs.md) |
| 0.36 | 2 | [Table.BulkBarClearButton](../leboncoin-spark-web/spark-ui-components-table-bulkbarclearbutton.md), [Table.BulkBarSelectAllButton](../leboncoin-spark-web/spark-ui-components-table-bulkbarselectallbutton.md) |
| 0.36 | 1 | [Input.Password](antd-input-password.md) |
| 0.38 | 1 | [Spin](antd-spin.md) |
| 0.38 | 1 | [List](antd-list.md) |
| 0.38 | 1 | [Tree](antd-tree.md) |
| 0.39 | 1 | [Carousel](antd-carousel.md) |
| 0.39 | 1 | [Dropdown.Button](antd-dropdown-button.md) |
| 0.39 | 1 | [Card.Meta](antd-card-meta.md) |
| 0.39 | 1 | [Button.Group](antd-button-group.md) |
| 0.39 | 1 | [Result](antd-result.md) |
| 0.39 | 1 | [NzBadge](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbadge.md) |
| 0.39 | 1 | [FormItemInput](antd-formiteminput.md) |
| 0.39 | 1 | [Form](antd-form.md) |
| 0.40 | 1 | [Indicator](antd-indicator.md) |
| 0.40 | 1 | [SwitcherIconCom](antd-switchericoncom.md) |
| 0.40 | 1 | [Empty](antd-components-empty-index-empty.md) |
| 0.40 | 1 | [Breadcrumb](antd-breadcrumb.md) |
| 0.40 | 1 | [TooltipBox](../leboncoin-spark-android/spark-tooltipbox.md) |
| 0.40 | 1 | [Surface](../leboncoin-spark-android/spark-core-surface.md) |
| 0.40 | 1 | [Tooltip](antd-tooltip.md) |
| 0.40 | 1 | [Form.Item](antd-form-item.md) |
| 0.41 | 1 | [DrawerPanel](antd-drawerpanel.md) |
| 0.41 | 1 | [NoFormStyle](antd-noformstyle.md) |
| 0.41 | 1 | [PurePanel](antd-components-notification-purepanel-purepanel.md) |
| 0.41 | 1 | [Image](antd-image.md) |
| 0.41 | 1 | [Announce](../radix-ui-primitives/radix-ui-react-announce-announce.md) |
| 0.41 | 1 | [Stepper.DecrementButton](../leboncoin-spark-web/spark-ui-components-stepper-decrementbutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/float-button/FloatButton.tsx`
- Read on 2026-12-02
- Fingerprint `13dbc888726b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
