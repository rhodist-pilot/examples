---
component: tailwindlabs/headlessui#packages/@headlessui-react/src/components/switch/switch.tsx:Switch
name: Switch
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 2.2.10
score: 77.79
dimensions:
  accessibility: null
  api-design: 0.7143
  code-quality: 0.9684
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.8694
  resilience: 0.875
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: null
findings: 9
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - input-documentation
  - state-coverage
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/checkbox/checkbox.tsx:Checkbox
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/radio-group/radio-group.tsx:RadioGroup
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/listbox/listbox.tsx:Listbox
  - react-component/color-picker#es/ColorPicker.js:ColorPicker
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/combobox/combobox.tsx:Combobox
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: b6edada226aa
---

# Switch

[← all components](../../README.md) · 77.8 · react · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Switch
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Switch"]{1.000, 0.714, 0.071, 0.800, 0.869, 0.968, 1.000, 0.875, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 71% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 5 of 5 | 87% |
| Code Quality | 0.08 | 70% | 8 of 8 | 97% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 2 of 2 | 88% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, disabled, checked, defaultChecked, onChange, name, value, form, autoFocus. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: id, disabled, checked, defaultChecked, onChange, name, value, form, autoFocus. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
└─ FormFields  when name is provided
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [FormFields](headlessui-react-formfields.md) | `../../internal/form-fields` | 55.6 |
| [Fragment](../sveltejs-svelte/svelte-fragment.md) | `react` | 55.4 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Home](playground-react-playgrounds-react-page-examples-tabs-tabs-with-pure-tailwind-home.md) | 50.6 |
| [Home](playground-react-page-examples-switch-switch-with-pure-tailwind-50fa8f3c-home.md) | 51.6 |
| [App](playground-react-playgrounds-react-page-examples-combinations-form-app.md) | 54.1 |

## How it compares

```mermaid
quadrantChart
    title Switch
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Switch: [0.93, 0.50] radius: 8, color: #1a7f37
    Checkbox: [0.82, 0.49]
    RadioGroup: [0.65, 0.38]
    Listbox: [0.44, 0.28]
    ColorPicker: [0.17, 0.22]
    Combobox: [0.15, 0.19]
    ThoughtChain: [0.10, 0.10]
    Dialog: [0.09, 0.40]
    TypedSegmented: [0.08, 0.31]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.18 | 1 | [Checkbox](headlessui-react-checkbox.md) |
| 0.22 | 1 | [RadioGroup](headlessui-react-radiogroup.md) |
| 0.27 | 1 | [Listbox](headlessui-react-listbox.md) |
| 0.34 | 1 | [ColorPicker](../react-component-color-picker/rc-component-color-picker-colorpicker.md) |
| 0.34 | 1 | [Combobox](headlessui-react-combobox.md) |
| 0.36 | 1 | [ThoughtChain](../ant-design-x/ant-design-x-thoughtchain.md) |
| 0.36 | 1 | [Dialog](headlessui-react-dialog.md) |
| 0.36 | 1 | [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) |
| 0.36 | 1 | [FocusTrap](headlessui-react-focustrap.md) |
| 0.37 | 1 | [FilterMenu](../tusen-ai-naive-ui/naive-ui-filtermenu.md) |
| 0.37 | 1 | [RawOptionList](../react-component-cascader/rc-component-cascader-rawoptionlist.md) |
| 0.37 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.37 | 1 | [FilterSearch](../ant-design-ant-design/antd-filtersearch.md) |
| 0.37 | 1 | [Disclosure](headlessui-react-disclosure.md) |
| 0.37 | 1 | [Collapsible](../radix-ui-primitives/radix-ui-react-collapsible-collapsible.md) |
| 0.37 | 1 | [NzTreeView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-components-tree-view-tree-view-nztreeview.md) |
| 0.37 | 1 | [TransferHeader](../tusen-ai-naive-ui/naive-ui-src-legacy-transfer-src-transferheader-transferheader.md) |
| 0.37 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.37 | 1 | [NzModalTitle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodaltitle.md) |
| 0.37 | 1 | [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) |
| 0.37 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |
| 0.37 | 1 | [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) |
| 0.38 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.38 | 1 | [RadioGroupOption](headlessui-react-radiogroupoption.md) |
| 0.38 | 1 | [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) |
| 0.38 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.38 | 1 | [CollapsibleRoot](../mui-base-ui/base-ui-react-collapsibleroot.md) |
| 0.38 | 1 | [SenderSwitch](../ant-design-x/ant-design-x-senderswitch.md) |
| 0.38 | 1 | [PopoverButton](headlessui-react-popoverbutton.md) |
| 0.38 | 1 | [ColorInput](../tusen-ai-naive-ui/naive-ui-colorinput.md) |
| 0.38 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.38 | 1 | [Menu](headlessui-react-menu.md) |
| 0.38 | 1 | [Group](../ant-design-ant-design/antd-components-checkbox-group-group.md) |
| 0.38 | 1 | [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) |
| 0.38 | 1 | [RadioGroupItem](../radix-ui-primitives/radix-ui-react-radio-group-radiogroupitem.md) |
| 0.38 | 1 | [Tooltip](headlessui-react-tooltip.md) |
| 0.38 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.38 | 1 | [TransferListItem](../tusen-ai-naive-ui/naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) |
| 0.38 | 1 | [ColorPickerTrigger](../tusen-ai-naive-ui/naive-ui-colorpickertrigger.md) |
| 0.39 | 1 | [Accordion](../radix-ui-primitives/radix-ui-react-accordion-accordion.md) |

## Where these numbers came from

- Source: `packages/@headlessui-react/src/components/switch/switch.tsx`
- Read on 2026-12-02
- Fingerprint `b6edada226aa`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
