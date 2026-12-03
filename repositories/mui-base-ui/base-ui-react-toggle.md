---
component: mui/base-ui#toggle/Toggle.mjs:Toggle
name: Toggle
repository: mui/base-ui
origin: installed
owner: MUI Team
ownerSource: manifest
version: 1.9.0
score: 63.25
dimensions:
  accessibility: null
  api-design: 0.5571
  code-quality: 0.8542
  composition: 0.75
  dependencies: 1
  documentation: 0.2143
  i18n: null
  performance: 0.8572
  resilience: 0.75
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - import-hygiene
  - input-documentation
  - required-input-defaults
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - mui/base-ui#select/item/SelectItem.mjs:SelectItem
  - mui/base-ui#meter/root/MeterRoot.mjs:MeterRoot
  - mui/base-ui#progress/root/ProgressRoot.mjs:ProgressRoot
  - ant-design/x#es/bubble/System.js:ForwardSystemBubble
  - mui/base-ui#navigation-menu/item/NavigationMenuItem.mjs:NavigationMenuItem
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: f69d6fda7324
---

# Toggle

[← all components](../../README.md) · 63.3 · react · mui/base-ui

**Author:** `MUI Team` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Toggle
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Toggle"]{1.000, 0.557, 0.214, 0.000, 0.857, 0.854, 1.000, 0.750, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 56%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 86% |
| Code Quality | 0.08 | 70% | 5 of 6 | 85% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 75% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, defaultPressed, disabled, form, onPressedChange, pressed, render, type, value, nativeButton, style. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: className, defaultPressed, disabled, form, onPressedChange, pressed, render, type, value, nativeButton, style. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing required inputs | Resilience & Error Handling | 25% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'className', 'form', 'pressed', 'render', 'type', 'style', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `toggle/Toggle.mjs:26` | `no-unused-vars` | error | Variable 'form' is declared but never used. Unused variables should start with a '_'. |
| `toggle/Toggle.mjs:31` | `no-unused-vars` | error | Variable 'type' is declared but never used. Unused variables should start with a '_'. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
CompositeItem
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [CompositeItem](../floating-ui-floating-ui/floating-ui-react-compositeitem.md) | `../internals/composite/item/CompositeItem.mjs` | 56.7 |

## How it compares

```mermaid
quadrantChart
    title Toggle
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Toggle: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectItem: [0.82, 0.55]
    MeterRoot +1 tied: [0.40, 0.76]
    ForwardSystemBubble: [0.36, 0.47]
    NavigationMenuItem: [0.30, 0.45]
    ForwardDividerBubble: [0.26, 0.47]
    Prompts: [0.16, 0.31]
    ComboboxPositioner: [0.16, 0.43]
    Tour: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [SelectItem](base-ui-react-selectitem.md) |
| 0.19 | 2 | [MeterRoot](base-ui-react-meterroot.md), [ProgressRoot](base-ui-react-progressroot.md) |
| 0.20 | 1 | [ForwardSystemBubble](../ant-design-x/ant-design-x-forwardsystembubble.md) |
| 0.20 | 1 | [NavigationMenuItem](base-ui-react-navigationmenuitem.md) |
| 0.20 | 1 | [ForwardDividerBubble](../ant-design-x/ant-design-x-forwarddividerbubble.md) |
| 0.21 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.21 | 1 | [ComboboxPositioner](base-ui-react-comboboxpositioner.md) |
| 0.21 | 1 | [Tour](../ant-design-ant-design/antd-tour.md) |
| 0.21 | 1 | [ToolbarButton](base-ui-react-toolbarbutton.md) |
| 0.21 | 1 | [PopoverPositioner](base-ui-react-popoverpositioner.md) |
| 0.21 | 1 | [ToolbarRoot](base-ui-react-toolbarroot.md) |
| 0.22 | 1 | [SelectPositioner](base-ui-react-selectpositioner.md) |
| 0.22 | 2 | [NavigationMenuLink](base-ui-react-navigationmenulink.md), [ToolbarInput](base-ui-react-toolbarinput.md) |
| 0.22 | 1 | [Menubar](base-ui-react-menubar.md) |
| 0.22 | 1 | [NavigationMenuPositioner](base-ui-react-navigationmenupositioner.md) |
| 0.22 | 1 | [ScrollAreaScrollbar](base-ui-react-scrollareascrollbar.md) |
| 0.22 | 1 | [TabsList](base-ui-react-tabslist.md) |
| 0.22 | 1 | [Content](../react-component-dialog/rc-component-dialog-content.md) |
| 0.23 | 1 | [TooltipPositioner](base-ui-react-tooltippositioner.md) |
| 0.23 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.23 | 1 | [PreviewCardPositioner](base-ui-react-previewcardpositioner.md) |
| 0.23 | 1 | [ComboboxGroup](base-ui-react-comboboxgroup.md) |
| 0.23 | 1 | [AccordionItem](base-ui-react-accordionitem.md) |
| 0.23 | 1 | [ScrollAreaRoot](base-ui-react-scrollarearoot.md) |
| 0.23 | 2 | [FieldsetRoot](base-ui-react-fieldsetroot.md), [ToolbarGroup](base-ui-react-toolbargroup.md) |
| 0.24 | 1 | [TabsTab](base-ui-react-tabstab.md) |
| 0.24 | 1 | [FieldItem](base-ui-react-fielditem.md) |
| 0.24 | 1 | [MenuPositioner](base-ui-react-menupositioner.md) |
| 0.24 | 1 | [ToolbarLink](base-ui-react-toolbarlink.md) |
| 0.24 | 1 | [AccordionRoot](base-ui-react-accordionroot.md) |
| 0.24 | 1 | [Welcome](../ant-design-x/ant-design-x-welcome.md) |
| 0.24 | 5 | [AvatarRoot](base-ui-react-avatarroot.md), [ComboboxChip](base-ui-react-comboboxchip.md), [ComboboxRow](base-ui-react-comboboxrow.md), [MenuGroupPlain](base-ui-react-menugroupplain.md), [SelectGroup](base-ui-react-selectgroup.md) |
| 0.24 | 1 | [NavigationMenuList](base-ui-react-navigationmenulist.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `toggle/Toggle.mjs`
- Read on 2026-12-02
- Fingerprint `f69d6fda7324`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
