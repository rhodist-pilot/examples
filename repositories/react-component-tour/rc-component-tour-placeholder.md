---
component: react-component/tour#es/Placeholder.js:Placeholder
name: Placeholder
repository: react-component/tour
origin: installed
owner: wangning4567@163.com
ownerSource: manifest
version: 2.4.1
score: 60.46
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.2143
  i18n: null
  performance: 0.5952
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - input-documentation
  - required-input-defaults
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - mui/base-ui#navigation-menu/item/NavigationMenuItem.mjs:NavigationMenuItem
  - mui/base-ui#select/item/SelectItem.mjs:SelectItem
  - mui/base-ui#combobox/popup/ComboboxPopup.mjs:ComboboxPopup
  - leboncoin/spark-web#packages/components/src/slider/SliderControl.tsx:Slider.Control
  - leboncoin/spark-web#packages/components/src/slider/SliderIndicator.tsx:Slider.Indicator
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 9701317e58de
---

# Placeholder

[← all components](../../README.md) · 60.5 · react · react-component/tour

**Author:** <wangning4567@163.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Placeholder
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Placeholder"]{1.000, 0.600, 0.214, 0.000, 0.595, 1.000, 1.000, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: open, autoLock, getContainer, domRef, className, style, fallbackDOM. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'open', 'autoLock', 'getContainer', 'domRef', 'className', 'style', 'fallbackDOM', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: open, autoLock, getContainer, domRef, className, style, fallbackDOM. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Portal
└─ div
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Portal | `@rc-component/portal` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Placeholder
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Placeholder: [0.93, 0.50] radius: 8, color: #1a7f37
    NavigationMenuItem: [0.82, 0.55]
    SelectItem: [0.80, 0.63]
    ComboboxPopup: [0.77, 0.46]
    Slider.Control +2 tied: [0.29, 0.85]
    CircularMeter.Label: [0.22, 0.90]
    ToolbarRoot: [0.15, 0.66]
    ToolbarButton: [0.10, 0.67]
    ForwardDividerBubble: [0.08, 0.56]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.20 | 1 | [NavigationMenuItem](../mui-base-ui/base-ui-react-navigationmenuitem.md) |
| 0.20 | 1 | [SelectItem](../mui-base-ui/base-ui-react-selectitem.md) |
| 0.20 | 1 | [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) |
| 0.22 | 3 | [Slider.Control](../leboncoin-spark-web/spark-ui-components-slider-control.md), [Slider.Indicator](../leboncoin-spark-web/spark-ui-components-slider-indicator.md), [Slider.Track](../leboncoin-spark-web/spark-ui-components-slider-track.md) |
| 0.22 | 1 | [CircularMeter.Label](../leboncoin-spark-web/spark-ui-components-circularmeter-label.md) |
| 0.22 | 1 | [ToolbarRoot](../mui-base-ui/base-ui-react-toolbarroot.md) |
| 0.23 | 1 | [ToolbarButton](../mui-base-ui/base-ui-react-toolbarbutton.md) |
| 0.23 | 1 | [ForwardDividerBubble](../ant-design-x/ant-design-x-forwarddividerbubble.md) |
| 0.23 | 1 | [ForwardSystemBubble](../ant-design-x/ant-design-x-forwardsystembubble.md) |
| 0.23 | 1 | [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) |
| 0.23 | 1 | [TabsList](../mui-base-ui/base-ui-react-tabslist.md) |
| 0.23 | 1 | [ComboboxGroup](../mui-base-ui/base-ui-react-comboboxgroup.md) |
| 0.23 | 1 | [ScrollAreaRoot](../mui-base-ui/base-ui-react-scrollarearoot.md) |
| 0.23 | 2 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md), [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) |
| 0.23 | 1 | [RadioRoot](../mui-base-ui/base-ui-react-radioroot.md) |
| 0.23 | 2 | [NavigationMenuLink](../mui-base-ui/base-ui-react-navigationmenulink.md), [ToolbarInput](../mui-base-ui/base-ui-react-toolbarinput.md) |
| 0.23 | 1 | [NavigationMenuList](../mui-base-ui/base-ui-react-navigationmenulist.md) |
| 0.23 | 1 | [FieldItem](../mui-base-ui/base-ui-react-fielditem.md) |
| 0.23 | 1 | [ScrollAreaScrollbar](../mui-base-ui/base-ui-react-scrollareascrollbar.md) |
| 0.23 | 2 | [FieldsetRoot](../mui-base-ui/base-ui-react-fieldsetroot.md), [ToolbarGroup](../mui-base-ui/base-ui-react-toolbargroup.md) |
| 0.23 | 1 | [ToolbarLink](../mui-base-ui/base-ui-react-toolbarlink.md) |
| 0.23 | 2 | [Stepper.DecrementButton](../leboncoin-spark-web/spark-ui-components-stepper-decrementbutton.md), [Stepper.IncrementButton](../leboncoin-spark-web/spark-ui-components-stepper-incrementbutton.md) |
| 0.24 | 1 | [ComboboxChips](../mui-base-ui/base-ui-react-comboboxchips.md) |
| 0.24 | 1 | [Dropdown.Popover](../leboncoin-spark-web/spark-ui-components-dropdown-popover.md) |
| 0.24 | 1 | [Slider.Thumb](../leboncoin-spark-web/spark-ui-components-slider-thumb.md) |
| 0.24 | 5 | [AvatarRoot](../mui-base-ui/base-ui-react-avatarroot.md), [ComboboxChip](../mui-base-ui/base-ui-react-comboboxchip.md), [ComboboxRow](../mui-base-ui/base-ui-react-comboboxrow.md), [MenuGroupPlain](../mui-base-ui/base-ui-react-menugroupplain.md), [SelectGroup](../mui-base-ui/base-ui-react-selectgroup.md) |
| 0.24 | 2 | [Dialog.CloseButton](../leboncoin-spark-web/spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](../leboncoin-spark-web/spark-ui-components-drawer-closebutton.md) |
| 0.24 | 1 | [Menubar](../mui-base-ui/base-ui-react-menubar.md) |
| 0.24 | 1 | [ProgressIndicator](../leboncoin-spark-web/spark-ui-components-progressindicator.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/Placeholder.js`
- Read on 2026-12-02
- Fingerprint `9701317e58de`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
