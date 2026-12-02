---
component: tailwindlabs/headlessui#packages/@headlessui-react/src/components/combobox/combobox.tsx:Combobox
name: Combobox
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 2.2.10
score: 63.95
dimensions:
  accessibility: null
  api-design: 0.6571
  code-quality: 0.5415
  composition: 0.375
  dependencies: 1
  documentation: 0.0714
  i18n: 0
  performance: 0.4545
  resilience: 0.7407
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: null
findings: 20
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-inputs
  - few-todos
  - input-documentation
  - light-dependencies
  - lint-compliance
  - required-input-defaults
  - simple-functions
  - small-bundle
  - small-compressed-bundle
  - small-files
  - ssr-compatibility
  - state-coverage
  - translatable-text
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/listbox/listbox.tsx:Listbox
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/radio-group/radio-group.tsx:RadioGroup
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/switch/switch.tsx:Switch
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/checkbox/checkbox.tsx:Checkbox
  - react-component/cascader#es/Cascader.js:Cascader
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: a062417eadae
---

# Combobox

[← all components](../../README.md) · 64.0 · react · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Combobox
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Combobox"]{1.000, 0.657, 0.071, 0.831, 0.455, 0.541, 1.000, 0.000, 0.741, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 66%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 2 of 5 | 45%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 8 | 54%, below threshold |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 74% |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, defaultValue, onChange, form, name, by, invalid, disabled, onClose, __demoMode, multiple, immediate, virtual, nullable. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 69 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 144394 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1263 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: value, defaultValue, onChange, form, name, by, invalid, disabled, onClose, __demoMode, multiple, immediate, virtual, nullable. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Missing required inputs | Resilience & Error Handling | 22% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'value', 'defaultValue', 'form', 'name', 'by', 'onClose', 'nullable', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Dependency weight | Performance | 23% | The component delivers little code from outside its own repository. | The component delivers 334.4 KB of code from outside its repository, most of it from @floating-ui/react, @react-aria/interactions, @floating-ui/core. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Lint violations | Code Quality | 25% | The component's code meets the organization's lint rules. | Fix the 5 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. |
| Deferred work | Code Quality | 40% | The component's source records little deferred work in comments. | Resolve or file issues for the 3 TODO/FIXME/HACK comment(s). Deferred work belongs in the issue tracker, not the source. |
| Compressed bundle size | Performance | 50% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 20381 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Input count | API Design | 60% | The component takes few enough inputs to be understood at a glance. | The component takes 14 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

## What the linter found

5 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/@headlessui-react/src/components/combobox/combobox.tsx:341` | `react/exhaustive-deps` | error | React Hook useCallback has missing dependencies: 'data.mode', and 'compare' |
| `packages/@headlessui-react/src/components/combobox/combobox.tsx:1348` | `react/exhaustive-deps` | error | React Hook useCallback has a missing dependency: 'data' |
| `packages/@headlessui-react/src/components/combobox/combobox.tsx:1360` | `react/exhaustive-deps` | error | React Hook useMemo has unnecessary dependency: data.virtual.options |
| `packages/@headlessui-react/src/components/combobox/combobox.tsx:1455` | `react/exhaustive-deps` | error | React Hook useCallback has a missing dependency: 'machine.selectors' |
| `packages/@headlessui-react/src/components/combobox/combobox.tsx:1482` | `react/exhaustive-deps` | error | React Hook useCallback has a missing dependency: 'machine.selectors' |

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
   └─ ComboboxDataContext.Provider
      └─ ComboboxContext.Provider
         └─ OpenClosedProvider      text from computed
            └─ FormFields           when name is provided
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| ComboboxContext.Provider | `./combobox-machine-glue` | _not audited_ |
| ComboboxDataContext.Provider | — | _not audited_ |
| [FloatingProvider](headlessui-react-floatingprovider.md) | `../../internal/floating` | 66.0 |
| [FormFields](headlessui-react-formfields.md) | `../../internal/form-fields` | 55.6 |
| [OpenClosedProvider](headlessui-react-openclosedprovider.md) | `../../internal/open-closed` | 68.8 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Home](playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) | 49.0 |
| [Home](playground-react-page-examples-combobox-combobox-with-pure-tailwind-7d0de562-home.md) | 49.4 |
| [Home](playground-react-playgrounds-react-page-examples-combobox-combobox-countries-home.md) | 49.4 |
| [Home](playground-react-react-page-examples-combobox-combobox-open-on-focus-1c87aa2d-home.md) | 49.4 |
| [Home](playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md) | 50.7 |
| [Home](playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md) | 50.7 |
| [App](playground-react-playgrounds-react-page-examples-combinations-form-app.md) | 54.1 |

## How it compares

```mermaid
quadrantChart
    title Combobox
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Combobox: [0.93, 0.50] radius: 8, color: #1a7f37
    Listbox: [0.82, 0.61]
    RadioGroup · headlessui/react: [0.66, 0.75]
    Switch: [0.35, 0.90]
    Checkbox: [0.24, 0.88]
    Cascader: [0.22, 0.60]
    Mentions: [0.11, 0.44]
    AccordionRoot: [0.10, 0.57]
    ToggleGroup: [0.08, 0.47]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.20 | 1 | [Listbox](headlessui-react-listbox.md) |
| 0.25 | 1 | [RadioGroup · @headlessui/react](headlessui-react-radiogroup.md) |
| 0.34 | 1 | [Switch](headlessui-react-switch.md) |
| 0.37 | 1 | [Checkbox](headlessui-react-checkbox.md) |
| 0.38 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.41 | 1 | [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) |
| 0.41 | 1 | [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) |
| 0.42 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.42 | 1 | [SliderRoot](../mui-base-ui/base-ui-react-sliderroot.md) |
| 0.43 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |
| 0.43 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.44 | 1 | [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) |
| 0.44 | 1 | [TypedSegmented](../react-component-segmented/rc-component-segmented-typedsegmented.md) |
| 0.44 | 1 | [Disclosure](headlessui-react-disclosure.md) |
| 0.44 | 1 | [Tooltip](headlessui-react-tooltip.md) |
| 0.44 | 1 | [TypedSelect](../react-component-select/rc-component-select-typedselect.md) |
| 0.44 | 1 | [Dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) |
| 0.44 | 1 | [TabGroup](headlessui-react-tabgroup.md) |
| 0.44 | 1 | [RadioGroup · @base-ui/react](../mui-base-ui/base-ui-react-radiogroup.md) |
| 0.44 | 1 | [CollapsibleRoot](../mui-base-ui/base-ui-react-collapsibleroot.md) |
| 0.44 | 1 | [ComboboxOptions](headlessui-react-comboboxoptions.md) |
| 0.45 | 1 | [NavigationMenuRoot](../mui-base-ui/base-ui-react-navigationmenuroot.md) |
| 0.45 | 1 | [Dialog](headlessui-react-dialog.md) |
| 0.45 | 1 | [ComboboxProvider](../leboncoin-spark-web/spark-ui-components-comboboxprovider.md) |
| 0.45 | 1 | [Actions](../ant-design-x/ant-design-x-actions.md) |
| 0.45 | 1 | [Input](../react-component-select/rc-component-select-input.md) |
| 0.45 | 1 | [AccordionItem](../mui-base-ui/base-ui-react-accordionitem.md) |
| 0.45 | 1 | [Popover](headlessui-react-popover.md) |
| 0.46 | 1 | [DropdownProvider](../leboncoin-spark-web/spark-ui-components-dropdownprovider.md) |
| 0.46 | 1 | [ColorPicker](../react-component-color-picker/rc-component-color-picker-colorpicker.md) |
| 0.46 | 1 | [RadioGroupOption](headlessui-react-radiogroupoption.md) |
| 0.46 | 1 | [Menu](headlessui-react-menu.md) |
| 0.46 | 1 | [SelectProvider](../leboncoin-spark-web/spark-ui-components-selectprovider.md) |
| 0.46 | 1 | [Toggle](../mui-base-ui/base-ui-react-toggle.md) |
| 0.46 | 1 | [Slider](../radix-ui-primitives/radix-ui-react-slider-slider.md) |
| 0.47 | 1 | [Drawer](../leboncoin-spark-web/spark-ui-components-drawer.md) |
| 0.47 | 1 | [MenuCheckboxItem](../mui-base-ui/base-ui-react-menucheckboxitem.md) |
| 0.47 | 1 | [ListboxOptions](headlessui-react-listboxoptions.md) |
| 0.47 | 1 | [PopoverPanel](headlessui-react-popoverpanel.md) |
| 0.47 | 1 | [GenericTreeSelect](../react-component-tree-select/rc-component-tree-select-generictreeselect.md) |

## Where these numbers came from

- Source: `packages/@headlessui-react/src/components/combobox/combobox.tsx`
- Read on 2026-12-02
- Fingerprint `a062417eadae`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
