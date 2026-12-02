---
component: ant-design/ant-design#components/list/Item.tsx:Meta
name: Meta
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 70.35
dimensions:
  accessibility: null
  api-design: 0.75
  code-quality: 0.9921
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 0.4
  performance: 0.5
  resilience: 0.0556
  security: 1
  testing: 0.58
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - input-naming
  - null-tolerance
  - pluralization
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/card/CardMeta.tsx:Card.Meta
  - ant-design/ant-design#components/border-beam/BorderBeam.tsx:BorderBeam
  - ant-design/ant-design#components/empty/index.tsx:Empty
  - ant-design/ant-design#components/list/Item.tsx:List.Item
  - ant-design/ant-design#components/space/Addon.tsx:Space.Addon
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 634d1e991155
---

# Meta

[← all components](../../README.md) · 70.3 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Meta
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Meta"]{1.000, 0.750, 0.143, 0.580, 0.500, 0.992, 1.000, 0.400, 0.056, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 75% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 58%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 99% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 40%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 6%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, classNames, children, prefixCls, style, styles, extra, actions, colStyle. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing optional inputs | Resilience & Error Handling | 11% | Every optional input can be left out without breaking the component. | Add defensive access for the 8 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. |
| Input naming | API Design | 50% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: extra (slot). |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div     text from computed
└─ div  text from prop  ·  when hasAvatar is true
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Meta
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Meta: [0.93, 0.50] radius: 8, color: #1a7f37
    Card.Meta: [0.82, 0.90]
    BorderBeam: [0.79, 0.38]
    Empty: [0.72, 0.54]
    List.Item: [0.64, 0.61]
    Space.Addon: [0.48, 0.78]
    Circle: [0.26, 0.76]
    Result: [0.25, 0.68]
    Badge.Ribbon: [0.08, 0.69]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.24 | 1 | [Card.Meta](antd-card-meta.md) |
| 0.24 | 1 | [BorderBeam](antd-borderbeam.md) |
| 0.24 | 1 | [Empty](antd-components-empty-index-empty.md) |
| 0.25 | 1 | [List.Item](antd-list-item.md) |
| 0.25 | 1 | [Space.Addon](antd-space-addon.md) |
| 0.26 | 1 | [Circle](antd-circle.md) |
| 0.26 | 1 | [Result](antd-result.md) |
| 0.27 | 1 | [Badge.Ribbon](antd-badge-ribbon.md) |
| 0.28 | 1 | [Avatar.Placeholder](../leboncoin-spark-web/spark-ui-components-avatar-placeholder.md) |
| 0.28 | 1 | [Overlay](antd-components-popover-purepanel-overlay.md) |
| 0.28 | 1 | [Carousel.Slides](../leboncoin-spark-web/spark-ui-components-carousel-slides.md) |
| 0.29 | 1 | [Button.Group](antd-button-group.md) |
| 0.29 | 1 | [Carousel](antd-carousel.md) |
| 0.29 | 1 | [SlotArea](../leboncoin-spark-android/spark-core-slotarea.md) |
| 0.29 | 1 | [SparkBadgedBox](../leboncoin-spark-android/spark-sparkbadgedbox.md) |
| 0.29 | 1 | [Autofill](../leboncoin-spark-android/spark-core-autofill.md) |
| 0.30 | 1 | [TabsIndicator](../mui-base-ui/base-ui-react-tabsindicator.md) |
| 0.30 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.30 | 1 | [LabelledDivider](../leboncoin-spark-android/spark-labelleddivider.md) |
| 0.30 | 1 | [PurePanel · antd](antd-components-message-purepanel-purepanel.md) |
| 0.30 | 2 | [Slider.MaxValue](../leboncoin-spark-web/spark-ui-components-slider-maxvalue.md), [Slider.MinValue](../leboncoin-spark-web/spark-ui-components-slider-minvalue.md) |
| 0.30 | 1 | [BackdropStack](../leboncoin-spark-android/spark-catalog-backdropstack.md) |
| 0.30 | 1 | [PurePanel · antd](antd-components-notification-purepanel-purepanel.md) |
| 0.30 | 1 | [Icon](../leboncoin-spark-web/spark-ui-components-icon.md) |
| 0.30 | 1 | [Card.Grid](antd-card-grid.md) |
| 0.30 | 1 | [DemoCodeContainer](../huntabyte-bits-ui/docs-democodecontainer.md) |
| 0.30 | 1 | [Scaffold](../leboncoin-spark-android/spark-scaffold.md) |
| 0.30 | 1 | [Carousel.Slide](../leboncoin-spark-web/spark-ui-components-carousel-slide.md) |
| 0.30 | 1 | [BottomAppBar](../leboncoin-spark-android/spark-bottomappbar.md) |
| 0.31 | 1 | [Carousel.PagePicker](../leboncoin-spark-web/spark-ui-components-carousel-pagepicker.md) |
| 0.31 | 1 | [PermanentDrawerSheet](../leboncoin-spark-android/spark-permanentdrawersheet.md) |
| 0.31 | 1 | [Spin](antd-spin.md) |
| 0.31 | 1 | [Carousel.Controls](../leboncoin-spark-web/spark-ui-components-carousel-controls.md) |
| 0.31 | 1 | [NavigationRail](../leboncoin-spark-android/spark-navigationrail.md) |
| 0.31 | 1 | [Drawer.Body](../leboncoin-spark-web/spark-ui-components-drawer-body.md) |
| 0.31 | 1 | [FileUpload.PreviewImage](../leboncoin-spark-web/spark-ui-components-fileupload-previewimage.md) |
| 0.31 | 1 | [Item](antd-item.md) |
| 0.31 | 1 | [BadgedBox](../leboncoin-spark-android/spark-badgedbox.md) |
| 0.31 | 1 | [PermanentNavigationDrawer](../leboncoin-spark-android/spark-permanentnavigationdrawer.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/list/Item.tsx`
- Read on 2026-12-02
- Fingerprint `634d1e991155`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
