---
component: mui/base-ui#drawer/viewport/DrawerViewport.mjs:DrawerViewport
name: DrawerViewport
repository: mui/base-ui
origin: installed
owner: MUI Team
ownerSource: manifest
version: 1.9.0
score: 62.77
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 0.5195
  composition: 1
  dependencies: 1
  documentation: 0.4286
  i18n: 1
  performance: 0.8572
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - edge-case-coverage
  - import-hygiene
  - input-documentation
  - required-input-defaults
  - simple-functions
  - small-files
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - ant-design/x#es/attachments/SilentUploader.js:SilentUploader
  - leboncoin/spark-web#packages/components/src/input/InputIcon.tsx:InputIcon
  - leboncoin/spark-web#packages/components/src/circular-meter/CircularMeterValue.tsx:CircularMeter.Value
  - leboncoin/spark-web#packages/components/src/progress/ProgressValue.tsx:Progress.Value
  - mui/base-ui#combobox/list/ComboboxList.mjs:ComboboxList
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: cb1998353062
---

# DrawerViewport

[← all components](../../README.md) · 62.8 · react · mui/base-ui

**Author:** `MUI Team` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title DrawerViewport
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["DrawerViewport"]{1.000, 0.600, 0.429, 0.000, 0.857, 0.519, 1.000, 1.000, 0.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 3 of 6 | 43%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 86% |
| Code Quality | 0.08 | 70% | 3 of 6 | 52%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: render, className, style, children. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'render', 'className', 'style', 'children', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 180 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: render, className, style, children. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| File size | Code Quality | 12% | The component is small enough to read in one sitting. | The component is 830 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 8 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 91362 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 38% | Gzipped bundle is 11507 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
DialogViewport
└─ DrawerViewportContext.Provider  text from prop
   └─ children                     text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [DialogViewport](base-ui-react-dialogviewport.md) | `../../dialog/viewport/DialogViewport.mjs` | 65.7 |
| DrawerViewportContext.Provider | `./DrawerViewportContext.mjs` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title DrawerViewport
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DrawerViewport: [0.93, 0.50] radius: 8, color: #1a7f37
    SilentUploader: [0.82, 0.45]
    InputIcon: [0.59, 0.83]
    CircularMeter.Value +1 tied: [0.52, 0.74]
    ComboboxList: [0.22, 0.52]
    NavigationMenuViewport: [0.20, 0.54]
    CircularMeter.Label: [0.16, 0.81]
    Slider.Thumb: [0.11, 0.90]
    ComboboxPopup: [0.08, 0.40]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.09 | 1 | [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) |
| 0.11 | 1 | [InputIcon](../leboncoin-spark-web/spark-ui-components-inputicon.md) |
| 0.11 | 2 | [CircularMeter.Value](../leboncoin-spark-web/spark-ui-components-circularmeter-value.md), [Progress.Value](../leboncoin-spark-web/spark-ui-components-progress-value.md) |
| 0.14 | 1 | [ComboboxList](base-ui-react-comboboxlist.md) |
| 0.14 | 1 | [NavigationMenuViewport](base-ui-react-navigationmenuviewport.md) |
| 0.14 | 1 | [CircularMeter.Label](../leboncoin-spark-web/spark-ui-components-circularmeter-label.md) |
| 0.15 | 1 | [Slider.Thumb](../leboncoin-spark-web/spark-ui-components-slider-thumb.md) |
| 0.15 | 1 | [ComboboxPopup](base-ui-react-comboboxpopup.md) |
| 0.16 | 3 | [Combobox.Portal](../leboncoin-spark-web/spark-ui-components-combobox-portal.md), [Dropdown.Portal](../leboncoin-spark-web/spark-ui-components-dropdown-portal.md), [Popover.Portal](../leboncoin-spark-web/spark-ui-components-popover-portal.md) |
| 0.16 | 2 | [Dialog.CloseButton](../leboncoin-spark-web/spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](../leboncoin-spark-web/spark-ui-components-drawer-closebutton.md) |
| 0.17 | 1 | [Dropdown.Popover](../leboncoin-spark-web/spark-ui-components-dropdown-popover.md) |
| 0.17 | 1 | [PressResponder](../adobe-react-spectrum/react-aria-interactions-pressresponder.md) |
| 0.17 | 1 | [FocusableProvider](../adobe-react-spectrum/react-aria-interactions-focusableprovider.md) |
| 0.18 | 1 | [ComboboxChips](base-ui-react-comboboxchips.md) |
| 0.18 | 1 | [FieldItem](base-ui-react-fielditem.md) |
| 0.18 | 2 | [Meter.Label](../leboncoin-spark-web/spark-ui-components-meter-label.md), [Progress.Label](../leboncoin-spark-web/spark-ui-components-progress-label.md) |
| 0.18 | 1 | [Menu.Submenu](../leboncoin-spark-web/spark-ui-components-menu-submenu.md) |
| 0.18 | 1 | [Meter.Value](../leboncoin-spark-web/spark-ui-components-meter-value.md) |
| 0.18 | 1 | [NavigationMenuList](base-ui-react-navigationmenulist.md) |
| 0.18 | 1 | [ComboboxGroup](base-ui-react-comboboxgroup.md) |
| 0.18 | 1 | [ScrollAreaRoot](base-ui-react-scrollarearoot.md) |
| 0.18 | 5 | [AvatarRoot](base-ui-react-avatarroot.md), [ComboboxChip](base-ui-react-comboboxchip.md), [ComboboxRow](base-ui-react-comboboxrow.md), [MenuGroupPlain](base-ui-react-menugroupplain.md), [SelectGroup](base-ui-react-selectgroup.md) |
| 0.19 | 2 | [FieldsetRoot](base-ui-react-fieldsetroot.md), [ToolbarGroup](base-ui-react-toolbargroup.md) |
| 0.19 | 1 | [TableCaption](../huntabyte-bits-ui/docs-tablecaption.md) |
| 0.19 | 1 | [TabsList](base-ui-react-tabslist.md) |
| 0.19 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.19 | 1 | [ScrollAreaScrollbar](base-ui-react-scrollareascrollbar.md) |
| 0.19 | 1 | [ToolbarRoot](base-ui-react-toolbarroot.md) |
| 0.19 | 1 | [ToolbarLink](base-ui-react-toolbarlink.md) |
| 0.19 | 1 | [IdProvider](../tailwindlabs-headlessui/headlessui-react-idprovider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `drawer/viewport/DrawerViewport.mjs`
- Read on 2026-12-02
- Fingerprint `cb1998353062`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
