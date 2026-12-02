---
component: leboncoin/spark-web#packages/components/src/stepper/Stepper.tsx:Stepper
name: Stepper
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 83.26
dimensions:
  accessibility: 1
  api-design: 0.6667
  code-quality: 0.8421
  composition: 1
  dependencies: 0.6354
  documentation: 0.5625
  i18n: 1
  performance: 0.697
  resilience: 0.6667
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - input-documentation
  - no-debug-output
  - peer-dependency-correctness
  - required-input-defaults
  - small-dependency-tree
  - tree-shakability
  - typed-inputs
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/combobox/Combobox.tsx:Combobox
  - leboncoin/spark-web#packages/components/src/dropdown/Dropdown.tsx:Dropdown
  - leboncoin/spark-web#packages/components/src/dialog/DialogCloseButton.tsx:Dialog.CloseButton
  - leboncoin/spark-web#packages/components/src/drawer/DrawerCloseButton.tsx:Drawer.CloseButton
  - leboncoin/spark-web#packages/components/src/avatar/Avatar.tsx:Avatar
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: faaeb9d0ec1a
---

# Stepper

[← all components](../../README.md) · 83.3 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Stepper
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Stepper"]{1.000, 1.000, 0.667, 0.563, 0.831, 0.697, 0.842, 0.635, 1.000, 0.667, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 6 of 8 | 84% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 67% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, formatOptions, minValue, maxValue, ref, onValueChange, locale, name. |
| Debug leftovers | Code Quality | 0% | The component ships no debugging output. | Remove the 2 debug artifact(s). They pollute the console, risk leaking information, and signal unfinished work. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'children', 'formatOptions', 'minValue', 'maxValue', 'ref', 'onValueChange', 'name', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: children, formatOptions, minValue, maxValue, ref, onValueChange, locale, name. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 4 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
StepperContext
└─ NumberField.Root  aria-describedby="(dynamic)"
   └─ div            text from prop
      └─ children    text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| NumberField.Root | `@base-ui/react/number-field` | _not audited_ |
| StepperContext | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Stepper
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Stepper: [0.93, 0.50] radius: 8, color: #1a7f37
    Combobox +1 tied: [0.82, 0.10]
    Dialog.CloseButton +1 tied: [0.50, 0.45]
    Avatar: [0.47, 0.38]
    Menu: [0.41, 0.55]
    Carousel: [0.16, 0.22]
    Slider.Thumb: [0.13, 0.35]
    Meter.Label +1 tied: [0.12, 0.25]
    CircularMeter.Label: [0.08, 0.25]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.31 | 2 | [Combobox](spark-ui-components-combobox.md), [Dropdown](spark-ui-components-dropdown.md) |
| 0.32 | 2 | [Dialog.CloseButton](spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](spark-ui-components-drawer-closebutton.md) |
| 0.32 | 1 | [Avatar](spark-ui-components-avatar.md) |
| 0.32 | 1 | [Menu](spark-ui-components-menu.md) |
| 0.33 | 1 | [Carousel](spark-ui-components-carousel.md) |
| 0.33 | 1 | [Slider.Thumb](spark-ui-components-slider-thumb.md) |
| 0.34 | 2 | [Meter.Label](spark-ui-components-meter-label.md), [Progress.Label](spark-ui-components-progress-label.md) |
| 0.34 | 1 | [CircularMeter.Label](spark-ui-components-circularmeter-label.md) |
| 0.34 | 1 | [Popover](spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.34 | 1 | [Select](spark-ui-components-select.md) |
| 0.34 | 1 | [Dropdown.Popover](spark-ui-components-dropdown-popover.md) |
| 0.35 | 1 | [TableRootWrapper](spark-ui-components-tablerootwrapper.md) |
| 0.36 | 1 | [AlertDialogProvider](spark-ui-components-alertdialogprovider.md) |
| 0.36 | 1 | [Pagination](spark-ui-components-pagination.md) |
| 0.36 | 1 | [Tooltip](../storybookjs-storybook/storybook-tooltip.md) |
| 0.36 | 1 | [CircularMeter](spark-ui-components-circularmeter.md) |
| 0.36 | 1 | [InputGroup](spark-ui-components-inputgroup.md) |
| 0.36 | 2 | [Stepper.DecrementButton](spark-ui-components-stepper-decrementbutton.md), [Stepper.IncrementButton](spark-ui-components-stepper-incrementbutton.md) |
| 0.37 | 1 | [Switch](spark-ui-components-switch.md) |
| 0.37 | 1 | [Meter](spark-ui-components-meter.md) |
| 0.37 | 1 | [ToastProvider](spark-ui-components-toastprovider.md) |
| 0.37 | 1 | [NzLayout](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlayout.md) |
| 0.37 | 1 | [Button](../huntabyte-bits-ui/bits-ui-button.md) |
| 0.37 | 1 | [Card](spark-ui-components-card.md) |
| 0.37 | 1 | [Layout](../ant-design-ant-design/antd-layout.md) |
| 0.37 | 1 | [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) |
| 0.37 | 1 | [InputIcon](spark-ui-components-inputicon.md) |
| 0.37 | 2 | [FormField.Label](spark-ui-components-formfield-label.md), [Slider.Label](spark-ui-components-slider-label.md) |
| 0.37 | 1 | [NzSpaceCompact](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzspacecompact.md) |
| 0.38 | 1 | [Tabs](spark-ui-components-tabs.md) |
| 0.38 | 2 | [CircularMeter.Value](spark-ui-components-circularmeter-value.md), [Progress.Value](spark-ui-components-progress-value.md) |
| 0.38 | 1 | [OneTimePasswordField](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfield.md) |
| 0.38 | 1 | [NzGraphEdge](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzgraphedge.md) |
| 0.38 | 1 | [Combobox.Portal](spark-ui-components-combobox-portal.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/stepper/Stepper.tsx`
- Read on 2026-12-02
- Fingerprint `faaeb9d0ec1a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
