---
component: ant-design/ant-design#components/splitter/Panel.tsx:InternalPanel
name: InternalPanel
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 74.78
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 0
  performance: 0.8456
  resilience: 0.6667
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - input-documentation
  - required-input-defaults
  - translatable-text
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - mui/base-ui#tabs/indicator/TabsIndicator.mjs:TabsIndicator
  - react-component/collapse#es/PanelContent.js:PanelContent
  - react-component/listy#es/GroupHeader.js:GroupHeaderWithRef
  - react-component/steps#es/StepIcon.js:StepIcon
  - mui/base-ui#utils/FloatingPortalLite.mjs:FloatingPortalLite
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 9ae4bd0f479f
---

# InternalPanel

[← all components](../../README.md) · 74.8 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title InternalPanel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["InternalPanel"]{1.000, 0.667, 0.143, 0.700, 0.846, 1.000, 1.000, 0.000, 0.667, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 4 of 5 | 85% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 67% |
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
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, children, destroyOnHidden, size, style, supportMotion. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'prefixCls', 'className', 'children', 'size', 'style', 'supportMotion', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, className, children, destroyOnHidden, size, style, supportMotion. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div  text from computed
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title InternalPanel
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    InternalPanel: [0.93, 0.50] radius: 8, color: #1a7f37
    TabsIndicator: [0.82, 0.33]
    PanelContent: [0.73, 0.10]
    GroupHeaderWithRef: [0.54, 0.18]
    StepIcon: [0.52, 0.23]
    FloatingPortalLite: [0.31, 0.15]
    Content: [0.29, 0.27]
    Slider.MaxValue +1 tied: [0.10, 0.69]
    Flex: [0.08, 0.47]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.11 | 1 | [TabsIndicator](../mui-base-ui/base-ui-react-tabsindicator.md) |
| 0.11 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.13 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.13 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.15 | 1 | [FloatingPortalLite](../mui-base-ui/base-ui-react-floatingportallite.md) |
| 0.15 | 1 | [Content](../react-component-notification/rc-component-notification-content.md) |
| 0.17 | 2 | [Slider.MaxValue](../leboncoin-spark-web/spark-ui-components-slider-maxvalue.md), [Slider.MinValue](../leboncoin-spark-web/spark-ui-components-slider-minvalue.md) |
| 0.17 | 1 | [Flex](antd-flex.md) |
| 0.17 | 1 | [CircularMeter.Content](../leboncoin-spark-web/spark-ui-components-circularmeter-content.md) |
| 0.18 | 2 | [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md), [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md) |
| 0.18 | 1 | [Frozen](../tailwindlabs-headlessui/headlessui-react-frozen.md) |
| 0.18 | 1 | [Transform](../react-component-color-picker/rc-component-color-picker-transform.md) |
| 0.18 | 1 | [Carousel.PagePicker](../leboncoin-spark-web/spark-ui-components-carousel-pagepicker.md) |
| 0.18 | 1 | [LabelledDivider](../leboncoin-spark-android/spark-labelleddivider.md) |
| 0.18 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.19 | 1 | [Switch](../leboncoin-spark-web/spark-ui-components-switch.md) |
| 0.19 | 1 | [Carousel.Slides](../leboncoin-spark-web/spark-ui-components-carousel-slides.md) |
| 0.19 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.20 | 1 | [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) |
| 0.20 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.20 | 1 | [AlertDescription](../huntabyte-bits-ui/docs-alertdescription.md) |
| 0.21 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |
| 0.21 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.21 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.21 | 1 | [SlotArea](../leboncoin-spark-android/spark-core-slotarea.md) |
| 0.21 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.21 | 1 | [Providers](../rhodist-pilot-primitives/repo-ssr-testing-providers.md) |
| 0.22 | 2 | [ToastDescription](../mui-base-ui/base-ui-react-toastdescription.md), [ToastTitle](../mui-base-ui/base-ui-react-toasttitle.md) |
| 0.22 | 4 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md), [UploadDragger](../tusen-ai-naive-ui/naive-ui-uploaddragger.md) |
| 0.22 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.22 | 1 | [SliderValue](../mui-base-ui/base-ui-react-slidervalue.md) |
| 0.22 | 1 | [Placeholder](../ant-design-x/ant-design-x-placeholder.md) |
| 0.22 | 1 | [FormFieldDynamicUIView](../leboncoin-spark-ios/spark-formfielddynamicuiview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/splitter/Panel.tsx`
- Read on 2026-12-02
- Fingerprint `9ae4bd0f479f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
