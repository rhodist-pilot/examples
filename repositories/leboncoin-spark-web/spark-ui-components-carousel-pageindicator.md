---
component: leboncoin/spark-web#packages/components/src/carousel/CarouselPageIndicator.tsx:Carousel.PageIndicator
name: Carousel.PageIndicator
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 84.27
dimensions:
  accessibility: 1
  api-design: 0.7778
  code-quality: 1
  composition: 1
  dependencies: 0.6354
  documentation: 0.5625
  i18n: 1
  performance: 0.7385
  resilience: 0.5
  security: 1
  testing: 0.7692
  token-compliance: 1
  versioning: 1
findings: 10
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - rhodist-pilot/primitives#apps/storybook/stories/external-overlay.tsx:ExternalOverlayTrigger
  - huntabyte/bits-ui#docs/src/lib/components/ui/button/button.svelte:Button
  - tailwindlabs/headlessui#playgrounds/vue/src/components/Button.vue:Button
  - leboncoin/spark-web#packages/components/src/table/TableBulkBar.tsx:Table.BulkBarClearButton
  - leboncoin/spark-web#packages/components/src/table/TableBulkBar.tsx:Table.BulkBarSelectAllButton
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: c75ace3a1ddb
---

# Carousel.PageIndicator

[← all components](../../README.md) · 84.3 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Carousel.PageIndicator
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Carousel.PageIndicator"]{1.000, 1.000, 0.778, 0.563, 0.769, 0.739, 1.000, 0.635, 1.000, 0.500, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 6 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 78% |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 3 of 5 | 74% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, aria-label, index, className, unstyled, intent. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Input defaults | API Design | 67% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
button       text from prop  ·  aria-label="(dynamic)"
└─ children  text from prop  ·  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Carousel.PageIndicator
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Carousel.PageIndicator: [0.93, 0.50] radius: 8, color: #1a7f37
    ExternalOverlayTrigger: [0.82, 0.29]
    Button · docs: [0.51, 0.14]
    Button · playground-vue: [0.48, 0.30]
    Table.BulkBarClearButton +1 tied: [0.40, 0.37]
    AddButton: [0.27, 0.14]
    CopyCodeButton: [0.23, 0.10]
    ProgressTrackerAccessibilityUIControl: [0.08, 0.34]
    MenuTrigger: [0.08, 0.26]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [ExternalOverlayTrigger](../rhodist-pilot-primitives/repo-storybook-externaloverlaytrigger.md) |
| 0.27 | 1 | [Button · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) |
| 0.27 | 1 | [Button · playground-vue](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.28 | 2 | [Table.BulkBarClearButton](spark-ui-components-table-bulkbarclearbutton.md), [Table.BulkBarSelectAllButton](spark-ui-components-table-bulkbarselectallbutton.md) |
| 0.29 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.29 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.30 | 1 | [ProgressTrackerAccessibilityUIControl](../leboncoin-spark-ios/spark-progresstrackeraccessibilityuicontrol.md) |
| 0.30 | 1 | [MenuTrigger](../acme-design-system/fixture-feature-barrel-compound-menutrigger.md) |
| 0.30 | 1 | [SliderHandleUIControlDeprecated](../leboncoin-spark-ios/spark-sliderhandleuicontroldeprecated.md) |
| 0.30 | 1 | [Button · playground-react](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.30 | 1 | [ScrollingList.SkipButton](spark-ui-components-scrollinglist-skipbutton.md) |
| 0.33 | 1 | [Surface](../leboncoin-spark-android/spark-core-surface.md) |
| 0.33 | 1 | [SparkUICard](../leboncoin-spark-ios/spark-sparkuicard.md) |
| 0.33 | 1 | [CheckboxUIView](../leboncoin-spark-ios/spark-checkboxuiview.md) |
| 0.33 | 1 | [ProgressTrackerUIControl](../leboncoin-spark-ios/spark-progresstrackeruicontrol.md) |
| 0.33 | 1 | [Input.Password](../ant-design-ant-design/antd-input-password.md) |
| 0.33 | 1 | [DemoContainer](../huntabyte-bits-ui/docs-democontainer.md) |
| 0.33 | 2 | [NormalCancelBtn](../ant-design-ant-design/antd-normalcancelbtn.md), [NormalOkBtn](../ant-design-ant-design/antd-normalokbtn.md) |
| 0.33 | 1 | [ToastTrigger](spark-ui-components-toasttrigger.md) |
| 0.34 | 1 | [Carousel.Slide](spark-ui-components-carousel-slide.md) |
| 0.34 | 1 | [SparkTextLink](../leboncoin-spark-ios/sparkcomponenttextlink-sparktextlink.md) |
| 0.34 | 1 | [TabUIView](../leboncoin-spark-ios/spark-tabuiview.md) |
| 0.34 | 1 | [Button · @fixture/feature-react-composition](../acme-design-system/fixture-feature-react-composition-button.md) |
| 0.34 | 1 | [TextFieldAddonsUIView](../leboncoin-spark-ios/spark-textfieldaddonsuiview.md) |
| 0.34 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |
| 0.34 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.34 | 1 | [Avatar](../leboncoin-spark-ios/sparkcomponentavatar-avatar.md) |
| 0.34 | 1 | [UpNavigationIcon](../leboncoin-spark-android/spark-upnavigationicon.md) |
| 0.34 | 1 | [CheckboxGroupUIView](../leboncoin-spark-ios/spark-checkboxgroupuiview.md) |
| 0.34 | 1 | [Carousel.Slides](spark-ui-components-carousel-slides.md) |
| 0.34 | 1 | [ScrollingList.Controls](spark-ui-components-scrollinglist-controls.md) |
| 0.34 | 1 | [InputGroup.ClearButton](spark-ui-components-inputgroup-clearbutton.md) |
| 0.35 | 1 | [SparkUIRadioButton](../leboncoin-spark-ios/spark-sparkuiradiobutton.md) |
| 0.35 | 1 | [PasswordToggleFieldToggle](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefieldtoggle.md) |
| 0.35 | 1 | [ButtonMainUIView](../leboncoin-spark-ios/spark-buttonmainuiview.md) |
| 0.35 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.35 | 1 | [LocaleProvider](../ant-design-ant-design/antd-localeprovider.md) |
| 0.35 | 1 | [Table.BulkBarSelectedCount](spark-ui-components-table-bulkbarselectedcount.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/carousel/CarouselPageIndicator.tsx`
- Read on 2026-12-02
- Fingerprint `c75ace3a1ddb`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
