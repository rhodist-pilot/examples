---
component: ant-design/ant-design#components/card/CardGrid.tsx:Card.Grid
name: Card.Grid
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 77.12
dimensions:
  accessibility: null
  api-design: 0.85
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.5
  resilience: 0.25
  security: 1
  testing: 0.84
  token-compliance: 1
  versioning: 1
findings: 10
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/dropdown/src/DropdownDivider.tsx:DropdownDivider
  - react-component/notification#es/NotificationList/Content.js:Content
  - ant-design/ant-design#components/space/Compact.tsx:Space.Compact
  - tusen-ai/naive-ui#src/legacy-grid/src/Row.tsx:Row
  - radix-ui/primitives#packages/react/separator/src/separator.tsx:Separator
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: a209fa149699
---

# Card.Grid

[← all components](../../README.md) · 77.1 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Card.Grid
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Card.Grid"]{1.000, 0.850, 0.143, 0.840, 0.500, 1.000, 1.000, 0.250, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 85% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 84% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 25%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, hoverable, style. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Input defaults | API Design | 25% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 25% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |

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
div
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Card.Grid
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Card.Grid: [0.93, 0.50] radius: 8, color: #1a7f37
    DropdownDivider: [0.82, 0.32]
    Content: [0.73, 0.26]
    Space.Compact: [0.55, 0.41]
    Row: [0.41, 0.35]
    Separator: [0.37, 0.68]
    Wave: [0.34, 0.33]
    DropdownRenderOption: [0.08, 0.10]
    ComboboxInput: [0.08, 0.17]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.15 | 1 | [DropdownDivider](../tusen-ai-naive-ui/naive-ui-dropdowndivider.md) |
| 0.16 | 1 | [Content](../react-component-notification/rc-component-notification-content.md) |
| 0.16 | 1 | [Space.Compact](antd-space-compact.md) |
| 0.17 | 1 | [Row](../tusen-ai-naive-ui/naive-ui-row.md) |
| 0.17 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.17 | 1 | [Wave](../tusen-ai-naive-ui/naive-ui-wave.md) |
| 0.18 | 1 | [DropdownRenderOption](../tusen-ai-naive-ui/naive-ui-dropdownrenderoption.md) |
| 0.18 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.18 | 1 | [MenuDivider](../tusen-ai-naive-ui/naive-ui-menudivider.md) |
| 0.18 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.18 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |
| 0.19 | 1 | [TabsIndicator](../mui-base-ui/base-ui-react-tabsindicator.md) |
| 0.19 | 1 | [Col · naive-ui](../tusen-ai-naive-ui/naive-ui-col.md) |
| 0.19 | 2 | [Slider.MaxValue](../leboncoin-spark-web/spark-ui-components-slider-maxvalue.md), [Slider.MinValue](../leboncoin-spark-web/spark-ui-components-slider-minvalue.md) |
| 0.19 | 1 | [Col · antd](antd-col.md) |
| 0.20 | 1 | [Result](../tusen-ai-naive-ui/naive-ui-result.md) |
| 0.20 | 1 | [AlertDescription](../huntabyte-bits-ui/docs-alertdescription.md) |
| 0.20 | 1 | [InputOTP.Separator](../leboncoin-spark-web/spark-ui-components-inputotp-separator.md) |
| 0.20 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.20 | 1 | [ToggleBar](../tusen-ai-naive-ui/naive-ui-togglebar.md) |
| 0.20 | 1 | [Loader](../wobsoriano-svelte-sonner/svelte-sonner-loader.md) |
| 0.20 | 1 | [Empty](../tusen-ai-naive-ui/naive-ui-src-empty-src-empty-empty.md) |
| 0.20 | 1 | [LayoutFooter](../tusen-ai-naive-ui/naive-ui-layoutfooter.md) |
| 0.20 | 1 | [NzCronExpressionLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionlabel.md) |
| 0.20 | 4 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md), [UploadDragger](../tusen-ai-naive-ui/naive-ui-uploaddragger.md) |
| 0.21 | 1 | [ColorPickerSwatches](../tusen-ai-naive-ui/naive-ui-colorpickerswatches.md) |
| 0.21 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.21 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.21 | 1 | [NIconWrapper](../tusen-ai-naive-ui/naive-ui-niconwrapper.md) |
| 0.21 | 1 | [Carousel.PagePicker](../leboncoin-spark-web/spark-ui-components-carousel-pagepicker.md) |
| 0.21 | 1 | [InputOTP.Group](../leboncoin-spark-web/spark-ui-components-inputotp-group.md) |
| 0.21 | 1 | [Carousel.Slides](../leboncoin-spark-web/spark-ui-components-carousel-slides.md) |
| 0.21 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.21 | 1 | [NzListItemMetaDescription](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.21 | 1 | [DismissableLayerBranch](../radix-ui-primitives/radix-ui-react-dismissable-layer-dismissablelayerbranch.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/card/CardGrid.tsx`
- Read on 2026-12-02
- Fingerprint `a209fa149699`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
