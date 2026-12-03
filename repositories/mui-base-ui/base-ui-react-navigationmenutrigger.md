---
component: mui/base-ui#navigation-menu/trigger/NavigationMenuTrigger.mjs:NavigationMenuTrigger
name: NavigationMenuTrigger
repository: mui/base-ui
origin: installed
owner: MUI Team
ownerSource: manifest
version: 1.9.0
score: 67.17
dimensions:
  accessibility: 1
  api-design: 0.6
  code-quality: 0.5786
  composition: 0.75
  dependencies: 1
  documentation: 0.4286
  i18n: null
  performance: 0.8572
  resilience: 0.4
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - composed-content
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - input-documentation
  - loading-state-handling
  - required-input-defaults
  - simple-functions
  - small-files
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/cascader/src/CascaderOption.tsx:CascaderOption
  - mui/base-ui#floating-ui-react/components/FloatingPortal.mjs:FloatingPortal
  - mui/base-ui#combobox/input/ComboboxInput.mjs:ComboboxInput
  - tusen-ai/naive-ui#src/log/src/LogLoader.tsx:LogLoader
  - tusen-ai/naive-ui#src/tree/src/TreeNode.tsx:TreeNode
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 63bb01074854
---

# NavigationMenuTrigger

[← all components](../../README.md) · 67.2 · react · mui/base-ui

**Author:** `MUI Team` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title NavigationMenuTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["NavigationMenuTrigger"]{1.000, 1.000, 0.600, 0.429, 0.000, 0.857, 0.579, 1.000, 0.400, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 1 · 1 could not be checked | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 3 of 6 | 43%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 86% |
| Code Quality | 0.08 | 70% | 3 of 6 | 58%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 40%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: render, className, style, nativeButton, disabled. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'render', 'className', 'style', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 126 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: render, className, style, nativeButton, disabled. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| File size | Code Quality | 47% | The component is small enough to read in one sitting. | The component is 617 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 9 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 107093 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 16% | Gzipped bundle is 13739 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 3 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
├─ CompositeItem
└─ Fragment       when isActiveItem is true
   ├─ FocusGuard  onFocus
   ├─ span        aria-owns="(dynamic)"
   └─ FocusGuard  onFocus
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [CompositeItem](../floating-ui-floating-ui/floating-ui-react-compositeitem.md) | `../../internals/composite/item/CompositeItem.mjs` | 56.7 |
| [FocusGuard](base-ui-react-focusguard.md) | `../../utils/FocusGuard.mjs` | 73.8 |

## How it compares

```mermaid
quadrantChart
    title NavigationMenuTrigger
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NavigationMenuTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    CascaderOption: [0.82, 0.12]
    FloatingPortal: [0.70, 0.19]
    ComboboxInput: [0.66, 0.36]
    LogLoader: [0.38, 0.21]
    TreeNode: [0.26, 0.17]
    Month: [0.20, 0.40]
    DatePicker: [0.17, 0.37]
    Switch: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [CascaderOption](../tusen-ai-naive-ui/naive-ui-cascaderoption.md) |
| 0.22 | 1 | [FloatingPortal](base-ui-react-floatingportal.md) |
| 0.23 | 1 | [ComboboxInput](base-ui-react-comboboxinput.md) |
| 0.24 | 1 | [LogLoader](../tusen-ai-naive-ui/naive-ui-logloader.md) |
| 0.24 | 1 | [TreeNode](../tusen-ai-naive-ui/naive-ui-treenode.md) |
| 0.24 | 1 | [Month](../tusen-ai-naive-ui/naive-ui-month.md) |
| 0.25 | 1 | [DatePicker](../tusen-ai-naive-ui/naive-ui-datepicker.md) |
| 0.25 | 1 | [Switch](../tailwindlabs-headlessui/playground-vue-switch.md) |
| 0.25 | 1 | [Tab](../tusen-ai-naive-ui/naive-ui-tab.md) |
| 0.26 | 1 | [Monthrange](../tusen-ai-naive-ui/naive-ui-monthrange.md) |
| 0.26 | 1 | [SelectPopup](base-ui-react-selectpopup.md) |
| 0.26 | 1 | [UploadTrigger](../tusen-ai-naive-ui/naive-ui-uploadtrigger.md) |
| 0.26 | 1 | [Content](../react-component-notification/rc-component-notification-content.md) |
| 0.26 | 1 | [FocusTrap](../tailwindlabs-headlessui/headlessui-react-focustrap.md) |
| 0.27 | 1 | [RefOptionList](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) |
| 0.27 | 1 | [UploadFile](../tusen-ai-naive-ui/naive-ui-uploadfile.md) |
| 0.27 | 1 | [Datetime](../tusen-ai-naive-ui/naive-ui-datetime.md) |
| 0.27 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.27 | 1 | [Message](../tusen-ai-naive-ui/naive-ui-message.md) |
| 0.27 | 1 | [NzCronExpressionLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionlabel.md) |
| 0.27 | 1 | [Date](../tusen-ai-naive-ui/naive-ui-date.md) |
| 0.27 | 1 | [ContextMenuTrigger](../radix-ui-primitives/radix-ui-react-context-menu-contextmenutrigger.md) |
| 0.27 | 1 | [PopoverButton](../tailwindlabs-headlessui/headlessui-react-popoverbutton.md) |
| 0.27 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.27 | 1 | [ColorIndicator](../tusen-ai-naive-ui/naive-ui-colorindicator.md) |
| 0.27 | 1 | [ComboboxPopup](base-ui-react-comboboxpopup.md) |
| 0.28 | 1 | [Placeholder](../ant-design-x/ant-design-x-placeholder.md) |
| 0.28 | 1 | [CollapseItem](../tusen-ai-naive-ui/naive-ui-collapseitem.md) |
| 0.28 | 1 | [Daterange](../tusen-ai-naive-ui/naive-ui-daterange.md) |
| 0.28 | 1 | [CascaderSubmenu](../tusen-ai-naive-ui/naive-ui-cascadersubmenu.md) |
| 0.28 | 1 | [CustomPortalContainer](../rhodist-pilot-primitives/repo-ssr-testing-customportalcontainer.md) |
| 0.28 | 1 | [ConfirmContent](../ant-design-ant-design/antd-confirmcontent.md) |
| 0.28 | 1 | [MainTable](../tusen-ai-naive-ui/naive-ui-maintable.md) |
| 0.28 | 1 | [Empty](../tusen-ai-naive-ui/naive-ui-src-empty-src-empty-empty.md) |
| 0.28 | 1 | [NumberFieldScrubArea](base-ui-react-numberfieldscrubarea.md) |
| 0.28 | 1 | [ToastRoot](base-ui-react-toastroot.md) |
| 0.28 | 1 | [ScrollAreaViewport](base-ui-react-scrollareaviewport.md) |
| 0.29 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.29 | 1 | [Col](../tusen-ai-naive-ui/naive-ui-col.md) |
| 0.29 | 1 | [TabsIndicator](base-ui-react-tabsindicator.md) |

## Where these numbers came from

- Source: `navigation-menu/trigger/NavigationMenuTrigger.mjs`
- Read on 2026-12-02
- Fingerprint `63bb01074854`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
