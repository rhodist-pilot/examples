---
component: leboncoin/spark-web#packages/components/src/rating/RatingStar.tsx:RatingStar
name: RatingStar
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 78.23
dimensions:
  accessibility: 0.88
  api-design: 0.7429
  code-quality: 0.9474
  composition: 0.3
  dependencies: 0.6354
  documentation: 0.6736
  i18n: 1
  performance: 0.697
  resilience: 0.25
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 16
failing:
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-runtime-dependencies
  - form-integration
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - peer-dependency-correctness
  - semantic-elements
  - small-dependency-tree
  - style-overrides
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/segmented-control/SegmentedControlItem.tsx:SegmentedControl.Item
  - react-component/rate#es/Star.js:Star
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/RadioButton.kt:SparkRadioButton
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/toggles/RadioButtonConfigurator.kt:ConfiguredRadioButton
  - ant-design/ant-design#components/back-top/index.tsx:BackTop
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: b0d9827b90e0
---

# RatingStar

[← all components](../../README.md) · 78.2 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title RatingStar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["RatingStar"]{0.880, 1.000, 0.743, 0.674, 0.800, 0.697, 0.947, 0.635, 1.000, 0.250, 0.300, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 7 of 8 | 88% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 74% |
| Documentation | 0.10 | 70% | 5 of 7 | 67%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 25%, below threshold |
| Composition & Integration | 0.05 | 50% | 1 of 4 | 30%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Input defaults | API Design | 20% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 25% | Every optional input can be left out without breaking the component. | Add defensive access for the 6 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Input documentation | Documentation | 44% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, onClick, onKeyDown, onMouseEnter, ref. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 4 deep: 1 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div                text from prop  ·  onKeyDown  ·  role="radio"  ·  aria-checked="(dynamic)"  ·  aria-label="(dynamic)"  ·  aria-labelledby="(dynamic)"
├─ div             1 styles
│  └─ Icon
│     └─ StarFill
├─ Icon
│  └─ StarOutline
└─ children        text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Icon](spark-ui-components-icon.md) | `../icon` | 79.0 |
| [StarFill](spark-ui-icons-starfill.md) | `@spark-ui/icons/StarFill` | 61.9 |
| [StarOutline](spark-ui-icons-staroutline.md) | `@spark-ui/icons/StarOutline` | 61.9 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Rating](spark-ui-components-rating.md) | 77.2 |

## How it compares

```mermaid
quadrantChart
    title RatingStar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RatingStar: [0.93, 0.50] radius: 8, color: #1a7f37
    SegmentedControl.Item: [0.82, 0.62]
    Star: [0.33, 0.12]
    SparkRadioButton: [0.18, 0.57]
    ConfiguredRadioButton: [0.17, 0.28]
    BackTop: [0.13, 0.10]
    NgAntdColorBlock: [0.10, 0.24]
    ConfiguredSwitch: [0.08, 0.28]
    SparkNavigationRailItem: [0.08, 0.68]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.43 | 1 | [SegmentedControl.Item](spark-ui-components-segmentedcontrol-item.md) |
| 0.47 | 1 | [Star](../react-component-rate/rc-component-rate-star.md) |
| 0.49 | 1 | [SparkRadioButton](../leboncoin-spark-android/spark-sparkradiobutton.md) |
| 0.49 | 1 | [ConfiguredRadioButton](../leboncoin-spark-android/spark-catalog-configuredradiobutton.md) |
| 0.49 | 1 | [BackTop](../ant-design-ant-design/antd-components-back-top-index-backtop.md) |
| 0.49 | 1 | [NgAntdColorBlock](../ng-zorro-ng-zorro-antd/ng-zorro-antd-ngantdcolorblock.md) |
| 0.49 | 1 | [ConfiguredSwitch](../leboncoin-spark-android/spark-catalog-configuredswitch.md) |
| 0.49 | 1 | [SparkNavigationRailItem](../leboncoin-spark-android/spark-sparknavigationrailitem.md) |
| 0.50 | 1 | [IconButton](../leboncoin-spark-android/spark-adevinta-spark-components-image-avataraddonscope-d2f8bf03-iconbutton.md) |
| 0.51 | 1 | [UpNavigationIcon](../leboncoin-spark-android/spark-upnavigationicon.md) |
| 0.51 | 1 | [FormField.CharactersCount](spark-ui-components-formfield-characterscount.md) |
| 0.51 | 1 | [ColorTrigger](../ant-design-ant-design/antd-colortrigger.md) |
| 0.52 | 2 | [Icon · @ant-design/icons](../ant-design-ant-design-icons/ant-design-icons-es-components-antdicon-icon.md), [Icon · @ant-design/icons](../ant-design-ant-design-icons/ant-design-icons-es-components-antdiconlight-icon.md) |
| 0.52 | 2 | [ScrollingList.NextButton](spark-ui-components-scrollinglist-nextbutton.md), [ScrollingList.PrevButton](spark-ui-components-scrollinglist-prevbutton.md) |
| 0.52 | 1 | [Tag.CheckableTag](../ant-design-ant-design/antd-tag-checkabletag.md) |
| 0.52 | 1 | [SegmentedControl](spark-ui-components-segmentedcontrol.md) |
| 0.52 | 1 | [ColorPickerTrigger](../tusen-ai-naive-ui/naive-ui-colorpickertrigger.md) |
| 0.52 | 1 | [NavigationRailItem](../leboncoin-spark-android/spark-navigationrailitem.md) |
| 0.52 | 1 | [ConfigedCheckbox](../leboncoin-spark-android/spark-catalog-configedcheckbox.md) |
| 0.52 | 1 | [Popover.Content](spark-ui-components-popover-content.md) |
| 0.52 | 2 | [ColorAlphaInput](../ant-design-ant-design/antd-coloralphainput.md), [ColorHexInput](../ant-design-ant-design/antd-colorhexinput.md) |
| 0.52 | 2 | [RadioButton](../leboncoin-spark-android/spark-radiobutton.md), [Standalone](../leboncoin-spark-android/spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) |
| 0.52 | 1 | [Slider](spark-ui-components-slider.md) |
| 0.52 | 1 | [Tab](../leboncoin-spark-android/spark-tab.md) |
| 0.52 | 1 | [Popover.CloseButton](spark-ui-components-popover-closebutton.md) |
| 0.53 | 1 | [NMenuOption](../tusen-ai-naive-ui/naive-ui-nmenuoption.md) |
| 0.53 | 1 | [ColorInput](../ant-design-ant-design/antd-colorinput.md) |
| 0.53 | 1 | [RatingInput](../leboncoin-spark-android/spark-ratinginput.md) |
| 0.53 | 1 | [ConfiguredChip](../leboncoin-spark-android/spark-catalog-configuredchip.md) |
| 0.53 | 1 | [RadioButtonLabelled](../leboncoin-spark-android/spark-radiobuttonlabelled.md) |
| 0.53 | 1 | [Picker](../ng-zorro-ng-zorro-antd/ng-zorro-antd-picker.md) |
| 0.53 | 1 | [Tabs.Trigger](spark-ui-components-tabs-trigger.md) |
| 0.53 | 1 | [InputGroup.ClearButton](spark-ui-components-inputgroup-clearbutton.md) |
| 0.53 | 1 | [NzSplitterBar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsplitterbar.md) |
| 0.53 | 1 | [Accordion.ItemHeader](spark-ui-components-accordion-itemheader.md) |
| 0.53 | 1 | [NavigationDrawerItem](../leboncoin-spark-android/spark-navigationdraweritem.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/rating/RatingStar.tsx`
- Read on 2026-12-02
- Fingerprint `b0d9827b90e0`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
