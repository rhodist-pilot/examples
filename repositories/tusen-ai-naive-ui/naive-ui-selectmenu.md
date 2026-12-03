---
component: tusen-ai/naive-ui#src/_internal/select-menu/src/SelectMenu.tsx:SelectMenu
name: SelectMenu
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 54.53
dimensions:
  accessibility: null
  api-design: 0.5771
  code-quality: 0.6595
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.5
  resilience: 0.5747
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 17
failing:
  - changelog
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - input-documentation
  - required-input-defaults
  - semver-compliance
  - simple-functions
  - small-files
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/_internal/selection/src/Selection.tsx:Selection
  - tusen-ai/naive-ui#src/legacy-transfer/src/TransferFilter.tsx:TransferFilter
  - tusen-ai/naive-ui#src/data-table/src/TableParts/ExpandTrigger.tsx:ExpandTrigger
  - tusen-ai/naive-ui#src/notification/src/Notification.tsx:Notification
  - tusen-ai/naive-ui#src/timeline/src/TimelineItem.tsx:TimelineItem
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 7dc770c68515
---

# SelectMenu

[← all components](../../README.md) · 54.5 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title SelectMenu
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["SelectMenu"]{1.000, 0.577, 0.000, 0.000, 0.500, 0.659, 1.000, 0.575, 0.750, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 7 | 58%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 66%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 57% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 31 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: clsPrefix, scrollable, treeMate, multiple, size, value, autoPending, virtualScroll, show, labelField, valueField, loading, focusable, renderLabel, renderOption, nodeProps, showCheckmark, onMousedown, onScroll, onFocus, onBlur, onKeyup, onKeydown, onTabOut, onMouseenter, onMouseleave, onResize, resetMenuOnOptionsChange, inlineThemeDisabled, scrollbarProps, onToggle. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'treeMate', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 35 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Typed inputs | API Design | 42% | Every input declares its type. | Add types to every public input. Untyped: treeMate, size, value, renderLabel, renderOption, nodeProps, onMousedown, onScroll, onFocus, onBlur, onKeyup, onKeydown, onTabOut, onMouseenter, onMouseleave, onResize, scrollbarProps, onToggle. |
| File size | Code Quality | 46% | The component is small enough to read in one sitting. | The component is 626 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 99190 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `src/_internal/select-menu/src/SelectMenu.tsx:486` | `jsx-a11y/no-noninteractive-tabindex` | error | `tabIndex` should only be declared on interactive elements. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

8 elements, nested 3 deep: 0 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div                     onKeyup onKeydown
├─ $slots.header
├─ div                  conditionally rendered
│  └─ NInternalLoading
├─ NScrollbar           conditionally rendered
├─ div                  conditionally rendered
│  └─ $slots.empty
└─ $slots.action
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **$slots.empty** — Rhodist could not tell what kind of element <$slots.empty> is.
- (~) **$slots.action** — Rhodist could not tell what kind of element <$slots.action> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| NInternalLoading | `../../loading` | _not audited_ |
| [NScrollbar](naive-ui-nscrollbar.md) | `../../scrollbar` | 61.8 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title SelectMenu
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SelectMenu: [0.93, 0.50] radius: 8, color: #1a7f37
    Selection: [0.82, 0.54]
    TransferFilter: [0.70, 0.78]
    ExpandTrigger: [0.57, 0.73]
    Notification: [0.51, 0.65]
    TimelineItem: [0.30, 0.90]
    PanelHeader: [0.12, 0.84]
    PairPreset: [0.10, 0.80]
    TreeSelect: [0.08, 0.61]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.49 | 1 | [Selection](naive-ui-selection.md) |
| 0.49 | 1 | [TransferFilter](naive-ui-src-legacy-transfer-src-transferfilter-transferfilter.md) |
| 0.49 | 1 | [ExpandTrigger](naive-ui-expandtrigger.md) |
| 0.49 | 1 | [Notification](naive-ui-notification.md) |
| 0.50 | 1 | [TimelineItem](naive-ui-timelineitem.md) |
| 0.50 | 1 | [PanelHeader](naive-ui-panelheader.md) |
| 0.50 | 1 | [PairPreset](naive-ui-pairpreset.md) |
| 0.50 | 1 | [TreeSelect](naive-ui-treeselect.md) |
| 0.50 | 1 | [Badge](naive-ui-badge.md) |
| 0.51 | 1 | [FormItem](naive-ui-formitem.md) |
| 0.51 | 1 | [InputPreset](naive-ui-inputpreset.md) |
| 0.51 | 1 | [Transfer · naive-ui](naive-ui-src-transfer-src-transfer-transfer.md) |
| 0.51 | 1 | [AutoComplete](naive-ui-autocomplete.md) |
| 0.51 | 1 | [ColorPickerTrigger](naive-ui-colorpickertrigger.md) |
| 0.51 | 1 | [Log](naive-ui-log.md) |
| 0.51 | 1 | [Transfer · naive-ui](naive-ui-src-legacy-transfer-src-transfer-transfer.md) |
| 0.51 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |
| 0.51 | 1 | [Progress](naive-ui-progress.md) |
| 0.51 | 1 | [ColorInput](naive-ui-colorinput.md) |
| 0.51 | 1 | [QrCode](naive-ui-qrcode.md) |
| 0.51 | 1 | [Heatmap](naive-ui-heatmap.md) |
| 0.51 | 1 | [CascaderMenu](naive-ui-cascadermenu.md) |
| 0.51 | 1 | [InputNumber](naive-ui-inputnumber.md) |
| 0.52 | 1 | [Carousel](naive-ui-carousel.md) |
| 0.52 | 1 | [TransferListItem · naive-ui](naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) |
| 0.52 | 1 | [InputOtp](naive-ui-inputotp.md) |
| 0.52 | 1 | [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) |
| 0.52 | 1 | [TransferHeader](naive-ui-src-transfer-src-transferheader-transferheader.md) |
| 0.52 | 1 | [Tag](naive-ui-tag.md) |
| 0.52 | 1 | [VirtualList](naive-ui-virtuallist.md) |
| 0.52 | 1 | [DropdownMenu](naive-ui-dropdownmenu.md) |
| 0.52 | 1 | [TransferListItem · naive-ui](naive-ui-src-legacy-transfer-src-transferlistitem-transferlistitem.md) |
| 0.52 | 1 | [Spin](naive-ui-spin.md) |
| 0.52 | 1 | [Result](naive-ui-result.md) |
| 0.52 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.53 | 1 | [Watermark](naive-ui-watermark.md) |
| 0.53 | 1 | [NScrollbar](naive-ui-nscrollbar.md) |
| 0.53 | 1 | [CollapseItem](naive-ui-collapseitem.md) |
| 0.53 | 1 | [Mention](naive-ui-mention.md) |
| 0.53 | 1 | [FocusDetector](naive-ui-focusdetector.md) |

## Where these numbers came from

- Source: `src/_internal/select-menu/src/SelectMenu.tsx`
- Read on 2026-12-02
- Fingerprint `7dc770c68515`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
