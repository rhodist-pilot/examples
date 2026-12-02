---
component: ant-design/ant-design#components/radio/group.tsx:Group
name: Group
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 67.17
dimensions:
  accessibility: 0
  api-design: 0.5714
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 1
  performance: 0.5
  resilience: 0.7273
  security: 1
  testing: 0.9077
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - input-documentation
  - required-input-defaults
  - semantic-elements
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - react-component/color-picker#es/ColorPicker.js:ColorPicker
  - react-component/slider#es/Slider.js:Slider
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/checkbox/checkbox.tsx:Checkbox
  - react-component/rate#es/Rate.js:Rate
  - ant-design/x#es/sender/SenderSwitch.js:SenderSwitch
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 7a2f3f18ee0f
---

# Group

[← all components](../../README.md) · 67.2 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Group
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Group"]{0.000, 1.000, 0.571, 0.143, 0.908, 0.500, 1.000, 1.000, 1.000, 0.727, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 0 of 1 · 1 could not be checked | 0%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 57%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 91% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 73% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 25 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, rootClassName, classNames, styles, options, buttonStyle, disabled, children, size, style, id, optionType, name, defaultValue, value, block, onChange, onMouseEnter, onMouseLeave, onFocus, onBlur, orientation, vertical, role. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, className, rootClassName, classNames, styles, options, buttonStyle, disabled, children, size, style, id, optionType, name, defaultValue, value, block, onChange, onMouseEnter, onMouseLeave, onFocus, onBlur, orientation, vertical, role. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing required inputs | Resilience & Error Handling | 18% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'prefixCls', 'className', 'rootClassName', 'classNames', 'styles', 'options', 'children', 'size', 'style', 'id', 'defaultValue', 'value', 'onMouseEnter', 'onMouseLeave', 'onFocus', 'onBlur', 'orientation', 'vertical', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div                           onFocus onBlur  ·  role="(dynamic)"
└─ RadioGroupContextProvider  text from prop
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| RadioGroupContextProvider | `./context` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Group
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Group: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorPicker · rc-component/color-picker: [0.82, 0.43]
    Slider: [0.73, 0.18]
    Checkbox: [0.58, 0.90]
    Rate: [0.46, 0.51]
    SenderSwitch: [0.35, 0.29]
    Cascader: [0.33, 0.50]
    TypedSegmented: [0.29, 0.59]
    Collapse: [0.08, 0.19]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.37 | 1 | [ColorPicker · @rc-component/color-picker](../react-component-color-picker/rc-component-color-picker-colorpicker.md) |
| 0.37 | 1 | [Slider](../react-component-slider/rc-component-slider-slider.md) |
| 0.38 | 1 | [Checkbox](../tailwindlabs-headlessui/headlessui-react-checkbox.md) |
| 0.39 | 1 | [Rate](../react-component-rate/rc-component-rate-rate.md) |
| 0.40 | 1 | [SenderSwitch](../ant-design-x/ant-design-x-senderswitch.md) |
| 0.40 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.40 | 1 | [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) |
| 0.41 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.42 | 1 | [Input](../react-component-select/rc-component-select-input.md) |
| 0.42 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.42 | 1 | [Switch](../tailwindlabs-headlessui/headlessui-react-switch.md) |
| 0.43 | 1 | [QRCode](antd-qrcode.md) |
| 0.43 | 1 | [Handle](../react-component-slider/rc-component-slider-handle.md) |
| 0.43 | 1 | [Tabs](../react-component-tabs/rc-component-tabs-tabs.md) |
| 0.43 | 1 | [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) |
| 0.44 | 1 | [ComboboxProvider](../leboncoin-spark-web/spark-ui-components-comboboxprovider.md) |
| 0.44 | 1 | [SliderRoot](../mui-base-ui/base-ui-react-sliderroot.md) |
| 0.44 | 1 | [SelectProvider](../leboncoin-spark-web/spark-ui-components-selectprovider.md) |
| 0.44 | 1 | [DropdownProvider](../leboncoin-spark-web/spark-ui-components-dropdownprovider.md) |
| 0.44 | 1 | [RefDrawerPopup](../react-component-drawer/rc-component-drawer-refdrawerpopup.md) |
| 0.44 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.45 | 1 | [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) |
| 0.45 | 1 | [Dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) |
| 0.45 | 1 | [ImgCrop](../nanxiaobei-antd-img-crop/antd-img-crop-imgcrop.md) |
| 0.45 | 1 | [ColorPicker · antd](antd-colorpicker.md) |
| 0.45 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |
| 0.45 | 1 | [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.45 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.45 | 1 | [Think](../ant-design-x/ant-design-x-think.md) |
| 0.46 | 1 | [RadioGroup](../mui-base-ui/base-ui-react-radiogroup.md) |
| 0.46 | 1 | [SliderThumb](../mui-base-ui/base-ui-react-sliderthumb.md) |
| 0.46 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.46 | 1 | [CollapsibleRoot](../mui-base-ui/base-ui-react-collapsibleroot.md) |
| 0.46 | 2 | [NextScript · next](../vercel-next-js/next-nextscript.md), [NextScript · next](../vercel-next-js/next-nextscript.md) |
| 0.46 | 1 | [Filler](../react-component-virtual-list/rc-component-virtual-list-filler.md) |
| 0.46 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.46 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.46 | 1 | [FieldControl](../mui-base-ui/base-ui-react-fieldcontrol.md) |
| 0.46 | 1 | [List](../react-component-virtual-list/rc-component-virtual-list-list.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/radio/group.tsx`
- Read on 2026-12-02
- Fingerprint `7a2f3f18ee0f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
