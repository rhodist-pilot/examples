---
component: tusen-ai/naive-ui#src/cascader/src/CascaderMenu.tsx:CascaderMenu
name: CascaderMenu
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 60.02
dimensions:
  accessibility: null
  api-design: 0.5188
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.5
  resilience: 0.5
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 13
failing:
  - changelog
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - required-input-defaults
  - semver-compliance
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/cascader/src/CascaderSelectMenu.tsx:CascaderSelectMenu
  - mui/base-ui#tabs/tab/TabsTab.mjs:TabsTab
  - tusen-ai/naive-ui#src/data-table/src/HeaderButton/RenderFilter.ts:RenderFilter
  - mui/base-ui#tabs/panel/TabsPanel.mjs:TabsPanel
  - tusen-ai/naive-ui#src/data-table/src/HeaderButton/RenderSorter.ts:RenderSorter
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 5734b2d98762
---

# CascaderMenu

[← all components](../../README.md) · 60.0 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title CascaderMenu
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["CascaderMenu"]{1.000, 0.519, 0.143, 0.000, 0.500, 1.000, 1.000, 0.500, 1.000, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 7 | 52%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 50% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, placement, show, menuModel, loading, onFocus, onBlur, onKeydown, onMousedown, onTabout. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'menuModel', 'onFocus', 'onBlur', 'onKeydown', 'onMousedown', 'onTabout', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: slot 'action' was added shipped as a patch bump; slot 'empty' was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Typed inputs | API Design | 20% | Every input declares its type. | Add types to every public input. Untyped: value, placement, menuModel, onFocus, onBlur, onKeydown, onMousedown, onTabout. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 114356 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `src/cascader/src/CascaderMenu.tsx:143` | `jsx-a11y/no-noninteractive-tabindex` | error | `tabIndex` should only be declared on interactive elements. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

No elements. Rhodist read the component, and it renders nothing itself, like a provider or a component that only adds behavior.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title CascaderMenu
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CascaderMenu: [0.93, 0.50] radius: 8, color: #1a7f37
    CascaderSelectMenu: [0.82, 0.90]
    TabsTab: [0.58, 0.76]
    RenderFilter: [0.58, 0.87]
    TabsPanel: [0.42, 0.84]
    RenderSorter: [0.28, 0.63]
    PanelCol: [0.18, 0.67]
    SelectGroupHeader +1 tied: [0.10, 0.35]
    NModalProvider: [0.08, 0.12]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.36 | 1 | [CascaderSelectMenu](naive-ui-cascaderselectmenu.md) |
| 0.37 | 1 | [TabsTab](../mui-base-ui/base-ui-react-tabstab.md) |
| 0.37 | 1 | [RenderFilter](naive-ui-renderfilter.md) |
| 0.37 | 1 | [TabsPanel](../mui-base-ui/base-ui-react-tabspanel.md) |
| 0.38 | 1 | [RenderSorter](naive-ui-rendersorter.md) |
| 0.38 | 1 | [PanelCol](naive-ui-panelcol.md) |
| 0.38 | 2 | [SelectGroupHeader](naive-ui-selectgroupheader.md), [SelectOption](naive-ui-selectoption.md) |
| 0.38 | 1 | [NModalProvider](naive-ui-nmodalprovider.md) |
| 0.38 | 1 | [AcmeFormElement](../acme-design-system/fixture-feature-lit-base-class-acmeformelement.md) |
| 0.38 | 1 | [NDialogProvider](naive-ui-ndialogprovider.md) |
| 0.39 | 1 | [SpinnerPreview](../leboncoin-spark-android/spark-spinnerpreview.md) |
| 0.39 | 1 | [DropdownGroupHeader](naive-ui-dropdowngroupheader.md) |
| 0.39 | 2 | [IconSwitchTransition](naive-ui-iconswitchtransition.md), [Wrapper](naive-ui-wrapper.md) |
| 0.39 | 1 | [NInjectionExtractor](naive-ui-ninjectionextractor.md) |
| 0.39 | 1 | [MenuMask](naive-ui-menumask.md) |
| 0.39 | 2 | [ComboboxTrigger](../mui-base-ui/base-ui-react-comboboxtrigger.md), [SelectTrigger](../mui-base-ui/base-ui-react-selecttrigger.md) |
| 0.39 | 1 | [AccordionTrigger](../mui-base-ui/base-ui-react-accordiontrigger.md) |
| 0.39 | 1 | [Highlight](naive-ui-highlight.md) |
| 0.39 | 1 | [FilterDropdownInput](../mui-base-ui/base-ui-react-filterdropdowninput.md) |
| 0.39 | 2 | [Button](../mui-base-ui/base-ui-react-button.md), [ComboboxClear](../mui-base-ui/base-ui-react-comboboxclear.md) |
| 0.39 | 2 | [AccordionPanel](../mui-base-ui/base-ui-react-accordionpanel.md), [CollapsiblePanel](../mui-base-ui/base-ui-react-collapsiblepanel.md) |
| 0.39 | 1 | [AcmeElement](../acme-design-system/fixture-feature-lit-base-class-acmeelement.md) |
| 0.39 | 1 | [ScrollLock](../huntabyte-bits-ui/bits-ui-scrolllock.md) |
| 0.39 | 4 | [DrawerSwipeArea](../mui-base-ui/base-ui-react-drawerswipearea.md), [FieldLabel](../mui-base-ui/base-ui-react-fieldlabel.md), [ToastAction](../mui-base-ui/base-ui-react-toastaction.md), [ToastClose](../mui-base-ui/base-ui-react-toastclose.md) |
| 0.39 | 5 | [CollapsibleTrigger](../mui-base-ui/base-ui-react-collapsibletrigger.md), [ComboboxChipRemove](../mui-base-ui/base-ui-react-comboboxchipremove.md), [DialogClose](../mui-base-ui/base-ui-react-dialogclose.md), [FilterDropdownClear](../mui-base-ui/base-ui-react-filterdropdownclear.md), [PopoverClose](../mui-base-ui/base-ui-react-popoverclose.md) |
| 0.39 | 1 | [DraggableCore](../react-grid-layout-react-draggable/react-draggable-draggablecore.md) |
| 0.39 | 2 | [FieldError](../mui-base-ui/base-ui-react-fielderror.md), [ItemIndicator](../mui-base-ui/base-ui-react-itemindicator.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/cascader/src/CascaderMenu.tsx`
- Read on 2026-12-02
- Fingerprint `5734b2d98762`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
