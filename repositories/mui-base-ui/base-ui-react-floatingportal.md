---
component: mui/base-ui#floating-ui-react/components/FloatingPortal.mjs:FloatingPortal
name: FloatingPortal
repository: mui/base-ui
origin: installed
owner: MUI Team
ownerSource: manifest
version: 1.9.0
score: 57.64
dimensions:
  accessibility: 0.5
  api-design: 0.6
  code-quality: 0.7167
  composition: 0.625
  dependencies: 1
  documentation: 0.4286
  i18n: 0
  performance: 0.8572
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - edge-case-coverage
  - import-hygiene
  - input-documentation
  - required-input-defaults
  - semantic-elements
  - simple-functions
  - ssr-compatibility
  - test-existence
  - translatable-text
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - mui/base-ui#navigation-menu/trigger/NavigationMenuTrigger.mjs:NavigationMenuTrigger
  - mui/base-ui#utils/FloatingPortalLite.mjs:FloatingPortalLite
  - mui/base-ui#combobox/input/ComboboxInput.mjs:ComboboxInput
  - mui/base-ui#tabs/indicator/TabsIndicator.mjs:TabsIndicator
  - react-component/steps#es/StepIcon.js:StepIcon
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: c667c40bb886
---

# FloatingPortal

[← all components](../../README.md) · 57.6 · react · mui/base-ui

**Author:** `MUI Team` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title FloatingPortal
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["FloatingPortal"]{0.500, 1.000, 0.600, 0.429, 0.000, 0.857, 0.717, 1.000, 0.000, 0.000, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 2 · 1 could not be checked | 50%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 3 of 6 | 43%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 86% |
| Code Quality | 0.08 | 70% | 4 of 6 | 72% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: render, className, style, children, container, portalOwnerRole. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'render', 'className', 'style', 'children', 'container', 'portalOwnerRole', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: render, className, style, children, container, portalOwnerRole. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Complexity | Code Quality | 20% | No function in the component is too complex to follow. | The most complex function scores 26 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 8 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 55% | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Bundle size | Performance | 58% | Raw bundle is 28203 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `floating-ui-react/components/FloatingPortal.mjs:101` | `no-unused-vars` | error | Variable 'render' is declared but never used. Unused variables should start with a '_'. |
| `floating-ui-react/components/FloatingPortal.mjs:102` | `no-unused-vars` | error | Variable 'className' is declared but never used. Unused variables should start with a '_'. |
| `floating-ui-react/components/FloatingPortal.mjs:103` | `no-unused-vars` | error | Variable 'style' is declared but never used. Unused variables should start with a '_'. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 3 deep: 0 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
└─ PortalContext.Provider  text from computed
   ├─ FocusGuard           when shouldRenderGuards is true and portalNode is true  ·  onFocus
   ├─ span                 when shouldRenderGuards is true and portalNode is true  ·  role="(dynamic)"  ·  aria-owns="(dynamic)"
   └─ FocusGuard           when shouldRenderGuards is true and portalNode is true  ·  onFocus
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [FocusGuard](base-ui-react-focusguard.md) | `../../utils/FocusGuard.mjs` | 73.8 |
| PortalContext.Provider | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [DialogPortal](base-ui-react-dialogportal.md) | 64.3 |
| [ComboboxPortal](base-ui-react-comboboxportal.md) | 67.5 |
| [MenuPortal](base-ui-react-menuportal.md) | 67.5 |
| [NavigationMenuPortal](base-ui-react-navigationmenuportal.md) | 67.5 |
| [PopoverPortal](base-ui-react-popoverportal.md) | 67.5 |
| [SelectPortal](base-ui-react-selectportal.md) | 70.3 |

## How it compares

```mermaid
quadrantChart
    title FloatingPortal
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FloatingPortal: [0.93, 0.50] radius: 8, color: #1a7f37
    NavigationMenuTrigger: [0.82, 0.75]
    FloatingPortalLite: [0.60, 0.62]
    ComboboxInput: [0.29, 0.64]
    TabsIndicator: [0.21, 0.78]
    StepIcon: [0.18, 0.66]
    PanelContent: [0.17, 0.51]
    InternalPanel: [0.15, 0.90]
    LogLoader: [0.08, 0.51]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [NavigationMenuTrigger](base-ui-react-navigationmenutrigger.md) |
| 0.24 | 1 | [FloatingPortalLite](base-ui-react-floatingportallite.md) |
| 0.27 | 1 | [ComboboxInput](base-ui-react-comboboxinput.md) |
| 0.27 | 1 | [TabsIndicator](base-ui-react-tabsindicator.md) |
| 0.28 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.28 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.28 | 1 | [InternalPanel](../ant-design-ant-design/antd-internalpanel.md) |
| 0.29 | 1 | [LogLoader](../tusen-ai-naive-ui/naive-ui-logloader.md) |
| 0.29 | 1 | [DrawerViewport](base-ui-react-drawerviewport.md) |
| 0.29 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.29 | 1 | [Month](../tusen-ai-naive-ui/naive-ui-month.md) |
| 0.29 | 1 | [SelectPopup](base-ui-react-selectpopup.md) |
| 0.30 | 1 | [Switch](../tailwindlabs-headlessui/playground-vue-switch.md) |
| 0.30 | 1 | [DatePicker](../tusen-ai-naive-ui/naive-ui-datepicker.md) |
| 0.30 | 1 | [FocusTrap](../tailwindlabs-headlessui/headlessui-react-focustrap.md) |
| 0.30 | 1 | [Date](../tusen-ai-naive-ui/naive-ui-date.md) |
| 0.30 | 1 | [ColorIndicator](../tusen-ai-naive-ui/naive-ui-colorindicator.md) |
| 0.30 | 1 | [Content](../react-component-notification/rc-component-notification-content.md) |
| 0.30 | 1 | [CircularMeter.Content](../leboncoin-spark-web/spark-ui-components-circularmeter-content.md) |
| 0.30 | 1 | [RefOptionList](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) |
| 0.30 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2019-ui-removescroll.md) |
| 0.30 | 1 | [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) |
| 0.30 | 1 | [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.30 | 1 | [Panel](../xyflow-xyflow/xyflow-react-panel.md) |
| 0.30 | 1 | [ConfirmContent](../ant-design-ant-design/antd-confirmcontent.md) |
| 0.30 | 1 | [Monthrange](../tusen-ai-naive-ui/naive-ui-monthrange.md) |
| 0.30 | 1 | [Placeholder](../ant-design-x/ant-design-x-placeholder.md) |
| 0.30 | 1 | [SparkUISnackbar](../leboncoin-spark-ios/spark-sparkuisnackbar.md) |
| 0.30 | 1 | [Field](../acme-design-system/fixture-feature-react-composition-field.md) |
| 0.31 | 1 | [UploadFileList](../tusen-ai-naive-ui/naive-ui-uploadfilelist.md) |
| 0.31 | 1 | [Flex](../ant-design-ant-design/antd-flex.md) |
| 0.31 | 1 | [ComboboxPopup](base-ui-react-comboboxpopup.md) |
| 0.31 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.31 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.31 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.31 | 1 | [Datetime](../tusen-ai-naive-ui/naive-ui-datetime.md) |
| 0.31 | 1 | [InputIcon](../leboncoin-spark-web/spark-ui-components-inputicon.md) |
| 0.31 | 1 | [Icon](../leboncoin-spark-web/spark-ui-components-icon.md) |
| 0.31 | 1 | [SparkUIDivider](../leboncoin-spark-ios/spark-sparkuidivider.md) |
| 0.31 | 1 | [NzCronExpressionLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionlabel.md) |

## Where these numbers came from

- Source: `floating-ui-react/components/FloatingPortal.mjs`
- Read on 2026-12-02
- Fingerprint `c667c40bb886`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
