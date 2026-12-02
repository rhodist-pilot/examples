---
component: ant-design/ant-design#components/watermark/index.tsx:Watermark
name: Watermark
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 69.61
dimensions:
  accessibility: null
  api-design: 0.7756
  code-quality: 0.7968
  composition: 0.625
  dependencies: 1
  documentation: 0.1429
  i18n: 1
  performance: 0.5
  resilience: 0.6
  security: 1
  testing: 0.4154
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
  - input-defaults
  - input-documentation
  - interaction-tests
  - lint-compliance
  - simple-functions
  - ssr-compatibility
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/spin/index.tsx:Spin
  - ant-design/ant-design#components/carousel/index.tsx:Carousel
  - ant-design/ant-design#components/progress/Circle.tsx:Circle
  - ant-design/ant-design#components/border-beam/BorderBeam.tsx:BorderBeam
  - ant-design/ant-design#components/card/CardMeta.tsx:Card.Meta
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: fb2055765c67
---

# Watermark

[← all components](../../README.md) · 69.6 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Watermark
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Watermark"]{1.000, 0.776, 0.143, 0.415, 0.500, 0.797, 1.000, 1.000, 0.600, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 78% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 42%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 80% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 60% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: zIndex, rotate, width, height, image, content, font, style, className, rootClassName, gap, offset, children, inherit, onRemove. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input defaults | API Design | 15% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Complexity | Code Quality | 35% | No function in the component is too complex to follow. | The most complex function scores 23 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Lint violations | Code Quality | 55% | The component's code meets the organization's lint rules. | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/watermark/index.tsx:273` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'appendWatermark' |
| `components/watermark/index.tsx:303` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'syncWatermark' |
| `components/watermark/index.tsx:327` | `react/exhaustive-deps` | error | React Hook useMemo has a missing dependency: 'removeWatermark' |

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
div  text from prop
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Watermark
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Watermark · antd: [0.93, 0.50] radius: 8, color: #1a7f37
    Spin: [0.82, 0.90]
    Carousel: [0.81, 0.77]
    Circle: [0.44, 0.71]
    BorderBeam: [0.42, 0.45]
    Card.Meta: [0.26, 0.81]
    Overlay: [0.08, 0.61]
    DrawerPanel: [0.08, 0.42]
    Badge.Ribbon: [0.08, 0.67]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 1 | [Spin](antd-spin.md) |
| 0.26 | 1 | [Carousel](antd-carousel.md) |
| 0.28 | 1 | [Circle](antd-circle.md) |
| 0.29 | 1 | [BorderBeam](antd-borderbeam.md) |
| 0.30 | 1 | [Card.Meta](antd-card-meta.md) |
| 0.31 | 1 | [Overlay](antd-components-popover-purepanel-overlay.md) |
| 0.31 | 1 | [DrawerPanel](antd-drawerpanel.md) |
| 0.31 | 1 | [Badge.Ribbon](antd-badge-ribbon.md) |
| 0.31 | 1 | [Item](antd-item.md) |
| 0.32 | 1 | [Empty](antd-components-empty-index-empty.md) |
| 0.32 | 1 | [Carousel.Slide](../leboncoin-spark-web/spark-ui-components-carousel-slide.md) |
| 0.33 | 1 | [FileUploadButton](../leboncoin-spark-android/spark-fileuploadbutton.md) |
| 0.33 | 1 | [PurePanel](antd-components-message-purepanel-purepanel.md) |
| 0.33 | 1 | [SparkUIBadge](../leboncoin-spark-ios/spark-sparkuibadge.md) |
| 0.33 | 2 | [Slider.MaxValue](../leboncoin-spark-web/spark-ui-components-slider-maxvalue.md), [Slider.MinValue](../leboncoin-spark-web/spark-ui-components-slider-minvalue.md) |
| 0.33 | 1 | [Result](antd-result.md) |
| 0.33 | 1 | [BackTop](antd-components-float-button-backtop-backtop.md) |
| 0.33 | 1 | [MessageProvider](../tusen-ai-naive-ui/naive-ui-messageprovider.md) |
| 0.33 | 1 | [Space.Addon](antd-space-addon.md) |
| 0.33 | 1 | [NIconWrapper](../tusen-ai-naive-ui/naive-ui-niconwrapper.md) |
| 0.33 | 1 | [Table.Grid](../leboncoin-spark-web/spark-ui-components-table-grid.md) |
| 0.33 | 1 | [LabelledDivider](../leboncoin-spark-android/spark-labelleddivider.md) |
| 0.33 | 1 | [Carousel.Slides](../leboncoin-spark-web/spark-ui-components-carousel-slides.md) |
| 0.33 | 1 | [Illustration](../leboncoin-spark-android/spark-illustration.md) |
| 0.34 | 1 | [Watermark · naive-ui](../tusen-ai-naive-ui/naive-ui-watermark.md) |
| 0.34 | 1 | [Collapse](antd-collapse.md) |
| 0.34 | 1 | [Card.Grid](antd-card-grid.md) |
| 0.34 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.34 | 1 | [Progress](antd-components-image-progress-progress.md) |
| 0.34 | 1 | [MasonryItem](antd-masonryitem.md) |
| 0.34 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.34 | 1 | [Skeleton](antd-skeleton.md) |
| 0.34 | 1 | [Carousel.PagePicker](../leboncoin-spark-web/spark-ui-components-carousel-pagepicker.md) |
| 0.34 | 1 | [Step](../tusen-ai-naive-ui/naive-ui-step.md) |
| 0.34 | 1 | [Space](antd-space.md) |
| 0.34 | 1 | [Cell](../leboncoin-spark-android/spark-cell.md) |
| 0.34 | 1 | [InternalBreadcrumbItem](antd-internalbreadcrumbitem.md) |
| 0.34 | 1 | [DismissibleDrawerSheet](../leboncoin-spark-android/spark-dismissibledrawersheet.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/watermark/index.tsx`
- Read on 2026-12-02
- Fingerprint `fb2055765c67`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
