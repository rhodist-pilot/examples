---
component: ant-design/ant-design#components/color-picker/components/ColorSlider.tsx:SingleColorSlider
name: SingleColorSlider
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 55.23
dimensions:
  accessibility: 0.5
  api-design: 0.6286
  code-quality: 0.931
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: 0
  performance: 0.5
  resilience: 0.0625
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 17
failing:
  - changelog
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - keyboard-operability
  - null-tolerance
  - pluralization
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/color-picker/components/ColorSlider.tsx:GradientColorSlider
  - ant-design/ant-design#components/color-picker/components/ColorAlphaInput.tsx:ColorAlphaInput
  - ant-design/ant-design#components/color-picker/components/ColorHexInput.tsx:ColorHexInput
  - ant-design/ant-design#components/color-picker/components/ColorSteppers.tsx:ColorSteppers
  - ant-design/ant-design#components/transfer/search.tsx:Transfer.Search
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 428696300b49
---

# SingleColorSlider

[← all components](../../README.md) · 55.2 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SingleColorSlider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SingleColorSlider"]{0.500, 1.000, 0.629, 0.143, 0.000, 0.500, 0.931, 1.000, 0.000, 0.063, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 2 | 50%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 6 | 63%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 93% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 6%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, onChange, onChangeComplete, range, className, activeIndex, onActive, type, onDragStart, onDragChange, onKeyDelete. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing optional inputs | Resilience & Error Handling | 13% | Every optional input can be left out without breaking the component. | Add defensive access for the 7 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/color-picker/components/ColorSlider.tsx:84` | `react/exhaustive-deps` | error | React Hook useMemo has missing dependencies: 'onInternalDragStart', and 'onInternalDragChange' |
| `components/color-picker/components/ColorSlider.tsx:124` | `react/exhaustive-deps` | error | React Hook useMemo has a missing dependency: 'handleRender' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
GradientColorSlider
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **GradientColorSlider** — Responds to pointer input but not to the keyboard.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [GradientColorSlider](antd-gradientcolorslider.md) | — | 57.1 |

## How it compares

```mermaid
quadrantChart
    title SingleColorSlider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SingleColorSlider: [0.93, 0.50] radius: 8, color: #1a7f37
    GradientColorSlider: [0.82, 0.55]
    ColorAlphaInput +1 tied: [0.30, 0.66]
    ColorSteppers: [0.29, 0.65]
    Transfer.Search: [0.18, 0.90]
    ColorPresets: [0.15, 0.52]
    RefAutoComplete: [0.13, 0.90]
    ColorInput: [0.10, 0.55]
    NgAntdColorBlock: [0.08, 0.84]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [GradientColorSlider](antd-gradientcolorslider.md) |
| 0.39 | 2 | [ColorAlphaInput](antd-coloralphainput.md), [ColorHexInput](antd-colorhexinput.md) |
| 0.39 | 1 | [ColorSteppers](antd-colorsteppers.md) |
| 0.43 | 1 | [Transfer.Search](antd-transfer-search.md) |
| 0.44 | 1 | [ColorPresets](antd-colorpresets.md) |
| 0.44 | 1 | [RefAutoComplete](antd-refautocomplete.md) |
| 0.45 | 1 | [ColorInput](antd-colorinput.md) |
| 0.46 | 1 | [NgAntdColorBlock](../ng-zorro-ng-zorro-antd/ng-zorro-antd-ngantdcolorblock.md) |
| 0.46 | 2 | [ColorHsbInput](antd-colorhsbinput.md), [ColorRgbInput](antd-colorrgbinput.md) |
| 0.46 | 1 | [StatisticTimer](antd-statistictimer.md) |
| 0.47 | 1 | [FilterSearch](antd-filtersearch.md) |
| 0.47 | 1 | [Countdown](antd-countdown.md) |
| 0.47 | 1 | [NzSelectClear](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzselectclear.md) |
| 0.47 | 1 | [InputField](../leboncoin-spark-web/spark-inputfield.md) |
| 0.48 | 1 | [ColorClear](antd-colorclear.md) |
| 0.48 | 1 | [Form.ErrorList](antd-form-errorlist.md) |
| 0.48 | 1 | [Anchor](antd-anchor.md) |
| 0.48 | 1 | [Input](../react-component-select/rc-component-select-input.md) |
| 0.48 | 1 | [Slider](../ng-zorro-ng-zorro-antd/ng-zorro-antd-slider.md) |
| 0.48 | 1 | [Steps](antd-components-steps-index-steps.md) |
| 0.48 | 1 | [BackTop](antd-components-back-top-index-backtop.md) |
| 0.49 | 1 | [Form.List](antd-form-list.md) |
| 0.49 | 1 | [CalendarHeader](antd-calendarheader.md) |
| 0.49 | 1 | [Dropdown](antd-dropdown.md) |
| 0.49 | 1 | [NzSubMenuTitle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsubmenutitle.md) |
| 0.49 | 1 | [AccordionItem](../mui-base-ui/base-ui-react-accordionitem.md) |
| 0.49 | 1 | [NgAntdColorPreset](../ng-zorro-ng-zorro-antd/ng-zorro-antd-ngantdcolorpreset.md) |
| 0.49 | 1 | [ActionButton](../ant-design-x/ant-design-x-actionbutton.md) |
| 0.50 | 1 | [PurePanel](antd-components-float-button-purepanel-purepanel.md) |
| 0.50 | 1 | [HookModal](antd-hookmodal.md) |
| 0.50 | 1 | [PickerButton](antd-pickerbutton.md) |
| 0.50 | 1 | [PanelPresets](antd-panelpresets.md) |
| 0.50 | 1 | [Drawer](antd-drawer.md) |
| 0.50 | 1 | [NzColorBlock](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcolorblock.md) |
| 0.50 | 1 | [ColorPicker](../react-component-color-picker/rc-component-color-picker-colorpicker.md) |
| 0.50 | 1 | [TabGroup](../tailwindlabs-headlessui/headlessui-vue-tabgroup.md) |
| 0.50 | 1 | [PureList · antd](antd-components-notification-purelist-purelist.md) |
| 0.50 | 1 | [PureList · antd](antd-components-message-purelist-purelist.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/color-picker/components/ColorSlider.tsx`
- Read on 2026-12-02
- Fingerprint `428696300b49`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
