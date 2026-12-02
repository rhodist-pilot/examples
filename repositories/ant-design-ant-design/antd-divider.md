---
component: ant-design/ant-design#components/divider/index.tsx:Divider
name: Divider
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 73.84
dimensions:
  accessibility: 0.75
  api-design: 0.7714
  code-quality: 0.9132
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 0.6667
  performance: 0.5
  resilience: 0.125
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - semantic-elements
  - simple-functions
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - ant-design/ant-design#components/descriptions/Cell.tsx:Cell
  - ant-design/ant-design#components/spin/index.tsx:Spin
  - ant-design/ant-design#components/badge/Ribbon.tsx:Badge.Ribbon
  - ant-design/ant-design#components/space/index.tsx:Space
  - ant-design/ant-design#components/badge/Badge.tsx:Badge
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 5ea9316bff20
---

# Divider

[← all components](../../README.md) · 73.8 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Divider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Divider"]{0.750, 1.000, 0.771, 0.143, 0.740, 0.500, 0.913, 1.000, 0.667, 0.125, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 3 of 4 | 75%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 77% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 91% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 67% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 13%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 3 of 3 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, type, orientation, vertical, titlePlacement, orientationMargin, className, rootClassName, children, dashed, variant, style, size, plain, classNames, styles. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Missing optional inputs | Resilience & Error Handling | 13% | Every optional input can be left out without breaking the component. | Add defensive access for the 14 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Input count | API Design | 40% | The component takes few enough inputs to be understood at a glance. | The component takes 16 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Complexity | Code Quality | 45% | No function in the component is too complex to follow. | The most complex function scores 21 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 4 deep: 0 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div                text from computed  ·  role="separator"
└─ Fragment        when hasChildren is true and mergedVertical is false
   ├─ div
   ├─ span         text from prop
   │  └─ children  text from prop  ·  slot: default
   └─ div
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Divider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Divider · antd: [0.93, 0.50] radius: 8, color: #1a7f37
    Cell: [0.82, 0.54]
    Spin: [0.68, 0.90]
    Badge.Ribbon: [0.66, 0.49]
    Space: [0.63, 0.38]
    Badge · antd: [0.55, 0.40]
    Avatar.Group: [0.19, 0.44]
    Element: [0.12, 0.62]
    Carousel: [0.08, 0.68]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 1 | [Cell](antd-cell.md) |
| 0.33 | 1 | [Spin](antd-spin.md) |
| 0.33 | 1 | [Badge.Ribbon](antd-badge-ribbon.md) |
| 0.33 | 1 | [Space](antd-space.md) |
| 0.34 | 1 | [Badge · antd](antd-badge.md) |
| 0.36 | 1 | [Avatar.Group](antd-avatar-group.md) |
| 0.36 | 1 | [Element](antd-element.md) |
| 0.37 | 1 | [Carousel](antd-carousel.md) |
| 0.37 | 1 | [Empty](antd-components-empty-index-empty.md) |
| 0.37 | 1 | [Item](antd-item.md) |
| 0.37 | 1 | [Result](antd-result.md) |
| 0.37 | 1 | [WaDivider](../shoelace-style-webawesome/awesome-me-webawesome-wadivider.md) |
| 0.37 | 1 | [IconWrapper](antd-iconwrapper.md) |
| 0.38 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.38 | 1 | [NzRibbon](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzribbon.md) |
| 0.38 | 1 | [PurePanel](antd-components-notification-purepanel-purepanel.md) |
| 0.38 | 1 | [Announce](../radix-ui-primitives/radix-ui-react-announce-announce.md) |
| 0.38 | 1 | [NzFormLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformlabel.md) |
| 0.39 | 1 | [Table.BulkBarSelectedCount](../leboncoin-spark-web/spark-ui-components-table-bulkbarselectedcount.md) |
| 0.39 | 1 | [SparkUIBadge](../leboncoin-spark-ios/spark-sparkuibadge.md) |
| 0.39 | 1 | [NoFormStyle](antd-noformstyle.md) |
| 0.39 | 1 | [Progress](antd-components-progress-progress-progress.md) |
| 0.39 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.39 | 1 | [FormItemLabel](antd-formitemlabel.md) |
| 0.39 | 1 | [Button.Group](antd-button-group.md) |
| 0.39 | 1 | [Divider · naive-ui](../tusen-ai-naive-ui/naive-ui-divider.md) |
| 0.40 | 1 | [Segmented](antd-segmented.md) |
| 0.40 | 1 | [Badge · @fixture/feature-react-wrapper](../acme-design-system/fixture-feature-react-wrapper-badge.md) |
| 0.40 | 1 | [Watermark](antd-watermark.md) |
| 0.40 | 1 | [NzBadgeSup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbadgesup.md) |
| 0.40 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.40 | 1 | [Space.Addon](antd-space-addon.md) |
| 0.40 | 1 | [Circle](antd-circle.md) |
| 0.40 | 1 | [Card.Meta](antd-card-meta.md) |
| 0.40 | 1 | [DrawerPanel](antd-drawerpanel.md) |
| 0.40 | 1 | [DemoContainer](../huntabyte-bits-ui/docs-democontainer.md) |
| 0.41 | 1 | [App](antd-app.md) |
| 0.41 | 1 | [ScrollingList](../leboncoin-spark-web/spark-ui-components-scrollinglist.md) |
| 0.41 | 1 | [Tree](antd-tree.md) |
| 0.41 | 1 | [MenuSubDirectionTest](../sveltejs-kit/tests-menusubdirectiontest.md) |

## Where these numbers came from

- Source: `components/divider/index.tsx`
- Read on 2026-12-02
- Fingerprint `5ea9316bff20`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
