---
component: react-component/segmented#es/index.js:TypedSegmented
name: TypedSegmented
repository: react-component/segmented
origin: installed
owner: null
ownerSource: null
version: 1.4.0
score: 68.34
dimensions:
  accessibility: 0.8333
  api-design: 0.6429
  code-quality: 0.925
  composition: 0.75
  dependencies: 1
  documentation: 0.2143
  i18n: 1
  performance: 0.5952
  resilience: 0.8182
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-inputs
  - input-documentation
  - required-input-defaults
  - semantic-elements
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/checkbox/checkbox.tsx:Checkbox
  - mui/base-ui#accordion/root/AccordionRoot.mjs:AccordionRoot
  - mui/base-ui#toggle-group/ToggleGroup.mjs:ToggleGroup
  - mui/base-ui#menu/radio-group/MenuRadioGroup.mjs:MenuRadioGroupPlain
  - mui/base-ui#checkbox-group/CheckboxGroup.mjs:CheckboxGroup
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 0e8070ce223e
---

# TypedSegmented

[← all components](../../README.md) · 68.3 · react · react-component/segmented

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TypedSegmented
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["TypedSegmented"]{0.833, 1.000, 0.643, 0.214, 0.000, 0.595, 0.925, 1.000, 1.000, 0.818, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 | 83% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 64%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 93% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 82% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, direction, vertical, options, disabled, defaultValue, value, name, onChange, className, style, styles, classNames, motionName, itemRender. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, direction, vertical, options, disabled, defaultValue, value, name, onChange, className, style, styles, classNames, motionName, itemRender. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Missing required inputs | Resilience & Error Handling | 45% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'direction', 'value', 'name', 'style', 'classNames', 'itemRender', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 60% | The component delivers 67.1 KB of code from outside its repository, most of it from @rc-component/motion, @rc-component/util, react-is. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/index.js:1` | `no-func-assign` | error | '_extends' is a function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div                name "segmented control"  ·  role="radiogroup"  ·  aria-label="segmented control"  ·  aria-orientation="(dynamic)"
└─ div             text from i18n
   └─ MotionThumb
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| MotionThumb | `./MotionThumb` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title TypedSegmented
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TypedSegmented: [0.93, 0.50] radius: 8, color: #1a7f37
    Checkbox: [0.82, 0.90]
    AccordionRoot: [0.44, 0.43]
    ToggleGroup: [0.35, 0.21]
    MenuRadioGroupPlain: [0.23, 0.44]
    CheckboxGroup: [0.23, 0.44]
    ColorPicker: [0.20, 0.32]
    TabsRoot: [0.14, 0.32]
    CollapsibleRoot: [0.08, 0.44]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.31 | 1 | [Checkbox](../tailwindlabs-headlessui/headlessui-react-checkbox.md) |
| 0.33 | 1 | [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) |
| 0.34 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.35 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |
| 0.35 | 1 | [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) |
| 0.35 | 1 | [ColorPicker](../react-component-color-picker/rc-component-color-picker-colorpicker.md) |
| 0.35 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.36 | 1 | [CollapsibleRoot](../mui-base-ui/base-ui-react-collapsibleroot.md) |
| 0.36 | 1 | [Switch](../tailwindlabs-headlessui/headlessui-react-switch.md) |
| 0.36 | 1 | [RadioGroup · @base-ui/react](../mui-base-ui/base-ui-react-radiogroup.md) |
| 0.37 | 1 | [SenderSwitch](../ant-design-x/ant-design-x-senderswitch.md) |
| 0.37 | 1 | [RadioGroup · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-radiogroup.md) |
| 0.37 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.37 | 1 | [SliderRoot](../mui-base-ui/base-ui-react-sliderroot.md) |
| 0.37 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.38 | 1 | [FieldControl](../mui-base-ui/base-ui-react-fieldcontrol.md) |
| 0.38 | 1 | [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) |
| 0.38 | 1 | [AccordionItem](../mui-base-ui/base-ui-react-accordionitem.md) |
| 0.38 | 1 | [Toggle](../mui-base-ui/base-ui-react-toggle.md) |
| 0.38 | 1 | [QRCodeSVG](../react-component-qrcode/rc-component-qrcode-qrcodesvg.md) |
| 0.39 | 1 | [SelectItem](../mui-base-ui/base-ui-react-selectitem.md) |
| 0.39 | 1 | [SelectPositioner](../mui-base-ui/base-ui-react-selectpositioner.md) |
| 0.39 | 1 | [ComboboxPositioner](../mui-base-ui/base-ui-react-comboboxpositioner.md) |
| 0.39 | 1 | [SelectProvider](../leboncoin-spark-web/spark-ui-components-selectprovider.md) |
| 0.39 | 1 | [PopoverPositioner](../mui-base-ui/base-ui-react-popoverpositioner.md) |
| 0.39 | 1 | [Listbox](../tailwindlabs-headlessui/headlessui-react-listbox.md) |
| 0.39 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.39 | 1 | [Input](../react-component-select/rc-component-select-input.md) |
| 0.39 | 2 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md), [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) |
| 0.39 | 1 | [Placeholder](../react-component-tour/rc-component-tour-placeholder.md) |
| 0.39 | 1 | [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) |
| 0.40 | 1 | [MenuPositioner](../mui-base-ui/base-ui-react-menupositioner.md) |
| 0.40 | 1 | [ForwardSystemBubble](../ant-design-x/ant-design-x-forwardsystembubble.md) |
| 0.40 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.40 | 1 | [Tour](../ant-design-ant-design/antd-tour.md) |
| 0.40 | 1 | [PreviewCardPositioner](../mui-base-ui/base-ui-react-previewcardpositioner.md) |
| 0.40 | 1 | [Menubar](../mui-base-ui/base-ui-react-menubar.md) |
| 0.40 | 1 | [Group](../ant-design-ant-design/antd-components-radio-group-group.md) |
| 0.40 | 1 | [NavigationMenuPositioner](../mui-base-ui/base-ui-react-navigationmenupositioner.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/index.js`
- Read on 2026-12-02
- Fingerprint `0e8070ce223e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
