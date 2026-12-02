---
component: leboncoin/spark-web#packages/components/src/rating/Rating.tsx:Rating
name: Rating
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 77.16
dimensions:
  accessibility: 0.8125
  api-design: 0.75
  code-quality: 0.8763
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.8125
  i18n: 0.2
  performance: 0.697
  resilience: 0.25
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 19
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - exposed-controls
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - keyboard-operability
  - peer-dependency-correctness
  - pluralization
  - semantic-elements
  - simple-functions
  - small-dependency-tree
  - translatable-text
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/segmented-control/SegmentedControl.tsx:SegmentedControl
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxInput.tsx:Combobox.Input
  - leboncoin/spark-web#e2e/components/form/fields/InputField.tsx:InputField
  - leboncoin/spark-web#packages/components/src/switch/SwitchInput.tsx:SwitchInput
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/toggles/SwitchConfigurator.kt:ConfiguredSwitch
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 046df67bae9a
---

# Rating

[← all components](../../README.md) · 77.2 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Rating
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Rating"]{0.813, 1.000, 0.750, 0.813, 0.800, 0.697, 0.876, 0.635, 0.200, 0.250, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 8 | 81% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 7 | 75% |
| Documentation | 0.10 | 70% | 6 of 7 | 81% |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 6 of 8 | 88% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 2 | 20%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 25%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Translatable text | Internationalization | 25% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Exposed controls | Accessibility | 50% | Every interactive element is exposed to assistive technology. | Remove what hides the control from assistive technology, or stop it being interactive. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Keyboard operability | Accessibility | 50% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Semantic elements | Accessibility | 50% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Complexity | Code Quality | 55% | No function in the component is too complex to follow. | The most complex function scores 19 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 4 deep: 2 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div               text from computed  ·  role="radiogroup"  ·  aria-label="(dynamic)"  ·  aria-labelledby="(dynamic)"  ·  aria-invalid="(dynamic)"  ·  aria-required="(dynamic)"  ·  aria-describedby="(dynamic)"
├─ input          when groupName is provided  ·  aria-hidden="true"
└─ div            text from i18n
   └─ RatingStar  text from computed  ·  for each item  ·  onKeyDown
      └─ span     text from computed  ·  when hasExplicitStarLabel is false
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **input** — Interactive, with no accessible name.
- (~) **input** — Rhodist could not tell what kind of element \<input> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [RatingStar](spark-ui-components-ratingstar.md) | `./RatingStar` | 78.2 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [A11yRating](spark-a11yrating.md) | 62.6 |

## How it compares

```mermaid
quadrantChart
    title Rating
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Rating: [0.93, 0.50] radius: 8, color: #1a7f37
    SegmentedControl: [0.82, 0.58]
    Combobox.Input: [0.74, 0.54]
    InputField: [0.62, 0.10]
    SwitchInput: [0.38, 0.60]
    ConfiguredSwitch: [0.18, 0.38]
    ButtonToggle: [0.13, 0.41]
    ColorInput: [0.10, 0.20]
    NzTableSelection: [0.08, 0.36]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.48 | 1 | [SegmentedControl](spark-ui-components-segmentedcontrol.md) |
| 0.49 | 1 | [Combobox.Input](spark-ui-components-combobox-input.md) |
| 0.50 | 1 | [InputField](spark-inputfield.md) |
| 0.51 | 1 | [SwitchInput](spark-ui-components-switchinput.md) |
| 0.52 | 1 | [ConfiguredSwitch](../leboncoin-spark-android/spark-catalog-configuredswitch.md) |
| 0.52 | 1 | [ButtonToggle](../leboncoin-spark-android/spark-catalog-buttontoggle.md) |
| 0.52 | 1 | [ColorInput](../ant-design-ant-design/antd-colorinput.md) |
| 0.53 | 1 | [NzTableSelection](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztableselection.md) |
| 0.53 | 1 | [DropdownField](spark-dropdownfield.md) |
| 0.53 | 1 | [ConfiguredRadioButton](../leboncoin-spark-android/spark-catalog-configuredradiobutton.md) |
| 0.53 | 1 | [CustomStepper](../leboncoin-spark-android/spark-catalog-customstepper.md) |
| 0.53 | 1 | [Input.OTP](../ant-design-ant-design/antd-input-otp.md) |
| 0.53 | 1 | [NzSelectSearch](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzselectsearch.md) |
| 0.53 | 1 | [RadioGroup](spark-ui-components-radiogroup.md) |
| 0.53 | 1 | [ConfigedCheckbox](../leboncoin-spark-android/spark-catalog-configedcheckbox.md) |
| 0.54 | 1 | [Slider](spark-ui-components-slider.md) |
| 0.54 | 1 | [SparkIconToggleButton](../leboncoin-spark-android/spark-sparkicontogglebutton.md) |
| 0.54 | 1 | [Home](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-tabs-tabs-with-pure-tailwind-home.md) |
| 0.54 | 2 | [ColorHsbInput](../ant-design-ant-design/antd-colorhsbinput.md), [ColorRgbInput](../ant-design-ant-design/antd-colorrgbinput.md) |
| 0.54 | 1 | [Radio](../tusen-ai-naive-ui/naive-ui-radio.md) |
| 0.54 | 1 | [NzCascaderOption](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcascaderoption.md) |
| 0.54 | 1 | [Switch](../acme-design-system/acme-react-switch.md) |
| 0.54 | 1 | [FileUpload.Dropzone](spark-ui-components-fileupload-dropzone.md) |
| 0.54 | 1 | [Combobox](../huntabyte-bits-ui/docs-combobox.md) |
| 0.55 | 1 | [ComponentGuide](spark-componentguide.md) |
| 0.55 | 1 | [Banner](../acme-design-system/fixture-feature-rhodist-ignore-banner.md) |
| 0.55 | 1 | [Input](spark-ui-components-input.md) |
| 0.55 | 1 | [DropdownMultipleField](spark-dropdownmultiplefield.md) |
| 0.55 | 1 | [InputOTP](spark-ui-components-inputotp.md) |
| 0.55 | 1 | [ThemeSwitcher](../huntabyte-bits-ui/docs-themeswitcher.md) |
| 0.55 | 1 | [Checkbox](../acme-design-system/acme-react-checkbox.md) |
| 0.55 | 1 | [ColorClear](../ant-design-ant-design/antd-colorclear.md) |
| 0.55 | 1 | [SparkNudger](../leboncoin-spark-android/spark-sparknudger.md) |
| 0.55 | 5 | [DateHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-dateheader.md), [DecadeHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-decadeheader.md), [MonthHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-monthheader.md), [QuarterHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-quarterheader.md), [YearHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-yearheader.md) |
| 0.55 | 1 | [SegmentedControl.Item](spark-ui-components-segmentedcontrol-item.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/rating/Rating.tsx`
- Read on 2026-12-02
- Fingerprint `046df67bae9a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
