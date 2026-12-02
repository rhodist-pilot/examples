---
component: leboncoin/spark-web#packages/components/src/dialog/DialogCloseButton.tsx:Dialog.CloseButton
name: Dialog.CloseButton
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 81.73
dimensions:
  accessibility: 1
  api-design: 0.6667
  code-quality: 0.9474
  composition: 1
  dependencies: 0.6354
  documentation: 0.5625
  i18n: 1
  performance: 0.5615
  resilience: 0.75
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - input-documentation
  - peer-dependency-correctness
  - required-input-defaults
  - small-bundle
  - small-dependency-tree
  - tree-shakability
  - typed-inputs
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/drawer/DrawerCloseButton.tsx:Drawer.CloseButton
  - leboncoin/spark-web#packages/components/src/slider/SliderThumb.tsx:Slider.Thumb
  - leboncoin/spark-web#packages/components/src/circular-meter/CircularMeterLabel.tsx:CircularMeter.Label
  - leboncoin/spark-web#packages/components/src/dropdown/DropdownPopover.tsx:Dropdown.Popover
  - leboncoin/spark-web#packages/components/src/meter/MeterLabel.tsx:Meter.Label
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: ff7f4ad33051
---

# Dialog.CloseButton

[← all components](../../README.md) · 81.7 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Dialog.CloseButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Dialog.CloseButton"]{1.000, 1.000, 0.667, 0.563, 0.700, 0.561, 0.947, 0.635, 1.000, 0.750, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 56%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 75% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: aria-label, className, size, intent, design, children, ref. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: aria-label, className, size, intent, design, children, ref. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Missing required inputs | Resilience & Error Handling | 25% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'aria-label', 'className', 'ref', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Bundle size | Performance | 50% | The component's built code stays within the organization's budget for its category. | Raw bundle is 30618 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 4 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
Close
└─ IconButton      aria-label="(dynamic)"
   └─ Icon         text from prop
      └─ children  text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Close | `./DialogClose` | _not audited_ |
| [Icon](spark-ui-components-icon.md) | `../icon` | 79.0 |
| [IconButton](spark-ui-components-iconbutton.md) | `../icon-button` | 72.2 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [A11yDialog](spark-a11ydialog.md) | 55.0 |
| [DialogForm](spark-dialogform.md) | 62.7 |
| [ComboboxWithinDialog](spark-comboboxwithindialog.md) | 63.1 |
| [DropdownWithinDialog](spark-dropdownwithindialog.md) | 63.1 |

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [Drawer.CloseButton](spark-ui-components-drawer-closebutton.md) | identical |

## How it compares

```mermaid
quadrantChart
    title Dialog.CloseButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Dialog.CloseButton +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    Slider.Thumb: [0.82, 0.43]
    CircularMeter.Label: [0.70, 0.37]
    Dropdown.Popover: [0.68, 0.43]
    Meter.Label +1 tied: [0.52, 0.37]
    DrawerViewport: [0.24, 0.10]
    AlertDialogProvider: [0.20, 0.45]
    Stepper.DecrementButton +1 tied: [0.19, 0.45]
    InputIcon: [0.08, 0.38]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [Drawer.CloseButton](spark-ui-components-drawer-closebutton.md) |
| 0.09 | 1 | [Slider.Thumb](spark-ui-components-slider-thumb.md) |
| 0.10 | 1 | [CircularMeter.Label](spark-ui-components-circularmeter-label.md) |
| 0.11 | 1 | [Dropdown.Popover](spark-ui-components-dropdown-popover.md) |
| 0.13 | 2 | [Meter.Label](spark-ui-components-meter-label.md), [Progress.Label](spark-ui-components-progress-label.md) |
| 0.16 | 1 | [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) |
| 0.17 | 1 | [AlertDialogProvider](spark-ui-components-alertdialogprovider.md) |
| 0.17 | 2 | [Stepper.DecrementButton](spark-ui-components-stepper-decrementbutton.md), [Stepper.IncrementButton](spark-ui-components-stepper-incrementbutton.md) |
| 0.18 | 1 | [InputIcon](spark-ui-components-inputicon.md) |
| 0.19 | 1 | [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) |
| 0.19 | 2 | [CircularMeter.Value](spark-ui-components-circularmeter-value.md), [Progress.Value](spark-ui-components-progress-value.md) |
| 0.20 | 1 | [Tooltip](../storybookjs-storybook/storybook-tooltip.md) |
| 0.20 | 3 | [Combobox.Group](spark-ui-components-combobox-group.md), [Dropdown.Group](spark-ui-components-dropdown-group.md), [Select.Group](spark-ui-components-select-group.md) |
| 0.21 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.21 | 2 | [FormField.Label](spark-ui-components-formfield-label.md), [Slider.Label](spark-ui-components-slider-label.md) |
| 0.21 | 1 | [FileUpload.Trigger](spark-ui-components-fileupload-trigger.md) |
| 0.21 | 3 | [Combobox.Portal](spark-ui-components-combobox-portal.md), [Dropdown.Portal](spark-ui-components-dropdown-portal.md), [Popover.Portal](spark-ui-components-popover-portal.md) |
| 0.21 | 1 | [PressResponder](../adobe-react-spectrum/react-aria-interactions-pressresponder.md) |
| 0.22 | 1 | [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) |
| 0.22 | 1 | [FocusableProvider](../adobe-react-spectrum/react-aria-interactions-focusableprovider.md) |
| 0.22 | 1 | [NavigationMenuViewport](../mui-base-ui/base-ui-react-navigationmenuviewport.md) |
| 0.22 | 1 | [Menu.Submenu](spark-ui-components-menu-submenu.md) |
| 0.22 | 1 | [ComboboxList](../mui-base-ui/base-ui-react-comboboxlist.md) |
| 0.22 | 1 | [MenuSubTrigger](../huntabyte-bits-ui/bits-ui-menusubtrigger.md) |
| 0.22 | 1 | [ContextMenuTrigger](../huntabyte-bits-ui/bits-ui-contextmenutrigger.md) |
| 0.23 | 3 | [Slider.Control](spark-ui-components-slider-control.md), [Slider.Indicator](spark-ui-components-slider-indicator.md), [Slider.Track](spark-ui-components-slider-track.md) |
| 0.23 | 1 | [Meter.Value](spark-ui-components-meter-value.md) |
| 0.23 | 3 | [IdProvider](../tailwindlabs-headlessui/headlessui-react-idprovider.md), [PopoverProvider](spark-ui-components-popoverprovider.md), [PrimitiveNode](../rhodist-pilot-primitives/repo-ssr-testing-primitivenode.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/dialog/DialogCloseButton.tsx`
- Read on 2026-12-02
- Fingerprint `ff7f4ad33051`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
