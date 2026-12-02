---
component: leboncoin/spark-web#packages/components/src/dropdown/DropdownPopover.tsx:Dropdown.Popover
name: Dropdown.Popover
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 78.15
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 0.9626
  composition: 1
  dependencies: 0.6354
  documentation: 0.5625
  i18n: 1
  performance: 0.3632
  resilience: 0.6667
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - input-documentation
  - peer-dependency-correctness
  - required-input-defaults
  - small-bundle
  - small-dependency-tree
  - tree-shakability
  - typed-inputs
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/circular-meter/CircularMeterLabel.tsx:CircularMeter.Label
  - leboncoin/spark-web#packages/components/src/dialog/DialogCloseButton.tsx:Dialog.CloseButton
  - leboncoin/spark-web#packages/components/src/drawer/DrawerCloseButton.tsx:Drawer.CloseButton
  - leboncoin/spark-web#packages/components/src/slider/SliderThumb.tsx:Slider.Thumb
  - leboncoin/spark-web#packages/components/src/meter/MeterLabel.tsx:Meter.Label
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 7d4297d1890b
---

# Dropdown.Popover

[← all components](../../README.md) · 78.2 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Dropdown.Popover
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Dropdown.Popover"]{1.000, 0.667, 0.563, 0.700, 0.363, 0.963, 0.635, 1.000, 0.667, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 36%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 96% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 67% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, matchTriggerWidth, sideOffset, className, elevation, ref. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'children', 'className', 'ref', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 53088 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: children, matchTriggerWidth, sideOffset, className, elevation, ref. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/components/src/dropdown/DropdownPopover.tsx:23` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'ctx' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
SparkPopover.Content  text from prop
└─ children           text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| SparkPopover.Content | `../popover` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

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
    title Dropdown.Popover
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Dropdown.Popover: [0.93, 0.50] radius: 8, color: #1a7f37
    CircularMeter.Label: [0.82, 0.43]
    Dialog.CloseButton +1 tied: [0.68, 0.59]
    Slider.Thumb: [0.64, 0.51]
    Meter.Label +1 tied: [0.62, 0.43]
    Stepper.DecrementButton +1 tied: [0.28, 0.52]
    AlertDialogProvider: [0.24, 0.53]
    DrawerViewport: [0.12, 0.10]
    InputIcon: [0.08, 0.44]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.09 | 1 | [CircularMeter.Label](spark-ui-components-circularmeter-label.md) |
| 0.11 | 2 | [Dialog.CloseButton](spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](spark-ui-components-drawer-closebutton.md) |
| 0.11 | 1 | [Slider.Thumb](spark-ui-components-slider-thumb.md) |
| 0.11 | 2 | [Meter.Label](spark-ui-components-meter-label.md), [Progress.Label](spark-ui-components-progress-label.md) |
| 0.15 | 2 | [Stepper.DecrementButton](spark-ui-components-stepper-decrementbutton.md), [Stepper.IncrementButton](spark-ui-components-stepper-incrementbutton.md) |
| 0.16 | 1 | [AlertDialogProvider](spark-ui-components-alertdialogprovider.md) |
| 0.17 | 1 | [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) |
| 0.17 | 1 | [InputIcon](spark-ui-components-inputicon.md) |
| 0.18 | 2 | [CircularMeter.Value](spark-ui-components-circularmeter-value.md), [Progress.Value](spark-ui-components-progress-value.md) |
| 0.18 | 1 | [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) |
| 0.19 | 1 | [FileUpload.Trigger](spark-ui-components-fileupload-trigger.md) |
| 0.20 | 3 | [Combobox.Portal](spark-ui-components-combobox-portal.md), [Dropdown.Portal](spark-ui-components-dropdown-portal.md), [Popover.Portal](spark-ui-components-popover-portal.md) |
| 0.20 | 3 | [Combobox.Group](spark-ui-components-combobox-group.md), [Dropdown.Group](spark-ui-components-dropdown-group.md), [Select.Group](spark-ui-components-select-group.md) |
| 0.20 | 1 | [Tooltip](../storybookjs-storybook/storybook-tooltip.md) |
| 0.20 | 1 | [PressResponder](../adobe-react-spectrum/react-aria-interactions-pressresponder.md) |
| 0.20 | 1 | [FocusableProvider](../adobe-react-spectrum/react-aria-interactions-focusableprovider.md) |
| 0.21 | 1 | [NavigationMenuViewport](../mui-base-ui/base-ui-react-navigationmenuviewport.md) |
| 0.21 | 3 | [Slider.Control](spark-ui-components-slider-control.md), [Slider.Indicator](spark-ui-components-slider-indicator.md), [Slider.Track](spark-ui-components-slider-track.md) |
| 0.21 | 1 | [ComboboxList](../mui-base-ui/base-ui-react-comboboxlist.md) |
| 0.21 | 1 | [Combobox.Popover](spark-ui-components-combobox-popover.md) |
| 0.21 | 2 | [FormField.Label](spark-ui-components-formfield-label.md), [Slider.Label](spark-ui-components-slider-label.md) |
| 0.21 | 1 | [Meter.Value](spark-ui-components-meter-value.md) |
| 0.21 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.22 | 1 | [Menu.Submenu](spark-ui-components-menu-submenu.md) |
| 0.22 | 3 | [IdProvider](../tailwindlabs-headlessui/headlessui-react-idprovider.md), [PopoverProvider](spark-ui-components-popoverprovider.md), [PrimitiveNode](../rhodist-pilot-primitives/repo-ssr-testing-primitivenode.md) |
| 0.22 | 1 | [MainTreeProvider](../tailwindlabs-headlessui/headlessui-react-maintreeprovider.md) |
| 0.22 | 1 | [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/dropdown/DropdownPopover.tsx`
- Read on 2026-12-02
- Fingerprint `7d4297d1890b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
