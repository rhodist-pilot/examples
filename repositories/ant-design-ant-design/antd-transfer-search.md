---
component: ant-design/ant-design#components/transfer/search.tsx:Transfer.Search
name: Transfer.Search
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 69.78
dimensions:
  accessibility: 0.5
  api-design: 0.6714
  code-quality: 0.9474
  composition: 0.375
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.5
  resilience: 0.5
  security: 1
  testing: 0.9077
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - changelog
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - keyboard-operability
  - style-overrides
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/color-picker/components/ColorAlphaInput.tsx:ColorAlphaInput
  - ant-design/ant-design#components/color-picker/components/ColorHexInput.tsx:ColorHexInput
  - ant-design/ant-design#components/color-picker/components/ColorSteppers.tsx:ColorSteppers
  - ant-design/ant-design#components/color-picker/components/ColorHsbInput.tsx:ColorHsbInput
  - ant-design/ant-design#components/color-picker/components/ColorRgbInput.tsx:ColorRgbInput
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 048781606b1a
---

# Transfer.Search

[← all components](../../README.md) · 69.8 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Transfer.Search
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Transfer.Search"]{0.500, 1.000, 0.671, 0.143, 0.908, 0.500, 0.947, 1.000, 0.500, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 2 · 1 could not be checked | 50%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 6 | 67%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 91% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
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
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, placeholder, onChange, handleClear, value, disabled. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input defaults | API Design | 20% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Input
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Input](antd-input.md) | `../input/Input` | 80.0 |

## How it compares

```mermaid
quadrantChart
    title Transfer.Search
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Transfer.Search: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorAlphaInput +1 tied: [0.82, 0.32]
    ColorSteppers: [0.48, 0.31]
    ColorHsbInput +1 tied: [0.20, 0.32]
    FilterSearch: [0.13, 0.29]
    NgAntdColorBlock: [0.11, 0.46]
    InputField: [0.10, 0.10]
    PickerButton: [0.08, 0.50]
    PanelPresets: [0.08, 0.26]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.20 | 2 | [ColorAlphaInput](antd-coloralphainput.md), [ColorHexInput](antd-colorhexinput.md) |
| 0.27 | 1 | [ColorSteppers](antd-colorsteppers.md) |
| 0.32 | 2 | [ColorHsbInput](antd-colorhsbinput.md), [ColorRgbInput](antd-colorrgbinput.md) |
| 0.33 | 1 | [FilterSearch](antd-filtersearch.md) |
| 0.34 | 1 | [NgAntdColorBlock](../ng-zorro-ng-zorro-antd/ng-zorro-antd-ngantdcolorblock.md) |
| 0.34 | 1 | [InputField](../leboncoin-spark-web/spark-inputfield.md) |
| 0.34 | 1 | [PickerButton](antd-pickerbutton.md) |
| 0.34 | 1 | [PanelPresets](antd-panelpresets.md) |
| 0.34 | 1 | [ColorClear](antd-colorclear.md) |
| 0.35 | 2 | [FileUpload.ItemDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.35 | 1 | [Steps](antd-components-steps-index-steps.md) |
| 0.35 | 1 | [TextArea](../ant-design-x/ant-design-x-textarea.md) |
| 0.35 | 1 | [Countdown](antd-countdown.md) |
| 0.35 | 1 | [ColorInput](antd-colorinput.md) |
| 0.36 | 1 | [NzSelectClear](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzselectclear.md) |
| 0.36 | 1 | [ActionButton](../ant-design-x/ant-design-x-actionbutton.md) |
| 0.36 | 2 | [ScrollingList.NextButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-nextbutton.md), [ScrollingList.PrevButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-prevbutton.md) |
| 0.37 | 1 | [StatisticTimer](antd-statistictimer.md) |
| 0.37 | 1 | [CloseButton](../tailwindlabs-headlessui/headlessui-react-closebutton.md) |
| 0.37 | 2 | [NormalCancelBtn](antd-normalcancelbtn.md), [NormalOkBtn](antd-normalokbtn.md) |
| 0.38 | 1 | [Form.Provider](antd-form-provider.md) |
| 0.38 | 1 | [ColorPresets](antd-colorpresets.md) |
| 0.38 | 1 | [Equation](../tusen-ai-naive-ui/naive-ui-equation.md) |
| 0.38 | 1 | [IconButtonBellShakeScenario](../leboncoin-spark-android/spark-catalog-iconbuttonbellshakescenario.md) |
| 0.38 | 1 | [IconButton](../leboncoin-spark-web/spark-ui-components-iconbutton.md) |
| 0.38 | 1 | [TextFieldUIView](../leboncoin-spark-ios/spark-textfielduiview.md) |
| 0.38 | 1 | [SliderTooltip](antd-slidertooltip.md) |
| 0.38 | 1 | [MenuItem](../radix-ui-primitives/radix-ui-react-menu-menuitem.md) |
| 0.39 | 1 | [Table.Cell](../leboncoin-spark-web/spark-ui-components-table-cell.md) |
| 0.39 | 1 | [ScrollingList.SkipButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-skipbutton.md) |
| 0.39 | 1 | [OneTimePasswordFieldHiddenInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.39 | 1 | [NzCountdown](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcountdown.md) |
| 0.39 | 2 | [PageLoader](../tailwindlabs-headlessui/playground-react-pageloader.md), [TableHeaderSelectionCheckbox](../leboncoin-spark-web/spark-ui-components-tableheaderselectioncheckbox.md) |
| 0.39 | 1 | [TextareaGroup.LeadingIcon](../leboncoin-spark-web/spark-ui-components-textareagroup-leadingicon.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/transfer/search.tsx`
- Read on 2026-12-02
- Fingerprint `048781606b1a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
