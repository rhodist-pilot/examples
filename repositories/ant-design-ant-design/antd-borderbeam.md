---
component: ant-design/ant-design#components/border-beam/BorderBeam.tsx:BorderBeam
name: BorderBeam
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 68.3
dimensions:
  accessibility: null
  api-design: 0.65
  code-quality: 0.9211
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 0
  performance: 0.5
  resilience: 0.0455
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - pluralization
  - simple-functions
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - ant-design/ant-design#components/progress/Circle.tsx:Circle
  - ant-design/ant-design#components/list/Item.tsx:Meta
  - ant-design/ant-design#components/carousel/index.tsx:Carousel
  - ant-design/ant-design#components/pagination/Pagination.tsx:Pagination
  - ant-design/ant-design#components/watermark/index.tsx:Watermark
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 1196885b6c9a
---

# BorderBeam

[← all components](../../README.md) · 68.3 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title BorderBeam
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["BorderBeam"]{1.000, 0.650, 0.143, 0.700, 0.500, 0.921, 1.000, 0.000, 0.045, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 65%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 92% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 5%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, style, children, color, count, duration, items, lineWidth, outset, size. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Missing optional inputs | Resilience & Error Handling | 9% | Every optional input can be left out without breaking the component. | Add defensive access for the 10 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Complexity | Code Quality | 50% | No function in the component is too complex to follow. | The most complex function scores 20 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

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
Fragment
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title BorderBeam
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    BorderBeam: [0.93, 0.50] radius: 8, color: #1a7f37
    Circle: [0.82, 0.69]
    Meta: [0.75, 0.56]
    Carousel: [0.59, 0.73]
    Pagination: [0.41, 0.34]
    Watermark: [0.19, 0.54]
    Carousel.Slide: [0.17, 0.90]
    Carousel.Slides: [0.14, 0.88]
    StatusProvider: [0.08, 0.36]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [Circle](antd-circle.md) |
| 0.24 | 1 | [Meta](antd-meta.md) |
| 0.25 | 1 | [Carousel](antd-carousel.md) |
| 0.27 | 1 | [Pagination](antd-pagination.md) |
| 0.29 | 1 | [Watermark](antd-watermark.md) |
| 0.29 | 1 | [Carousel.Slide](../leboncoin-spark-web/spark-ui-components-carousel-slide.md) |
| 0.29 | 1 | [Carousel.Slides](../leboncoin-spark-web/spark-ui-components-carousel-slides.md) |
| 0.29 | 1 | [StatusProvider](antd-statusprovider.md) |
| 0.30 | 1 | [SlotArea](../leboncoin-spark-android/spark-core-slotarea.md) |
| 0.31 | 1 | [Loader](../wobsoriano-svelte-sonner/svelte-sonner-loader.md) |
| 0.31 | 1 | [Indicator · antd](antd-indicator.md) |
| 0.31 | 1 | [Steps](antd-components-progress-steps-steps.md) |
| 0.31 | 1 | [Avatar.Placeholder](../leboncoin-spark-web/spark-ui-components-avatar-placeholder.md) |
| 0.31 | 1 | [Carousel.PagePicker](../leboncoin-spark-web/spark-ui-components-carousel-pagepicker.md) |
| 0.31 | 1 | [Overlay](antd-components-popover-purepanel-overlay.md) |
| 0.31 | 1 | [Spin](antd-spin.md) |
| 0.32 | 1 | [NIconWrapper](../tusen-ai-naive-ui/naive-ui-niconwrapper.md) |
| 0.32 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.32 | 1 | [SparkUIBadge](../leboncoin-spark-ios/spark-sparkuibadge.md) |
| 0.32 | 1 | [Space.Addon](antd-space-addon.md) |
| 0.32 | 2 | [Slider.MaxValue](../leboncoin-spark-web/spark-ui-components-slider-maxvalue.md), [Slider.MinValue](../leboncoin-spark-web/spark-ui-components-slider-minvalue.md) |
| 0.32 | 1 | [Card.Grid](antd-card-grid.md) |
| 0.32 | 1 | [DemoCodeContainer](../huntabyte-bits-ui/docs-democodecontainer.md) |
| 0.32 | 1 | [Card.Meta](antd-card-meta.md) |
| 0.32 | 1 | [Form.List](antd-form-list.md) |
| 0.32 | 1 | [Item](antd-item.md) |
| 0.32 | 1 | [Transfer.Operation](antd-transfer-operation.md) |
| 0.32 | 1 | [Button.Group](antd-button-group.md) |
| 0.32 | 1 | [Autofill](../leboncoin-spark-android/spark-core-autofill.md) |
| 0.32 | 1 | [Line](antd-line.md) |
| 0.32 | 1 | [LabelledDivider](../leboncoin-spark-android/spark-labelleddivider.md) |
| 0.32 | 1 | [Illustration](../leboncoin-spark-android/spark-illustration.md) |
| 0.33 | 1 | [Form.ErrorList](antd-form-errorlist.md) |
| 0.33 | 1 | [PurePanel](antd-components-message-purepanel-purepanel.md) |
| 0.33 | 1 | [InternalPanel](antd-internalpanel.md) |
| 0.33 | 1 | [BottomAppBar](../leboncoin-spark-android/spark-bottomappbar.md) |
| 0.33 | 1 | [TabsIndicator](../mui-base-ui/base-ui-react-tabsindicator.md) |
| 0.33 | 1 | [Skeleton.Node](antd-skeleton-node.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/border-beam/BorderBeam.tsx`
- Read on 2026-12-02
- Fingerprint `1196885b6c9a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
