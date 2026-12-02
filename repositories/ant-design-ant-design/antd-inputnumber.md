---
component: ant-design/ant-design#components/input-number/index.tsx:InputNumber
name: InputNumber
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 74.82
dimensions:
  accessibility: null
  api-design: 0.6571
  code-quality: 0.9
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.5
  resilience: 0.0714
  security: 1
  testing: 0.92
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - changelog
  - component-description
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
  - ant-design/ant-design#components/collapse/CollapsePanel.tsx:CollapsePanel
  - ant-design/ant-design#components/badge/ScrollNumber.tsx:ScrollNumber
  - ant-design/ant-design#components/form/FormItem/index.tsx:Form.Item
  - ant-design/ant-design#components/breadcrumb/BreadcrumbItem.tsx:Breadcrumb.Item
  - ant-design/ant-design#components/listy/index.tsx:Listy
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: fe6267be3f48
---

# InputNumber

[← all components](../../README.md) · 74.8 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title InputNumber
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["InputNumber"]{1.000, 0.657, 0.143, 0.920, 0.500, 0.900, 1.000, 0.071, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 6 | 66%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 4 of 4 | 92% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 90% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 7%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 3 of 3 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, rootClassName, classNames, styles, addonBefore, addonAfter, prefix, suffix, size, disabled, bordered, status, controls, variant. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: addonBefore (slot), addonAfter (slot), prefix (slot), suffix (slot). |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing optional inputs | Resilience & Error Handling | 7% | Every optional input can be left out without breaking the component. | Add defensive access for the 13 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input count | API Design | 60% | The component takes few enough inputs to be understood at a glance. | The component takes 14 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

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
InternalInputNumber
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| InternalInputNumber | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ColorSteppers](antd-colorsteppers.md) | 60.6 |

## How it compares

```mermaid
quadrantChart
    title InputNumber
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    InputNumber: [0.93, 0.50] radius: 8, color: #1a7f37
    CollapsePanel: [0.82, 0.52]
    ScrollNumber: [0.40, 0.53]
    Form.Item: [0.34, 0.10]
    Breadcrumb.Item: [0.13, 0.49]
    Listy: [0.13, 0.39]
    Spin: [0.10, 0.61]
    Button.Group: [0.08, 0.50]
    Card.Meta: [0.08, 0.56]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.20 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.25 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.26 | 1 | [Form.Item](antd-form-item.md) |
| 0.29 | 1 | [Breadcrumb.Item](antd-breadcrumb-item.md) |
| 0.29 | 1 | [Listy](antd-listy.md) |
| 0.29 | 1 | [Spin](antd-spin.md) |
| 0.30 | 1 | [Button.Group](antd-button-group.md) |
| 0.30 | 1 | [Card.Meta](antd-card-meta.md) |
| 0.30 | 1 | [Segmented](antd-segmented.md) |
| 0.30 | 1 | [App](antd-app.md) |
| 0.30 | 1 | [FormItemInput](antd-formiteminput.md) |
| 0.30 | 1 | [Carousel](antd-carousel.md) |
| 0.30 | 1 | [Indicator](antd-indicator.md) |
| 0.31 | 1 | [Collapse](antd-collapse.md) |
| 0.31 | 1 | [SwitcherIconCom](antd-switchericoncom.md) |
| 0.31 | 1 | [FloatButton](antd-floatbutton.md) |
| 0.31 | 1 | [TooltipBox](../leboncoin-spark-android/spark-tooltipbox.md) |
| 0.31 | 1 | [Tabs](antd-tabs.md) |
| 0.31 | 1 | [Result](antd-result.md) |
| 0.32 | 1 | [List.Item](antd-list-item.md) |
| 0.32 | 1 | [LinkBox.Raised](../leboncoin-spark-web/spark-ui-components-linkbox-raised.md) |
| 0.32 | 1 | [Timeline](antd-timeline.md) |
| 0.32 | 1 | [List](antd-list.md) |
| 0.32 | 1 | [Empty](antd-components-empty-index-empty.md) |
| 0.32 | 1 | [PurePanel](antd-components-notification-purepanel-purepanel.md) |
| 0.32 | 1 | [Announce](../radix-ui-primitives/radix-ui-react-announce-announce.md) |
| 0.32 | 1 | [Space](antd-space.md) |
| 0.33 | 1 | [DrawerPanel](antd-drawerpanel.md) |
| 0.33 | 1 | [Input.TextArea](antd-input-textarea.md) |
| 0.33 | 1 | [Badge](antd-badge.md) |
| 0.33 | 1 | [Tag](antd-tag.md) |
| 0.33 | 1 | [NavigationRail](../leboncoin-spark-android/spark-navigationrail.md) |
| 0.33 | 2 | [PermanentNavigationDrawer](../leboncoin-spark-android/spark-permanentnavigationdrawer.md), [SparkPermanentNavigationDrawer](../leboncoin-spark-android/spark-sparkpermanentnavigationdrawer.md) |
| 0.33 | 1 | [BadgedBox](../leboncoin-spark-android/spark-badgedbox.md) |
| 0.33 | 1 | [Base](antd-base.md) |
| 0.33 | 1 | [ModalNavigationDrawer](../leboncoin-spark-android/spark-modalnavigationdrawer.md) |
| 0.33 | 1 | [OverrideProvider](antd-overrideprovider.md) |
| 0.34 | 2 | [ListItem](../leboncoin-spark-android/spark-listitem.md), [SparkListItem](../leboncoin-spark-android/spark-sparklistitem.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/input-number/index.tsx`
- Read on 2026-12-02
- Fingerprint `fe6267be3f48`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
