---
component: leboncoin/spark-web#packages/components/src/dropdown/DropdownTrigger.tsx:Dropdown.Trigger
name: Dropdown.Trigger
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 81.15
dimensions:
  accessibility: 1
  api-design: 0.8333
  code-quality: 0.9474
  composition: 1
  dependencies: 0.6354
  documentation: 0.5625
  i18n: 1
  performance: 0.5876
  resilience: 0
  security: 1
  testing: 0.7692
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - peer-dependency-correctness
  - small-bundle
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/select/SelectTrigger.tsx:Select.Trigger
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxTrigger.tsx:Combobox.Trigger
  - acme/design-system#feature-react-composition/src/Field/Field.tsx:Field
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxEmpty.tsx:Combobox.Empty
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxLabel.tsx:Combobox.Label
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: a51b95c16802
---

# Dropdown.Trigger

[← all components](../../README.md) · 81.2 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Dropdown.Trigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Dropdown.Trigger"]{1.000, 1.000, 0.833, 0.563, 0.769, 0.588, 0.947, 0.635, 1.000, 0.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 59%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: aria-label, children, className, ref. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Bundle size | Performance | 60% | The component's built code stays within the organization's budget for its category. | Raw bundle is 55349 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

9 elements, nested 5 deep: 1 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
├─ VisuallyHidden                when ariaLabel is true
│  └─ label                      text from prop
└─ WrapperComponent
   └─ button
      ├─ span                    text from prop
      │  └─ children             text from prop  ·  slot: default
      └─ Icon
         └─ ArrowHorizontalDown
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [ArrowHorizontalDown](spark-ui-icons-arrowhorizontaldown.md) | `@spark-ui/icons/ArrowHorizontalDown` | 61.9 |
| [Fragment](../sveltejs-svelte/svelte-fragment.md) | `react` | 55.4 |
| [Icon](spark-ui-components-icon.md) | `../icon` | 79.0 |
| [VisuallyHidden](spark-ui-components-visuallyhidden.md) | `../visually-hidden` | 64.7 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [DropdownField](spark-dropdownfield.md) | 50.0 |
| [DropdownMultipleField](spark-dropdownmultiplefield.md) | 50.0 |
| [A11yDropdown](spark-a11ydropdown.md) | 56.6 |
| [DropdownWithinDialog](spark-dropdownwithindialog.md) | 63.1 |
| [DropdownWithAdjacentButtons](spark-dropdownwithadjacentbuttons.md) | 63.8 |

## How it compares

```mermaid
quadrantChart
    title Dropdown.Trigger
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Dropdown.Trigger: [0.93, 0.50] radius: 8, color: #1a7f37
    Select.Trigger: [0.82, 0.36]
    Combobox.Trigger: [0.47, 0.10]
    Field: [0.23, 0.17]
    Combobox.Empty: [0.16, 0.35]
    Combobox.Label +1 tied: [0.12, 0.34]
    Combobox.Item +1 tied: [0.10, 0.31]
    Drawer.Body: [0.09, 0.38]
    Combobox.Group +2 tied: [0.08, 0.36]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.21 | 1 | [Select.Trigger](spark-ui-components-select-trigger.md) |
| 0.26 | 1 | [Combobox.Trigger](spark-ui-components-combobox-trigger.md) |
| 0.30 | 1 | [Field](../acme-design-system/fixture-feature-react-composition-field.md) |
| 0.31 | 1 | [Combobox.Empty](spark-ui-components-combobox-empty.md) |
| 0.31 | 2 | [Combobox.Label](spark-ui-components-combobox-label.md), [Dropdown.Label](spark-ui-components-dropdown-label.md) |
| 0.32 | 2 | [Combobox.Item](spark-ui-components-combobox-item.md), [Dropdown.Item](spark-ui-components-dropdown-item.md) |
| 0.32 | 1 | [Drawer.Body](spark-ui-components-drawer-body.md) |
| 0.32 | 3 | [Combobox.Group](spark-ui-components-combobox-group.md), [Dropdown.Group](spark-ui-components-dropdown-group.md), [Select.Group](spark-ui-components-select-group.md) |
| 0.32 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.32 | 1 | [FileUpload.PreviewImage](spark-ui-components-fileupload-previewimage.md) |
| 0.32 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |
| 0.33 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.33 | 1 | [Combobox.ItemText](spark-ui-components-combobox-itemtext.md) |
| 0.33 | 2 | [AlertDialog.Body](spark-ui-components-alertdialog-body.md), [Dialog.Body](spark-ui-components-dialog-body.md) |
| 0.33 | 1 | [FileUpload.Trigger](spark-ui-components-fileupload-trigger.md) |
| 0.33 | 2 | [FormField.Label](spark-ui-components-formfield-label.md), [Slider.Label](spark-ui-components-slider-label.md) |
| 0.34 | 1 | [Menu.LinkItem](spark-ui-components-menu-linkitem.md) |
| 0.35 | 1 | [Switch](../tailwindlabs-headlessui/playground-vue-switch.md) |
| 0.35 | 1 | [Dropdown.ItemText](spark-ui-components-dropdown-itemtext.md) |
| 0.35 | 1 | [Example](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-both-apis-example.md) |
| 0.35 | 1 | [LogLoader](../tusen-ai-naive-ui/naive-ui-logloader.md) |
| 0.35 | 1 | [Table.Grid](spark-ui-components-table-grid.md) |
| 0.35 | 1 | [PropCopy](../huntabyte-bits-ui/docs-propcopy.md) |
| 0.35 | 2 | [Combobox.ItemIndicator](spark-ui-components-combobox-itemindicator.md), [Dropdown.ItemIndicator](spark-ui-components-dropdown-itemindicator.md) |
| 0.35 | 1 | [Tabs.List](spark-ui-components-tabs-list.md) |
| 0.36 | 1 | [RefOptionList](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) |
| 0.36 | 1 | [Badge.Ribbon](../ant-design-ant-design/antd-badge-ribbon.md) |
| 0.36 | 2 | [InputGroup.LeadingAddon](spark-ui-components-inputgroup-leadingaddon.md), [InputGroup.TrailingAddon](spark-ui-components-inputgroup-trailingaddon.md) |
| 0.36 | 1 | [Dropdown.Value](spark-ui-components-dropdown-value.md) |
| 0.36 | 1 | [AccessibleIcon](../radix-ui-primitives/radix-ui-react-accessible-icon-accessibleicon.md) |
| 0.36 | 1 | [Icon](spark-ui-components-icon.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/dropdown/DropdownTrigger.tsx`
- Read on 2026-12-02
- Fingerprint `a51b95c16802`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
