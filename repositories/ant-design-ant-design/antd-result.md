---
component: ant-design/ant-design#components/result/index.tsx:Result
name: Result
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 73.46
dimensions:
  accessibility: null
  api-design: 0.6905
  code-quality: 0.9474
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 0.8
  performance: 0.5
  resilience: 0.0833
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - input-naming
  - null-tolerance
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - ant-design/ant-design#components/empty/index.tsx:Empty
  - ant-design/ant-design#components/card/CardMeta.tsx:Card.Meta
  - ant-design/ant-design#components/badge/Ribbon.tsx:Badge.Ribbon
  - ant-design/ant-design#components/notification/PurePanel.tsx:PurePanel
  - ant-design/ant-design#components/popover/PurePanel.tsx:Overlay
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: ab4639603ed6
---

# Result

[← all components](../../README.md) · 73.5 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Result
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Result"]{1.000, 0.691, 0.143, 0.740, 0.500, 0.947, 1.000, 0.800, 0.083, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 69%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 8%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: icon, status, title, subTitle, extra, prefixCls, className, rootClassName, style, children, classNames, styles. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Missing optional inputs | Resilience & Error Handling | 8% | Every optional input can be left out without breaking the component. | Add defensive access for the 11 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Input defaults | API Design | 14% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. |
| Input naming | API Design | 20% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: icon (slot), title (slot), subTitle (slot), extra (slot). |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 3 deep: 0 interactive, 3 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div             text from computed
├─ Icon
├─ div          text from prop  ·  when isReactRenderable(…) is true
├─ div          text from prop  ·  when isReactRenderable(…) is true
├─ Extra
└─ div          text from prop  ·  when isReactRenderable(…) is true
   └─ children  text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Extra | — | _not audited_ |
| Icon | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Result
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Result: [0.93, 0.50] radius: 8, color: #1a7f37
    Empty: [0.82, 0.36]
    Card.Meta: [0.37, 0.72]
    Badge.Ribbon: [0.31, 0.51]
    PurePanel · antd: [0.16, 0.41]
    Overlay: [0.16, 0.43]
    Spin: [0.09, 0.84]
    PurePanel · antd: [0.09, 0.10]
    Item: [0.08, 0.59]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.10 | 1 | [Empty](antd-components-empty-index-empty.md) |
| 0.18 | 1 | [Card.Meta](antd-card-meta.md) |
| 0.19 | 1 | [Badge.Ribbon](antd-badge-ribbon.md) |
| 0.22 | 1 | [PurePanel · antd](antd-components-notification-purepanel-purepanel.md) |
| 0.22 | 1 | [Overlay](antd-components-popover-purepanel-overlay.md) |
| 0.23 | 1 | [Spin](antd-spin.md) |
| 0.23 | 1 | [PurePanel · antd](antd-components-message-purepanel-purepanel.md) |
| 0.23 | 1 | [Item](antd-item.md) |
| 0.24 | 1 | [Table.Grid](../leboncoin-spark-web/spark-ui-components-table-grid.md) |
| 0.26 | 1 | [Meta](antd-meta.md) |
| 0.27 | 1 | [Space.Addon](antd-space-addon.md) |
| 0.28 | 1 | [InternalBreadcrumbItem](antd-internalbreadcrumbitem.md) |
| 0.28 | 1 | [Announce](../radix-ui-primitives/radix-ui-react-announce-announce.md) |
| 0.28 | 1 | [Carousel](antd-carousel.md) |
| 0.28 | 1 | [Button.Group](antd-button-group.md) |
| 0.29 | 1 | [Icon](../leboncoin-spark-web/spark-ui-components-icon.md) |
| 0.29 | 1 | [DrawerPanel](antd-drawerpanel.md) |
| 0.29 | 1 | [Space](antd-space.md) |
| 0.30 | 1 | [Circle](antd-circle.md) |
| 0.30 | 1 | [Carousel.Slides](../leboncoin-spark-web/spark-ui-components-carousel-slides.md) |
| 0.30 | 1 | [Avatar.Placeholder](../leboncoin-spark-web/spark-ui-components-avatar-placeholder.md) |
| 0.30 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.30 | 1 | [Carousel.Slide](../leboncoin-spark-web/spark-ui-components-carousel-slide.md) |
| 0.31 | 1 | [Field](../acme-design-system/fixture-feature-react-composition-field.md) |
| 0.31 | 1 | [AccessibleIcon](../radix-ui-primitives/radix-ui-react-accessible-icon-accessibleicon.md) |
| 0.31 | 1 | [Skeleton.Node](antd-skeleton-node.md) |
| 0.31 | 1 | [Drawer.Body](../leboncoin-spark-web/spark-ui-components-drawer-body.md) |
| 0.31 | 1 | [SparkBadgedBox](../leboncoin-spark-android/spark-sparkbadgedbox.md) |
| 0.31 | 1 | [Carousel.Controls](../leboncoin-spark-web/spark-ui-components-carousel-controls.md) |
| 0.31 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.31 | 1 | [Select.Trigger](../leboncoin-spark-web/spark-ui-components-select-trigger.md) |
| 0.31 | 1 | [FileUpload.PreviewImage](../leboncoin-spark-web/spark-ui-components-fileupload-previewimage.md) |
| 0.31 | 1 | [CircularMeter.Content](../leboncoin-spark-web/spark-ui-components-circularmeter-content.md) |
| 0.32 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.32 | 2 | [AlertDialog.Body](../leboncoin-spark-web/spark-ui-components-alertdialog-body.md), [Dialog.Body](../leboncoin-spark-web/spark-ui-components-dialog-body.md) |
| 0.32 | 1 | [Breadcrumb.Item](antd-breadcrumb-item.md) |
| 0.32 | 2 | [Slider.MaxValue](../leboncoin-spark-web/spark-ui-components-slider-maxvalue.md), [Slider.MinValue](../leboncoin-spark-web/spark-ui-components-slider-minvalue.md) |
| 0.32 | 1 | [Combobox.Empty](../leboncoin-spark-web/spark-ui-components-combobox-empty.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/result/index.tsx`
- Read on 2026-12-02
- Fingerprint `ab4639603ed6`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
