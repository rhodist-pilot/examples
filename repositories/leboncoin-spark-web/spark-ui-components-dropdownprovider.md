---
component: leboncoin/spark-web#packages/components/src/dropdown/DropdownContext.tsx:DropdownProvider
name: DropdownProvider
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 75.48
dimensions:
  accessibility: null
  api-design: 0.5571
  code-quality: 0.8725
  composition: 0.625
  dependencies: 0.6354
  documentation: 0.5625
  i18n: 1
  performance: 0.5693
  resilience: 0.6667
  security: 1
  testing: 0.7692
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - input-documentation
  - peer-dependency-correctness
  - required-input-defaults
  - small-bundle
  - small-dependency-tree
  - style-overrides
  - tree-shakability
  - typed-inputs
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxContext.tsx:ComboboxProvider
  - leboncoin/spark-web#packages/components/src/select/SelectContext.tsx:SelectProvider
  - mui/base-ui#navigation-menu/root/NavigationMenuRoot.mjs:NavigationMenuRoot
  - react-component/dropdown#es/Dropdown.js:Dropdown
  - mui/base-ui#accordion/root/AccordionRoot.mjs:AccordionRoot
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: f2ea9f5ed0ef
---

# DropdownProvider

[← all components](../../README.md) · 75.5 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title DropdownProvider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["DropdownProvider"]{1.000, 0.557, 0.563, 0.769, 0.569, 0.873, 0.635, 1.000, 0.667, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 56%, below threshold |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 57%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 87% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 67% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, defaultValue, value, onValueChange, open, onOpenChange, defaultOpen, multiple, disabled, readOnly, state. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'children', 'defaultValue', 'value', 'onValueChange', 'open', 'onOpenChange', 'defaultOpen', 'state', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: children, defaultValue, value, onValueChange, open, onOpenChange, defaultOpen, multiple, disabled, readOnly, state. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Bundle size | Performance | 53% | The component's built code stays within the organization's budget for its category. | Raw bundle is 59476 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/components/src/dropdown/DropdownContext.tsx:162` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'itemsMap' |
| `packages/components/src/dropdown/DropdownContext.tsx:175` | `react/set-state-in-effect` | error | Calling setState synchronously within an effect can trigger cascading renders |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
DropdownContext
└─ WrapperComponent  text from prop
   └─ children       text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| DropdownContext | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Dropdown](spark-ui-components-dropdown.md) | 70.5 |

## How it compares

```mermaid
quadrantChart
    title DropdownProvider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DropdownProvider: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxProvider: [0.82, 0.41]
    SelectProvider: [0.55, 0.53]
    NavigationMenuRoot: [0.12, 0.19]
    Dropdown: [0.11, 0.29]
    AccordionRoot: [0.10, 0.21]
    ToggleGroup: [0.10, 0.10]
    MenuRadioGroupPlain: [0.09, 0.23]
    CheckboxGroup: [0.08, 0.23]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.07 | 1 | [ComboboxProvider](spark-ui-components-comboboxprovider.md) |
| 0.15 | 1 | [SelectProvider](spark-ui-components-selectprovider.md) |
| 0.29 | 1 | [NavigationMenuRoot](../mui-base-ui/base-ui-react-navigationmenuroot.md) |
| 0.29 | 1 | [Dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) |
| 0.30 | 1 | [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) |
| 0.30 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.30 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |
| 0.30 | 1 | [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) |
| 0.30 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.31 | 1 | [CollapsibleRoot](../mui-base-ui/base-ui-react-collapsibleroot.md) |
| 0.33 | 1 | [RadioGroup](../mui-base-ui/base-ui-react-radiogroup.md) |
| 0.33 | 1 | [AccordionItem](../mui-base-ui/base-ui-react-accordionitem.md) |
| 0.33 | 1 | [SliderRoot](../mui-base-ui/base-ui-react-sliderroot.md) |
| 0.33 | 2 | [ComboboxItemProvider](spark-ui-components-comboboxitemprovider.md), [DropdownItemProvider](spark-ui-components-dropdownitemprovider.md) |
| 0.34 | 2 | [CloseProvider](../tailwindlabs-headlessui/headlessui-react-closeprovider.md), [DisabledProvider](../tailwindlabs-headlessui/headlessui-react-disabledprovider.md) |
| 0.36 | 1 | [InputField](spark-inputfield.md) |
| 0.36 | 1 | [Filler](../react-component-virtual-list/rc-component-virtual-list-filler.md) |
| 0.36 | 1 | [FieldControl](../mui-base-ui/base-ui-react-fieldcontrol.md) |
| 0.36 | 2 | [Head · next](../vercel-next-js/next-head.md), [Head · next](../vercel-next-js/next-head.md) |
| 0.36 | 2 | [OpenClosedProvider](../tailwindlabs-headlessui/headlessui-react-openclosedprovider.md), [ResetOpenClosedProvider](../tailwindlabs-headlessui/headlessui-react-resetopenclosedprovider.md) |
| 0.36 | 3 | [IdProvider](../tailwindlabs-headlessui/headlessui-react-idprovider.md), [PopoverProvider](spark-ui-components-popoverprovider.md), [PrimitiveNode](../rhodist-pilot-primitives/repo-ssr-testing-primitivenode.md) |
| 0.36 | 1 | [MainTreeProvider](../tailwindlabs-headlessui/headlessui-react-maintreeprovider.md) |
| 0.37 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.37 | 8 | [Combobox.LeadingIcon](spark-ui-components-combobox-leadingicon.md), [ComboboxGroupProvider](spark-ui-components-comboboxgroupprovider.md), [Dropdown.LeadingIcon](spark-ui-components-dropdown-leadingicon.md), [DropdownGroupProvider](spark-ui-components-dropdowngroupprovider.md), [Select.LeadingIcon](spark-ui-components-select-leadingicon.md), [SelectGroupProvider](spark-ui-components-selectgroupprovider.md) and 2 more |
| 0.37 | 1 | [MenuCheckboxItem](../mui-base-ui/base-ui-react-menucheckboxitem.md) |
| 0.37 | 2 | [Document · next](../vercel-next-js/next-document.md), [Document · next](../vercel-next-js/next-document.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/dropdown/DropdownContext.tsx`
- Read on 2026-12-02
- Fingerprint `f2ea9f5ed0ef`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
