---
component: mui/base-ui#menu/positioner/MenuPositioner.mjs:MenuPositioner
name: MenuPositioner
repository: mui/base-ui
origin: installed
owner: MUI Team
ownerSource: manifest
version: 1.9.0
score: 61.46
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.6667
  composition: 0.75
  dependencies: 1
  documentation: 0.2143
  i18n: 0.5
  performance: 0.8572
  resilience: 0.7222
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-inputs
  - import-hygiene
  - input-documentation
  - required-input-defaults
  - simple-functions
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - mui/base-ui#preview-card/positioner/PreviewCardPositioner.mjs:PreviewCardPositioner
  - mui/base-ui#navigation-menu/positioner/NavigationMenuPositioner.mjs:NavigationMenuPositioner
  - mui/base-ui#tooltip/positioner/TooltipPositioner.mjs:TooltipPositioner
  - mui/base-ui#select/positioner/SelectPositioner.mjs:SelectPositioner
  - mui/base-ui#popover/positioner/PopoverPositioner.mjs:PopoverPositioner
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 933b7859cc4b
---

# MenuPositioner

[← all components](../../README.md) · 61.5 · react · mui/base-ui

**Author:** `MUI Team` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title MenuPositioner
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["MenuPositioner"]{1.000, 0.500, 0.214, 0.000, 0.857, 0.667, 1.000, 0.500, 0.722, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 50%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 86% |
| Code Quality | 0.08 | 70% | 4 of 6 | 67%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 50% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 72% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: anchor, positionMethod, className, render, side, align, sideOffset, alignOffset, collisionBoundary, collisionPadding, arrowPadding, sticky, disableAnchorTracking, collisionAvoidance, style. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 52 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: anchor, positionMethod, className, render, side, align, sideOffset, alignOffset, collisionBoundary, collisionPadding, arrowPadding, sticky, disableAnchorTracking, collisionAvoidance, style. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing required inputs | Resilience & Error Handling | 17% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'anchor', 'className', 'render', 'side', 'style', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 62912 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Dependency weight | Performance | 54% | The component delivers 85.7 KB of code from outside its repository, most of it from @floating-ui/core, @floating-ui/dom, @floating-ui/react-dom. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Compressed bundle size | Performance | 54% | Gzipped bundle is 9782 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Lint violations | Code Quality | 55% | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `menu/positioner/MenuPositioner.mjs:32` | `no-unused-vars` | error | Variable 'className' is declared but never used. Unused variables should start with a '_'. |
| `menu/positioner/MenuPositioner.mjs:33` | `no-unused-vars` | error | Variable 'render' is declared but never used. Unused variables should start with a '_'. |
| `menu/positioner/MenuPositioner.mjs:44` | `no-unused-vars` | error | Variable 'style' is declared but never used. Unused variables should start with a '_'. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
MenuPositionerContext.Provider  text from computed
├─ InternalBackdrop             when shouldRenderBackdrop is true
└─ FloatingNode
   └─ CompositeList             text from prop
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| CompositeList | `../../internals/composite/list/CompositeList.mjs` | _not audited_ |
| FloatingNode | `../../floating-ui-react/index.mjs` | _not audited_ |
| [InternalBackdrop](base-ui-react-internalbackdrop.md) | `../../utils/InternalBackdrop.mjs` | 66.3 |
| MenuPositionerContext.Provider | `./MenuPositionerContext.mjs` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title MenuPositioner
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    MenuPositioner: [0.93, 0.50] radius: 8, color: #1a7f37
    PreviewCardPositioner: [0.82, 0.85]
    NavigationMenuPositioner: [0.63, 0.90]
    TooltipPositioner: [0.60, 0.85]
    SelectPositioner: [0.49, 0.31]
    PopoverPositioner: [0.48, 0.66]
    ComboboxPositioner: [0.42, 0.49]
    Menubar: [0.10, 0.81]
    Welcome: [0.08, 0.72]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.05 | 1 | [PreviewCardPositioner](base-ui-react-previewcardpositioner.md) |
| 0.08 | 1 | [NavigationMenuPositioner](base-ui-react-navigationmenupositioner.md) |
| 0.08 | 1 | [TooltipPositioner](base-ui-react-tooltippositioner.md) |
| 0.09 | 1 | [SelectPositioner](base-ui-react-selectpositioner.md) |
| 0.09 | 1 | [PopoverPositioner](base-ui-react-popoverpositioner.md) |
| 0.10 | 1 | [ComboboxPositioner](base-ui-react-comboboxpositioner.md) |
| 0.14 | 1 | [Menubar](base-ui-react-menubar.md) |
| 0.14 | 1 | [Welcome](../ant-design-x/ant-design-x-welcome.md) |
| 0.15 | 1 | [ForwardSystemBubble](../ant-design-x/ant-design-x-forwardsystembubble.md) |
| 0.16 | 1 | [ForwardDividerBubble](../ant-design-x/ant-design-x-forwarddividerbubble.md) |
| 0.16 | 1 | [Tour](../ant-design-ant-design/antd-tour.md) |
| 0.18 | 1 | [ToolbarRoot](base-ui-react-toolbarroot.md) |
| 0.19 | 1 | [ToolbarButton](base-ui-react-toolbarbutton.md) |
| 0.20 | 1 | [TabsList](base-ui-react-tabslist.md) |
| 0.20 | 1 | [ScrollAreaScrollbar](base-ui-react-scrollareascrollbar.md) |
| 0.20 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.20 | 2 | [NavigationMenuLink](base-ui-react-navigationmenulink.md), [ToolbarInput](base-ui-react-toolbarinput.md) |
| 0.21 | 1 | [SelectItem](base-ui-react-selectitem.md) |
| 0.21 | 1 | [FieldItem](base-ui-react-fielditem.md) |
| 0.21 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.21 | 1 | [PopperLayerForceMount](../huntabyte-bits-ui/bits-ui-popperlayerforcemount.md) |
| 0.22 | 2 | [FieldsetRoot](base-ui-react-fieldsetroot.md), [ToolbarGroup](base-ui-react-toolbargroup.md) |
| 0.22 | 1 | [NumberFieldScrubArea](base-ui-react-numberfieldscrubarea.md) |
| 0.22 | 1 | [ScrollAreaRoot](base-ui-react-scrollarearoot.md) |
| 0.22 | 1 | [ComboboxGroup](base-ui-react-comboboxgroup.md) |
| 0.23 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.23 | 2 | [MeterRoot](base-ui-react-meterroot.md), [ProgressRoot](base-ui-react-progressroot.md) |
| 0.23 | 1 | [ComboboxChips](base-ui-react-comboboxchips.md) |
| 0.23 | 1 | [ComboboxPopup](base-ui-react-comboboxpopup.md) |
| 0.23 | 1 | [MenuPopupPlain](base-ui-react-menupopupplain.md) |
| 0.23 | 1 | [Content](../react-component-dialog/rc-component-dialog-content.md) |
| 0.23 | 1 | [PopoverPopup](base-ui-react-popoverpopup.md) |
| 0.23 | 1 | [FloatingLayerContent](../huntabyte-bits-ui/bits-ui-floatinglayercontent.md) |
| 0.24 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.24 | 1 | [NavigationMenuList](base-ui-react-navigationmenulist.md) |
| 0.24 | 2 | [AvatarRoot](base-ui-react-avatarroot.md), [ComboboxChip](base-ui-react-comboboxchip.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `menu/positioner/MenuPositioner.mjs`
- Read on 2026-12-02
- Fingerprint `933b7859cc4b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
