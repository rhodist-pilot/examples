---
component: ant-design/x#es/sender/SenderSwitch.js:SenderSwitch
name: SenderSwitch
repository: ant-design/x
origin: installed
owner: null
ownerSource: null
version: 2.10.0
score: 60.47
dimensions:
  accessibility: 0.5
  api-design: 0.6429
  code-quality: 0.9167
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 0.5
  performance: 0.5
  resilience: 0.6923
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - input-documentation
  - keyboard-operability
  - required-input-defaults
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - ant-design/x#es/think/Think.js:Think
  - react-component/color-picker#es/ColorPicker.js:ColorPicker
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/checkbox/checkbox.tsx:Checkbox
  - react-component/mentions#es/Mentions.js:Mentions
  - react-component/table#es/FixedHolder/index.js:FixedHolder
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 006c90d26fe5
---

# SenderSwitch

[← all components](../../README.md) · 60.5 · react · ant-design/x

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SenderSwitch
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SenderSwitch"]{0.500, 1.000, 0.643, 0.143, 0.000, 0.500, 0.917, 1.000, 0.500, 0.692, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 2 | 50%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 64%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 50% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 69% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 13 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, className, classNames, styles, icon, style, onChange, rootClassName, loading, defaultValue, value, checkedChildren, unCheckedChildren, disabled, prefixCls. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: children, className, classNames, styles, icon, style, onChange, rootClassName, loading, defaultValue, value, checkedChildren, unCheckedChildren, disabled, prefixCls. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing required inputs | Resilience & Error Handling | 8% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'children', 'className', 'icon', 'style', 'rootClassName', 'loading', 'defaultValue', 'value', 'checkedChildren', 'unCheckedChildren', 'disabled', 'prefixCls', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 37% | The component delivers 170.9 KB of code from outside its repository, most of it from @ant-design/cssinjs, @rc-component/util, @ant-design/cssinjs-utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 1 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ Button       text from computed
   └─ children  text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Button](../ant-design-ant-design/antd-button.md) | `antd` | 82.4 |

## How it compares

```mermaid
quadrantChart
    title SenderSwitch
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SenderSwitch: [0.93, 0.50] radius: 8, color: #1a7f37
    Think: [0.82, 0.43]
    ColorPicker · rc-component/color-picker: [0.63, 0.60]
    Checkbox · headlessui/react: [0.46, 0.90]
    Mentions: [0.44, 0.50]
    FixedHolder: [0.21, 0.48]
    AccordionRoot: [0.13, 0.66]
    Cascader: [0.10, 0.65]
    Collapse: [0.08, 0.45]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.31 | 1 | [Think](ant-design-x-think.md) |
| 0.32 | 1 | [ColorPicker · @rc-component/color-picker](../react-component-color-picker/rc-component-color-picker-colorpicker.md) |
| 0.33 | 1 | [Checkbox · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-checkbox.md) |
| 0.33 | 1 | [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) |
| 0.35 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.36 | 1 | [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) |
| 0.36 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.36 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.36 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.36 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.36 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2019-ui-removescroll.md) |
| 0.36 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.36 | 1 | [ResizableTextArea](../react-component-input/rc-component-input-resizabletextarea.md) |
| 0.36 | 1 | [SelectProvider](../leboncoin-spark-web/spark-ui-components-selectprovider.md) |
| 0.36 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |
| 0.36 | 2 | [NextScript · next](../vercel-next-js/next-nextscript.md), [NextScript · next](../vercel-next-js/next-nextscript.md) |
| 0.36 | 1 | [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) |
| 0.37 | 1 | [Checkbox · @rc-component/checkbox](../react-component-checkbox/rc-component-checkbox-checkbox.md) |
| 0.37 | 1 | [SwitchRoot](../mui-base-ui/base-ui-react-switchroot.md) |
| 0.37 | 1 | [Flex](../ant-design-ant-design/antd-flex.md) |
| 0.37 | 1 | [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) |
| 0.37 | 1 | [SelectPopup](../mui-base-ui/base-ui-react-selectpopup.md) |
| 0.37 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.37 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.37 | 1 | [Sources](ant-design-x-sources.md) |
| 0.37 | 2 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md), [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) |
| 0.37 | 1 | [CollapsibleRoot](../mui-base-ui/base-ui-react-collapsibleroot.md) |
| 0.38 | 1 | [CheckboxRoot](../mui-base-ui/base-ui-react-checkboxroot.md) |
| 0.38 | 1 | [InternalPanel](../ant-design-ant-design/antd-internalpanel.md) |
| 0.38 | 1 | [ThoughtChain.Item](ant-design-x-thoughtchain-item.md) |
| 0.38 | 1 | [Switch](../tailwindlabs-headlessui/headlessui-react-switch.md) |
| 0.38 | 1 | [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) |
| 0.38 | 1 | [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.38 | 1 | [RadioGroup](../mui-base-ui/base-ui-react-radiogroup.md) |
| 0.38 | 1 | [Filler](../react-component-virtual-list/rc-component-virtual-list-filler.md) |
| 0.39 | 1 | [ColorPicker · antd](../ant-design-ant-design/antd-colorpicker.md) |
| 0.39 | 1 | [Dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) |
| 0.39 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/sender/SenderSwitch.js`
- Read on 2026-12-02
- Fingerprint `006c90d26fe5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
