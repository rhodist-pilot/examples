---
component: tusen-ai/naive-ui#src/dynamic-tags/src/DynamicTags.tsx:DynamicTags
name: DynamicTags
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 60.5
dimensions:
  accessibility: null
  api-design: 0.5377
  code-quality: 0.91
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.5
  resilience: 0.5333
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - changelog
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/radio/src/RadioGroup.tsx:RadioGroup
  - tusen-ai/naive-ui#src/checkbox/src/CheckboxGroup.tsx:CheckboxGroup
  - tusen-ai/naive-ui#src/transfer/src/Transfer.tsx:Transfer
  - tusen-ai/naive-ui#src/color-picker/src/ColorInputUnit.tsx:ColorInputUnit
  - tusen-ai/naive-ui#src/popselect/src/PopselectPanel.tsx:PopselectPanel
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 891445046f98
---

# DynamicTags

[← all components](../../README.md) · 60.5 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title DynamicTags
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["DynamicTags"]{1.000, 0.538, 0.143, 0.000, 0.500, 0.910, 1.000, 0.533, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 6 | 54%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 91% |
| Dependencies | 0.07 | 70% | 1 of 1 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 53% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: size, closable, defaultValue, value, inputClass, inputStyle, inputProps, max, tagClass, tagStyle, renderTag, onCreate, onUpdate:value, onUpdateValue, onChange. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Typed inputs | API Design | 20% | Every input declares its type. | Add types to every public input. Untyped: size, defaultValue, value, inputStyle, inputProps, max, tagStyle, renderTag, onCreate, onUpdate:value, onUpdateValue, onChange. |
| Input defaults | API Design | 36% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 206996 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 2% | Gzipped bundle is 30258 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
NSpace
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| NSpace | `../../space` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title DynamicTags
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DynamicTags: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioGroup: [0.82, 0.65]
    CheckboxGroup: [0.64, 0.69]
    Transfer · naive-ui: [0.58, 0.58]
    ColorInputUnit: [0.53, 0.63]
    PopselectPanel: [0.42, 0.65]
    Transfer · naive-ui: [0.21, 0.68]
    Time: [0.11, 0.90]
    DropdownOption: [0.08, 0.59]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [RadioGroup](naive-ui-radiogroup.md) |
| 0.29 | 1 | [CheckboxGroup](naive-ui-checkboxgroup.md) |
| 0.30 | 1 | [Transfer · naive-ui](naive-ui-src-transfer-src-transfer-transfer.md) |
| 0.30 | 1 | [ColorInputUnit](naive-ui-colorinputunit.md) |
| 0.31 | 1 | [PopselectPanel](naive-ui-popselectpanel.md) |
| 0.33 | 1 | [Transfer · naive-ui](naive-ui-src-legacy-transfer-src-transfer-transfer.md) |
| 0.34 | 1 | [Time](naive-ui-time.md) |
| 0.34 | 1 | [DropdownOption](naive-ui-dropdownoption.md) |
| 0.34 | 1 | [NScrollbar](naive-ui-nscrollbar.md) |
| 0.34 | 1 | [Equation](naive-ui-equation.md) |
| 0.34 | 1 | [PairPreset](naive-ui-pairpreset.md) |
| 0.35 | 1 | [InputPreset](naive-ui-inputpreset.md) |
| 0.35 | 1 | [TabsButton](naive-ui-tabsbutton.md) |
| 0.36 | 1 | [VirtualList](naive-ui-virtuallist.md) |
| 0.36 | 1 | [ColorInput](naive-ui-colorinput.md) |
| 0.36 | 1 | [SelectItem](../mui-base-ui/base-ui-react-selectitem.md) |
| 0.36 | 1 | [NzSubmenuInlineChild](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsubmenuinlinechild.md) |
| 0.36 | 1 | [NotificationProvider](naive-ui-notificationprovider.md) |
| 0.36 | 1 | [DropdownGroup](naive-ui-dropdowngroup.md) |
| 0.36 | 1 | [ColorPicker](naive-ui-colorpicker.md) |
| 0.37 | 1 | [LoadingBarProvider](naive-ui-loadingbarprovider.md) |
| 0.37 | 1 | [CascaderSelectMenu](naive-ui-cascaderselectmenu.md) |
| 0.37 | 1 | [QRCodeSVG](../react-component-qrcode/rc-component-qrcode-qrcodesvg.md) |
| 0.37 | 1 | [PanelHeader](naive-ui-panelheader.md) |
| 0.37 | 1 | [Menu](naive-ui-menu.md) |
| 0.37 | 1 | [TooltipPositioner](../mui-base-ui/base-ui-react-tooltippositioner.md) |
| 0.37 | 1 | [Rate](naive-ui-rate.md) |
| 0.37 | 1 | [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) |
| 0.37 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.37 | 1 | [PreviewCardPositioner](../mui-base-ui/base-ui-react-previewcardpositioner.md) |
| 0.37 | 1 | [NavigationMenuPositioner](../mui-base-ui/base-ui-react-navigationmenupositioner.md) |
| 0.37 | 1 | [MotionWrapper](naive-ui-motionwrapper.md) |
| 0.37 | 1 | [TransferFilter](naive-ui-src-transfer-src-transferfilter-transferfilter.md) |
| 0.37 | 1 | [Toggle](../mui-base-ui/base-ui-react-toggle.md) |
| 0.37 | 1 | [RadioGroupOption](../tailwindlabs-headlessui/headlessui-react-radiogroupoption.md) |
| 0.37 | 1 | [Rect](naive-ui-rect.md) |
| 0.37 | 1 | [DynamicInput](naive-ui-dynamicinput.md) |
| 0.38 | 1 | [CollapseItemContent](naive-ui-collapseitemcontent.md) |
| 0.38 | 1 | [InputOtp](naive-ui-inputotp.md) |
| 0.38 | 1 | [NzSiderTrigger](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsidertrigger.md) |

## Where these numbers came from

- Source: `src/dynamic-tags/src/DynamicTags.tsx`
- Read on 2026-12-04
- Fingerprint `891445046f98`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
