---
component: storybookjs/storybook#dist/_browser-chunks/WithTooltip-7X4HQR7L.js:Tooltip
name: Tooltip
repository: storybookjs/storybook
origin: installed
owner: null
ownerSource: null
version: 10.5.4
score: 54.26
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 0.5
  composition: 0.625
  dependencies: 1
  documentation: 0
  i18n: 0.5
  performance: 0.1667
  resilience: 0.64
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 17
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - input-documentation
  - loading-state-handling
  - required-input-defaults
  - simple-functions
  - small-files
  - ssr-compatibility
  - state-coverage
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-web#packages/components/src/meter/MeterLabel.tsx:Meter.Label
  - leboncoin/spark-web#packages/components/src/progress/ProgressLabel.tsx:Progress.Label
  - leboncoin/spark-web#packages/components/src/circular-meter/CircularMeterLabel.tsx:CircularMeter.Label
  - leboncoin/spark-web#packages/components/src/dialog/DialogCloseButton.tsx:Dialog.CloseButton
  - leboncoin/spark-web#packages/components/src/drawer/DrawerCloseButton.tsx:Drawer.CloseButton
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 8e8fa3fcbb3f
---

# Tooltip

[← all components](../../README.md) · 54.3 · react · storybookjs/storybook

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Tooltip
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Tooltip"]{1.000, 0.667, 0.000, 0.000, 0.167, 0.500, 1.000, 0.500, 0.640, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 3 of 6 | 50%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 50% |
| Resilience & Error Handling | 0.05 | 50% | 2 of 4 | 64% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 17 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: placement, hasChrome, children, arrowProps, tooltipRef, color, withArrows. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 55 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1500 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: placement, hasChrome, children, arrowProps, tooltipRef, color, withArrows. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing required inputs | Resilience & Error Handling | 20% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'children', 'tooltipRef', 'color', 'withArrows', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; it is published as a module consumers can import from. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 0% | Fix the 76 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Bundle size | Performance | 0% | Raw bundle is 191806 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 31628 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## What the linter found

76 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `dist/_browser-chunks/WithTooltip-7X4HQR7L.js:83` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/_browser-chunks/WithTooltip-7X4HQR7L.js:85` | `unicorn/no-new-array` | error | Do not use `new Array(singleArgument)`. |
| `dist/_browser-chunks/WithTooltip-7X4HQR7L.js:91` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/_browser-chunks/WithTooltip-7X4HQR7L.js:98` | `unicorn/no-new-array` | error | Do not use `new Array(singleArgument)`. |
| `dist/_browser-chunks/WithTooltip-7X4HQR7L.js:105` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/_browser-chunks/WithTooltip-7X4HQR7L.js:123` | `no-unused-vars` | error | Identifier 'React4' is imported but never used. |
| `dist/_browser-chunks/WithTooltip-7X4HQR7L.js:127` | `no-unused-vars` | error | Variable 'ManagerReferenceNodeContext' is declared but never used. Unused variables should start with a '_'. |
| `dist/_browser-chunks/WithTooltip-7X4HQR7L.js:127` | `no-unused-vars` | error | Variable 'ManagerReferenceNodeSetterContext' is declared but never used. Unused variables should start with a '_'. |
| `dist/_browser-chunks/WithTooltip-7X4HQR7L.js:186` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/_browser-chunks/WithTooltip-7X4HQR7L.js:188` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/_browser-chunks/WithTooltip-7X4HQR7L.js:210` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/_browser-chunks/WithTooltip-7X4HQR7L.js:248` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/_browser-chunks/WithTooltip-7X4HQR7L.js:250` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/_browser-chunks/WithTooltip-7X4HQR7L.js:401` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/_browser-chunks/WithTooltip-7X4HQR7L.js:440` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/_browser-chunks/WithTooltip-7X4HQR7L.js:444` | `no-self-assign` | error | this expression is assigned to itself |
| `dist/_browser-chunks/WithTooltip-7X4HQR7L.js:450` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/_browser-chunks/WithTooltip-7X4HQR7L.js:458` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/_browser-chunks/WithTooltip-7X4HQR7L.js:485` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/_browser-chunks/WithTooltip-7X4HQR7L.js:516` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/_browser-chunks/WithTooltip-7X4HQR7L.js:573` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/_browser-chunks/WithTooltip-7X4HQR7L.js:575` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/_browser-chunks/WithTooltip-7X4HQR7L.js:610` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/_browser-chunks/WithTooltip-7X4HQR7L.js:702` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/_browser-chunks/WithTooltip-7X4HQR7L.js:726` | `no-unused-expressions` | error | Expected expression to be used |

51 more, by rule: `no-unused-expressions` ×45, `no-unused-vars` ×5, `unicorn/no-new-array` ×1.

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
Wrapper      text from computed
├─ Arrow     when hasChrome is true and withArrows is true
└─ children  text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Arrow | — | _not audited_ |
| [Wrapper](../tusen-ai-naive-ui/naive-ui-wrapper.md) | — | 62.2 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Tooltip
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Tooltip: [0.93, 0.50] radius: 8, color: #1a7f37
    Meter.Label +1 tied: [0.82, 0.79]
    CircularMeter.Label: [0.69, 0.79]
    Dialog.CloseButton +1 tied: [0.61, 0.90]
    Dropdown.Popover: [0.58, 0.87]
    Slider.Thumb: [0.40, 0.84]
    EdgeText: [0.33, 0.54]
    DndContext: [0.19, 0.52]
    AlertDialogProvider: [0.08, 0.85]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 2 | [Meter.Label](../leboncoin-spark-web/spark-ui-components-meter-label.md), [Progress.Label](../leboncoin-spark-web/spark-ui-components-progress-label.md) |
| 0.20 | 1 | [CircularMeter.Label](../leboncoin-spark-web/spark-ui-components-circularmeter-label.md) |
| 0.20 | 2 | [Dialog.CloseButton](../leboncoin-spark-web/spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](../leboncoin-spark-web/spark-ui-components-drawer-closebutton.md) |
| 0.20 | 1 | [Dropdown.Popover](../leboncoin-spark-web/spark-ui-components-dropdown-popover.md) |
| 0.21 | 1 | [Slider.Thumb](../leboncoin-spark-web/spark-ui-components-slider-thumb.md) |
| 0.21 | 1 | [EdgeText](../xyflow-xyflow/xyflow-react-edgetext.md) |
| 0.22 | 1 | [DndContext](../clauderic-dnd-kit/dnd-kit-core-dndcontext.md) |
| 0.22 | 1 | [AlertDialogProvider](../leboncoin-spark-web/spark-ui-components-alertdialogprovider.md) |
| 0.23 | 2 | [Stepper.DecrementButton](../leboncoin-spark-web/spark-ui-components-stepper-decrementbutton.md), [Stepper.IncrementButton](../leboncoin-spark-web/spark-ui-components-stepper-incrementbutton.md) |
| 0.25 | 1 | [InputIcon](../leboncoin-spark-web/spark-ui-components-inputicon.md) |
| 0.25 | 1 | [DragOverlay](../clauderic-dnd-kit/dnd-kit-core-dragoverlay.md) |
| 0.25 | 3 | [Combobox.Portal](../leboncoin-spark-web/spark-ui-components-combobox-portal.md), [Dropdown.Portal](../leboncoin-spark-web/spark-ui-components-dropdown-portal.md), [Popover.Portal](../leboncoin-spark-web/spark-ui-components-popover-portal.md) |
| 0.25 | 2 | [CircularMeter.Value](../leboncoin-spark-web/spark-ui-components-circularmeter-value.md), [Progress.Value](../leboncoin-spark-web/spark-ui-components-progress-value.md) |
| 0.26 | 1 | [ManagerProvider](storybook-managerprovider.md) |
| 0.26 | 1 | [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) |
| 0.26 | 1 | [PressResponder](../adobe-react-spectrum/react-aria-interactions-pressresponder.md) |
| 0.26 | 1 | [NzListItemExtra](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemextra.md) |
| 0.26 | 1 | [FocusableProvider](../adobe-react-spectrum/react-aria-interactions-focusableprovider.md) |
| 0.26 | 1 | [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) |
| 0.26 | 1 | [Composite](../floating-ui-floating-ui/floating-ui-react-composite.md) |
| 0.27 | 2 | [FormField.Label](../leboncoin-spark-web/spark-ui-components-formfield-label.md), [Slider.Label](../leboncoin-spark-web/spark-ui-components-slider-label.md) |
| 0.27 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.27 | 1 | [FileUpload.Trigger](../leboncoin-spark-web/spark-ui-components-fileupload-trigger.md) |
| 0.27 | 1 | [MainTreeProvider](../tailwindlabs-headlessui/headlessui-react-maintreeprovider.md) |
| 0.27 | 1 | [Meter.Value](../leboncoin-spark-web/spark-ui-components-meter-value.md) |
| 0.27 | 3 | [IdProvider](../tailwindlabs-headlessui/headlessui-react-idprovider.md), [PopoverProvider](../leboncoin-spark-web/spark-ui-components-popoverprovider.md), [PrimitiveNode](../rhodist-pilot-primitives/repo-ssr-testing-primitivenode.md) |
| 0.27 | 3 | [Combobox.Group](../leboncoin-spark-web/spark-ui-components-combobox-group.md), [Dropdown.Group](../leboncoin-spark-web/spark-ui-components-dropdown-group.md), [Select.Group](../leboncoin-spark-web/spark-ui-components-select-group.md) |
| 0.27 | 1 | [Menu.Submenu](../leboncoin-spark-web/spark-ui-components-menu-submenu.md) |
| 0.27 | 1 | [Announce](../radix-ui-primitives/radix-ui-react-announce-announce.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `dist/_browser-chunks/WithTooltip-7X4HQR7L.js`
- Read on 2026-12-02
- Fingerprint `8e8fa3fcbb3f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
