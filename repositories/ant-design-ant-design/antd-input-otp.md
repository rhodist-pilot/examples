---
component: ant-design/ant-design#components/input/OTP/index.tsx:Input.OTP
name: Input.OTP
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 62.01
dimensions:
  accessibility: 0.8571
  api-design: 0.7222
  code-quality: 0.7692
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: 0.4
  performance: 0.5
  resilience: 0.1
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 17
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-inputs
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - pluralization
  - semantic-elements
  - simple-functions
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/color-picker/components/ColorSteppers.tsx:ColorSteppers
  - ant-design/ant-design#components/calendar/Header.tsx:CalendarHeader
  - ant-design/ant-design#components/dropdown/dropdown.tsx:Dropdown
  - ant-design/ant-design#components/anchor/Anchor.tsx:Anchor
  - ant-design/ant-design#components/collapse/Collapse.tsx:Collapse
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: a4a0b658fc6a
---

# Input.OTP

[← all components](../../README.md) · 62.0 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Input.OTP
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Input.OTP"]{0.857, 1.000, 0.722, 0.143, 0.000, 0.500, 0.769, 1.000, 0.400, 0.100, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 7 | 86% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 72% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 77% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 40%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 10%, below threshold |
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
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 20 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, length, variant, rootClassName, className, style, size, defaultValue, value, onChange, formatter, separator, disabled, status, mask, type, autoComplete, onInput, classNames, styles. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 30 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input defaults | API Design | 6% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 20% | Every optional input can be left out without breaking the component. | Add defensive access for the 16 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/input/OTP/index.tsx:230` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'setValueCells' |
| `components/input/OTP/index.tsx:374` | `jsx-a11y/no-autofocus` | error | The `autoFocus` attribute is found here, which can cause usability issues for sighted and non-sighted users. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 4 deep: 1 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div                               role="group"
└─ FormItemInputContext.Provider  text from i18n
   └─ React.Fragment              text from computed  ·  for each item
      ├─ OTPInput                 onFocus  ·  aria-label="(dynamic)"
      └─ Separator                when index is less than length - 1
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| FormItemInputContext.Provider | `../../form/context` | _not audited_ |
| [OTPInput](antd-otpinput.md) | `./OTPInput` | 68.0 |
| React.Fragment | `react` | _not audited_ |
| Separator | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Input.OTP
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Input.OTP: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorSteppers: [0.82, 0.46]
    CalendarHeader: [0.71, 0.59]
    Dropdown: [0.58, 0.75]
    Anchor: [0.50, 0.61]
    Collapse: [0.42, 0.90]
    GradientColorSlider: [0.22, 0.36]
    Affix: [0.09, 0.82]
    InputField: [0.08, 0.19]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.46 | 1 | [ColorSteppers](antd-colorsteppers.md) |
| 0.47 | 1 | [CalendarHeader](antd-calendarheader.md) |
| 0.47 | 1 | [Dropdown](antd-dropdown.md) |
| 0.48 | 1 | [Anchor](antd-anchor.md) |
| 0.48 | 1 | [Collapse](antd-collapse.md) |
| 0.49 | 1 | [GradientColorSlider](antd-gradientcolorslider.md) |
| 0.49 | 1 | [Affix](antd-affix.md) |
| 0.49 | 1 | [InputField](../leboncoin-spark-web/spark-inputfield.md) |
| 0.50 | 1 | [Group](antd-components-checkbox-group-group.md) |
| 0.50 | 1 | [RefAutoComplete](antd-refautocomplete.md) |
| 0.50 | 1 | [ColorTrigger](antd-colortrigger.md) |
| 0.50 | 1 | [ColorInput](antd-colorinput.md) |
| 0.50 | 1 | [Masonry](antd-masonry.md) |
| 0.50 | 1 | [NzBadgeSup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbadgesup.md) |
| 0.50 | 1 | [ColorClear](antd-colorclear.md) |
| 0.50 | 1 | [Switch](antd-switch.md) |
| 0.50 | 1 | [TabGroup](../tailwindlabs-headlessui/headlessui-vue-tabgroup.md) |
| 0.50 | 1 | [NgAntdColorPicker](../ng-zorro-ng-zorro-antd/ng-zorro-antd-ngantdcolorpicker.md) |
| 0.51 | 1 | [Drawer](antd-drawer.md) |
| 0.51 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.51 | 1 | [Watermark](antd-watermark.md) |
| 0.51 | 1 | [Pagination](antd-pagination.md) |
| 0.51 | 1 | [CheckboxGroup](../tusen-ai-naive-ui/naive-ui-checkboxgroup.md) |
| 0.51 | 1 | [NzCascaderOption](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcascaderoption.md) |
| 0.51 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.51 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |
| 0.51 | 1 | [ColorPresets](antd-colorpresets.md) |
| 0.51 | 1 | [Circular](../leboncoin-spark-android/spark-circular.md) |
| 0.51 | 1 | [DropdownField](../leboncoin-spark-web/spark-dropdownfield.md) |
| 0.51 | 1 | [SingleColorSlider](antd-singlecolorslider.md) |
| 0.51 | 1 | [Slider](../ng-zorro-ng-zorro-antd/ng-zorro-antd-slider.md) |
| 0.51 | 1 | [CollapsibleRoot](../mui-base-ui/base-ui-react-collapsibleroot.md) |
| 0.51 | 1 | [FilterSearch](antd-filtersearch.md) |
| 0.51 | 1 | [Popover](antd-popover.md) |
| 0.52 | 1 | [RangeSlider](../leboncoin-spark-android/spark-rangeslider.md) |
| 0.52 | 2 | [ColorAlphaInput](antd-coloralphainput.md), [ColorHexInput](antd-colorhexinput.md) |
| 0.52 | 1 | [OTPInput](antd-otpinput.md) |
| 0.52 | 1 | [BackTop](antd-components-float-button-backtop-backtop.md) |
| 0.52 | 1 | [NoFormStyle](antd-noformstyle.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/input/OTP/index.tsx`
- Read on 2026-12-02
- Fingerprint `a4a0b658fc6a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
