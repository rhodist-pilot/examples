---
component: ant-design/ant-design#components/transfer/Actions.tsx:Transfer.Operation
name: Transfer.Operation
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 70.74
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 0.9474
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: 0
  performance: 0.5
  resilience: 0.1111
  security: 1
  testing: 0.88
  token-compliance: 1
  versioning: 1
findings: 16
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - pluralization
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - wobsoriano/svelte-sonner#dist/Loader.svelte:Loader
  - ant-design/ant-design#components/pagination/Pagination.tsx:Pagination
  - ant-design/ant-design#components/float-button/PurePanel.tsx:PurePanel
  - ant-design/ant-design#components/card/CardGrid.tsx:Card.Grid
  - tusen-ai/naive-ui#src/empty/src/Empty.tsx:Empty
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 0a1340105c8b
---

# Transfer.Operation

[← all components](../../README.md) · 70.7 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Transfer.Operation
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Transfer.Operation"]{1.000, 0.667, 0.143, 0.880, 0.500, 0.947, 1.000, 0.000, 0.111, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 88% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 11%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, actions, moveToLeft, moveToRight, leftActive, rightActive, style, disabled, direction, oneWay. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing optional inputs | Resilience & Error Handling | 22% | Every optional input can be left out without breaking the component. | Add defensive access for the 7 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div        text from computed
├─ Action
└─ Action  when oneWay is false
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Action | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Transfer.Operation
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Transfer.Operation: [0.93, 0.50] radius: 8, color: #1a7f37
    Loader: [0.82, 0.10]
    Pagination: [0.70, 0.23]
    PurePanel: [0.53, 0.40]
    Card.Grid: [0.49, 0.72]
    Empty: [0.30, 0.29]
    Space.Compact: [0.29, 0.59]
    ComboboxInput: [0.27, 0.20]
    NzMessageContainer: [0.08, 0.33]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [Loader](../wobsoriano-svelte-sonner/svelte-sonner-loader.md) |
| 0.28 | 1 | [Pagination](antd-pagination.md) |
| 0.28 | 1 | [PurePanel](antd-components-float-button-purepanel-purepanel.md) |
| 0.28 | 1 | [Card.Grid](antd-card-grid.md) |
| 0.29 | 1 | [Empty](../tusen-ai-naive-ui/naive-ui-src-empty-src-empty-empty.md) |
| 0.29 | 1 | [Space.Compact](antd-space-compact.md) |
| 0.29 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.30 | 1 | [NzMessageContainer](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmessagecontainer.md) |
| 0.30 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.31 | 1 | [DropdownMenu](../tusen-ai-naive-ui/naive-ui-dropdownmenu.md) |
| 0.31 | 1 | [ComponentDecisionTree](../leboncoin-spark-web/spark-componentdecisiontree.md) |
| 0.31 | 1 | [CollapseItem](../tusen-ai-naive-ui/naive-ui-collapseitem.md) |
| 0.31 | 1 | [Content](../react-component-notification/rc-component-notification-content.md) |
| 0.31 | 1 | [Skeleton.Input](antd-skeleton-input.md) |
| 0.31 | 1 | [Skeleton.Button](antd-skeleton-button.md) |
| 0.31 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.31 | 1 | [ConfiguratorComponentsScreen](../leboncoin-spark-android/spark-catalog-configuratorcomponentsscreen.md) |
| 0.31 | 1 | [Carousel.PagePicker](../leboncoin-spark-web/spark-ui-components-carousel-pagepicker.md) |
| 0.31 | 1 | [Col](antd-col.md) |
| 0.32 | 1 | [PureList · antd](antd-components-notification-purelist-purelist.md) |
| 0.32 | 1 | [OutlinedBorderContainerBox](../leboncoin-spark-android/spark-outlinedbordercontainerbox.md) |
| 0.32 | 1 | [SelectPopup](../mui-base-ui/base-ui-react-selectpopup.md) |
| 0.32 | 1 | [Menu.Divider](antd-menu-divider.md) |
| 0.32 | 1 | [Meta](antd-meta.md) |
| 0.32 | 1 | [PureList · antd](antd-components-message-purelist-purelist.md) |
| 0.32 | 1 | [Result](../tusen-ai-naive-ui/naive-ui-result.md) |
| 0.32 | 1 | [Looper](antd-looper.md) |
| 0.32 | 1 | [RawPurePanel](antd-rawpurepanel.md) |
| 0.32 | 1 | [AlertDescription](../huntabyte-bits-ui/docs-alertdescription.md) |
| 0.32 | 1 | [BorderBeam](antd-borderbeam.md) |
| 0.32 | 1 | [TransferHeader](../tusen-ai-naive-ui/naive-ui-src-legacy-transfer-src-transferheader-transferheader.md) |
| 0.33 | 2 | [Slider.MaxValue](../leboncoin-spark-web/spark-ui-components-slider-maxvalue.md), [Slider.MinValue](../leboncoin-spark-web/spark-ui-components-slider-minvalue.md) |
| 0.33 | 4 | [SliderDemoMultiple](../huntabyte-bits-ui/docs-sliderdemomultiple.md), [SliderDemoThumbLabels](../huntabyte-bits-ui/docs-sliderdemothumblabels.md), [SliderDemoTickLabels](../huntabyte-bits-ui/docs-sliderdemoticklabels.md), [SliderDemoTicks](../huntabyte-bits-ui/docs-sliderdemoticks.md) |
| 0.33 | 1 | [LayoutFooter](../tusen-ai-naive-ui/naive-ui-layoutfooter.md) |
| 0.33 | 1 | [LabelledDivider](../leboncoin-spark-android/spark-labelleddivider.md) |
| 0.33 | 1 | [NzNotificationContainer](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nznotificationcontainer.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/transfer/Actions.tsx`
- Read on 2026-12-02
- Fingerprint `0a1340105c8b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
