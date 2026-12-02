---
component: ant-design/ant-design#components/calendar/Header.tsx:CalendarHeader
name: CalendarHeader
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 65.08
dimensions:
  accessibility: 0.5
  api-design: 0.6286
  code-quality: 0.9316
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: 0
  performance: 0.5
  resilience: 0.3333
  security: 1
  testing: 0.7077
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - keyboard-operability
  - null-tolerance
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/table/hooks/useFilter/FilterSearch.tsx:FilterSearch
  - ant-design/ant-design#components/color-picker/components/ColorInput.tsx:ColorInput
  - ant-design/ant-design#components/color-picker/components/ColorHsbInput.tsx:ColorHsbInput
  - ant-design/ant-design#components/color-picker/components/ColorRgbInput.tsx:ColorRgbInput
  - ant-design/ant-design#components/color-picker/components/ColorSteppers.tsx:ColorSteppers
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3c0f6c9a5b79
---

# CalendarHeader

[← all components](../../README.md) · 65.1 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title CalendarHeader
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["CalendarHeader"]{0.500, 1.000, 0.629, 0.143, 0.708, 0.500, 0.932, 1.000, 0.000, 0.333, 0.750, 1.000, 1.000}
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
| Testing | 0.12 | 60% | 4 of 5 | 71% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 93% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 33%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, style, prefixCls, value, validRange, generateConfig, locale, mode, fullscreen, onChange, onModeChange. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing optional inputs | Resilience & Error Handling | 33% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 3 deep: 2 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ FormItemInputContext.Provider  text from computed
│  ├─ YearSelect
│  └─ MonthSelect                 when mode is 'month'
└─ ModeSwitch
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **YearSelect** — Responds to pointer input but not to the keyboard.
- (!) **MonthSelect** — Responds to pointer input but not to the keyboard.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| FormItemInputContext.Provider | `../form/context` | _not audited_ |
| ModeSwitch | — | _not audited_ |
| MonthSelect | — | _not audited_ |
| YearSelect | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title CalendarHeader
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CalendarHeader: [0.93, 0.50] radius: 8, color: #1a7f37
    FilterSearch: [0.82, 0.24]
    ColorInput: [0.64, 0.10]
    ColorHsbInput +1 tied: [0.54, 0.31]
    ColorSteppers: [0.23, 0.28]
    ColorTrigger: [0.09, 0.45]
    Editable: [0.09, 0.90]
    ColorAlphaInput +1 tied: [0.08, 0.30]
    BackTop: [0.08, 0.35]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 1 | [FilterSearch](antd-filtersearch.md) |
| 0.32 | 1 | [ColorInput](antd-colorinput.md) |
| 0.34 | 2 | [ColorHsbInput](antd-colorhsbinput.md), [ColorRgbInput](antd-colorrgbinput.md) |
| 0.39 | 1 | [ColorSteppers](antd-colorsteppers.md) |
| 0.41 | 1 | [ColorTrigger](antd-colortrigger.md) |
| 0.41 | 1 | [Editable](antd-editable.md) |
| 0.42 | 2 | [ColorAlphaInput](antd-coloralphainput.md), [ColorHexInput](antd-colorhexinput.md) |
| 0.42 | 1 | [BackTop](antd-components-back-top-index-backtop.md) |
| 0.42 | 1 | [ColorPresets](antd-colorpresets.md) |
| 0.43 | 1 | [MasonryItem](antd-masonryitem.md) |
| 0.43 | 1 | [CopyBtn](antd-copybtn.md) |
| 0.43 | 1 | [Overlay](antd-components-popconfirm-purepanel-overlay.md) |
| 0.44 | 1 | [ColorPicker](../react-component-color-picker/rc-component-color-picker-colorpicker.md) |
| 0.44 | 1 | [Group](antd-components-checkbox-group-group.md) |
| 0.44 | 1 | [Checkbox](../tailwindlabs-headlessui/headlessui-react-checkbox.md) |
| 0.44 | 1 | [SenderSwitch](../ant-design-x/ant-design-x-senderswitch.md) |
| 0.45 | 1 | [Transfer.Search](antd-transfer-search.md) |
| 0.45 | 1 | [InputField](../leboncoin-spark-web/spark-inputfield.md) |
| 0.45 | 1 | [ColorClear](antd-colorclear.md) |
| 0.46 | 1 | [Progress](antd-components-image-progress-progress.md) |
| 0.46 | 1 | [NgAntdColorBlock](../ng-zorro-ng-zorro-antd/ng-zorro-antd-ngantdcolorblock.md) |
| 0.46 | 1 | [NoFormStyle](antd-noformstyle.md) |
| 0.46 | 1 | [TourPanel](antd-tourpanel.md) |
| 0.46 | 1 | [StatisticTimer](antd-statistictimer.md) |
| 0.46 | 1 | [NzRateItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzrateitem.md) |
| 0.46 | 1 | [PanelPicker](antd-panelpicker.md) |
| 0.46 | 1 | [ThoughtChain.Item](../ant-design-x/ant-design-x-thoughtchain-item.md) |
| 0.46 | 1 | [Table.Grid](../leboncoin-spark-web/spark-ui-components-table-grid.md) |
| 0.46 | 1 | [Transfer.Operation](antd-transfer-operation.md) |
| 0.46 | 1 | [TransferHeader](../tusen-ai-naive-ui/naive-ui-src-legacy-transfer-src-transferheader-transferheader.md) |
| 0.47 | 1 | [Input](../react-component-select/rc-component-select-input.md) |
| 0.47 | 1 | [RefAutoComplete](antd-refautocomplete.md) |
| 0.47 | 1 | [FilterMenu](../tusen-ai-naive-ui/naive-ui-filtermenu.md) |
| 0.47 | 1 | [Line](antd-line.md) |
| 0.47 | 1 | [ListItem](antd-components-transfer-listitem-listitem.md) |
| 0.47 | 1 | [Switch](../tailwindlabs-headlessui/headlessui-react-switch.md) |
| 0.47 | 1 | [AccordionItem](../mui-base-ui/base-ui-react-accordionitem.md) |
| 0.47 | 1 | [Input.OTP](antd-input-otp.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/calendar/Header.tsx`
- Read on 2026-12-02
- Fingerprint `3c0f6c9a5b79`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
