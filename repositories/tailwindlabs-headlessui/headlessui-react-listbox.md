---
component: tailwindlabs/headlessui#packages/@headlessui-react/src/components/listbox/listbox.tsx:Listbox
name: Listbox
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 2.2.10
score: 67.91
dimensions:
  accessibility: null
  api-design: 0.7
  code-quality: 0.6638
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: 0
  performance: 0.4746
  resilience: 0.7143
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: null
findings: 16
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - input-documentation
  - light-dependencies
  - required-input-defaults
  - simple-functions
  - small-bundle
  - small-compressed-bundle
  - small-files
  - state-coverage
  - translatable-text
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/radio-group/radio-group.tsx:RadioGroup
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/combobox/combobox.tsx:Combobox
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/switch/switch.tsx:Switch
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/checkbox/checkbox.tsx:Checkbox
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/disclosure/disclosure.tsx:Disclosure
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: bdfd691d9581
---

# Listbox

[← all components](../../README.md) · 67.9 · react · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Listbox
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Listbox"]{1.000, 0.700, 0.071, 0.831, 0.475, 0.664, 1.000, 0.000, 0.714, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 70% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 2 of 5 | 47%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 66%, below threshold |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 71% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, defaultValue, form, name, onChange, by, invalid, disabled, horizontal, multiple, __demoMode. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 38 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 133672 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: value, defaultValue, form, name, onChange, by, invalid, disabled, horizontal, multiple, __demoMode. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| File size | Code Quality | 6% | The component is small enough to read in one sitting. | The component is 863 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Missing required inputs | Resilience & Error Handling | 14% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'value', 'defaultValue', 'form', 'name', 'onChange', 'by', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Dependency weight | Performance | 25% | The component delivers little code from outside its own repository. | The component delivers 304.2 KB of code from outside its repository, most of it from @floating-ui/react, @react-aria/interactions, @floating-ui/core. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. |
| Compressed bundle size | Performance | 56% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 19216 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/@headlessui-react/src/components/listbox/listbox.tsx:202` | `react/exhaustive-deps` | error | React Hook useCallback has missing dependencies: 'data.mode', and 'compare' |
| `packages/@headlessui-react/src/components/listbox/listbox.tsx:604` | `react/exhaustive-deps` | error | React Hook useCallback has a missing dependency: 'data' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 6 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
LabelProvider
└─ FloatingProvider
   └─ ListboxContext.Provider
      └─ ListboxDataContext.Provider
         └─ OpenClosedProvider        text from computed
            └─ FormFields             when name is provided and value is provided
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [FloatingProvider](headlessui-react-floatingprovider.md) | `../../internal/floating` | 66.0 |
| [FormFields](headlessui-react-formfields.md) | `../../internal/form-fields` | 55.6 |
| ListboxContext.Provider | `./listbox-machine-glue` | _not audited_ |
| ListboxDataContext.Provider | — | _not audited_ |
| [OpenClosedProvider](headlessui-react-openclosedprovider.md) | `../../internal/open-closed` | 68.8 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Home](playground-react-page-examples-listbox-listbox-with-pure-tailwind-ba307042-home.md) | 51.1 |
| [Home](playground-react-playgrounds-react-page-examples-listbox-listbox-overlaps-home.md) | 51.4 |
| [App](playground-react-playgrounds-react-page-examples-combinations-form-app.md) | 54.1 |

## How it compares

```mermaid
quadrantChart
    title Listbox
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Listbox: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioGroup · headlessui/react: [0.82, 0.68]
    Combobox: [0.61, 0.34]
    Switch: [0.38, 0.90]
    Checkbox: [0.24, 0.88]
    Disclosure: [0.14, 0.87]
    Cascader: [0.11, 0.47]
    Tooltip: [0.10, 0.41]
    Dialog: [0.08, 0.72]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.14 | 1 | [RadioGroup · @headlessui/react](headlessui-react-radiogroup.md) |
| 0.20 | 1 | [Combobox](headlessui-react-combobox.md) |
| 0.27 | 1 | [Switch](headlessui-react-switch.md) |
| 0.31 | 1 | [Checkbox](headlessui-react-checkbox.md) |
| 0.35 | 1 | [Disclosure](headlessui-react-disclosure.md) |
| 0.35 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.36 | 1 | [Tooltip](headlessui-react-tooltip.md) |
| 0.36 | 1 | [Dialog](headlessui-react-dialog.md) |
| 0.36 | 1 | [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) |
| 0.37 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.37 | 1 | [Popover](headlessui-react-popover.md) |
| 0.37 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |
| 0.37 | 1 | [Menu](headlessui-react-menu.md) |
| 0.37 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.38 | 1 | [RadioGroupOption](headlessui-react-radiogroupoption.md) |
| 0.38 | 1 | [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) |
| 0.38 | 1 | [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) |
| 0.38 | 1 | [TabGroup](headlessui-react-tabgroup.md) |
| 0.39 | 1 | [CollapsibleRoot](../mui-base-ui/base-ui-react-collapsibleroot.md) |
| 0.39 | 1 | [Accordion](../radix-ui-primitives/radix-ui-react-accordion-accordion.md) |
| 0.39 | 1 | [ListboxOptions](headlessui-react-listboxoptions.md) |
| 0.39 | 1 | [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) |
| 0.39 | 1 | [PopoverPanel](headlessui-react-popoverpanel.md) |
| 0.39 | 1 | [Menubar](../radix-ui-primitives/radix-ui-react-menubar-menubar.md) |
| 0.40 | 1 | [RadioGroup · @base-ui/react](../mui-base-ui/base-ui-react-radiogroup.md) |
| 0.40 | 1 | [AccordionItem](../mui-base-ui/base-ui-react-accordionitem.md) |
| 0.40 | 1 | [Dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) |
| 0.40 | 1 | [Field](headlessui-react-field.md) |
| 0.40 | 1 | [NzTreeView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-components-tree-view-tree-view-nztreeview.md) |
| 0.40 | 1 | [MenuItems](headlessui-react-menuitems.md) |
| 0.40 | 1 | [RadioGroupItem](../radix-ui-primitives/radix-ui-react-radio-group-radiogroupitem.md) |
| 0.40 | 1 | [SliderRoot](../mui-base-ui/base-ui-react-sliderroot.md) |
| 0.40 | 1 | [Actions](../ant-design-x/ant-design-x-actions.md) |
| 0.40 | 1 | [Drawer](../leboncoin-spark-web/spark-ui-components-drawer.md) |
| 0.41 | 1 | [MenuCheckboxItem](../mui-base-ui/base-ui-react-menucheckboxitem.md) |
| 0.41 | 1 | [Collapsible](../radix-ui-primitives/radix-ui-react-collapsible-collapsible.md) |
| 0.41 | 1 | [ComboboxOptions](headlessui-react-comboboxoptions.md) |
| 0.41 | 1 | [QRCodeSVG](../react-component-qrcode/rc-component-qrcode-qrcodesvg.md) |
| 0.41 | 1 | [AlertDialog](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialog.md) |
| 0.41 | 1 | [MenuItem](headlessui-react-menuitem.md) |

## Where these numbers came from

- Source: `packages/@headlessui-react/src/components/listbox/listbox.tsx`
- Read on 2026-12-02
- Fingerprint `bdfd691d9581`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
