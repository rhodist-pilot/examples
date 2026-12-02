---
component: ant-design/ant-design#components/menu/index.tsx:Menu
name: Menu
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 69.91
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.8409
  composition: 0.375
  dependencies: 1
  documentation: 0.1429
  i18n: 0
  performance: 0.5
  resilience: 0
  security: 1
  testing: 0.92
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - changelog
  - component-description
  - composed-content
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - pluralization
  - simple-functions
  - style-overrides
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/table/Table.tsx:Table
  - radix-ui/primitives#packages/react/radio-group/src/radio-group.tsx:RadioGroupItem
  - radix-ui/primitives#packages/react/accordion/src/accordion.tsx:Accordion
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/menu/menu.tsx:Menu
  - radix-ui/primitives#packages/react/alert-dialog/src/alert-dialog.tsx:AlertDialog
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 56a037153f60
---

# Menu

[← all components](../../README.md) · 69.9 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Menu
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Menu"]{1.000, 0.800, 0.143, 0.920, 0.500, 0.841, 1.000, 0.000, 0.000, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 4 of 4 | 92% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 84% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: items. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Complexity | Code Quality | 40% | No function in the component is too complex to follow. | The most complex function scores 22 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
InternalMenu
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [InternalMenu](antd-internalmenu.md) | `./menu` | 70.1 |

## How it compares

```mermaid
quadrantChart
    title Menu
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Menu · antd: [0.93, 0.50] radius: 8, color: #1a7f37
    Table: [0.82, 0.90]
    RadioGroupItem: [0.36, 0.66]
    Accordion: [0.27, 0.53]
    Menu · headlessui/react: [0.25, 0.59]
    AlertDialog: [0.19, 0.54]
    Form: [0.16, 0.21]
    TextareaGroup: [0.11, 0.72]
    Transition: [0.08, 0.63]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [Table](antd-table.md) |
| 0.21 | 1 | [RadioGroupItem](../radix-ui-primitives/radix-ui-react-radio-group-radiogroupitem.md) |
| 0.22 | 1 | [Accordion](../radix-ui-primitives/radix-ui-react-accordion-accordion.md) |
| 0.22 | 1 | [Menu · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-menu.md) |
| 0.22 | 1 | [AlertDialog](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialog.md) |
| 0.22 | 1 | [Form](../ant-design-compatible/ant-design-compatible-form.md) |
| 0.23 | 1 | [TextareaGroup](../leboncoin-spark-web/spark-ui-components-textareagroup.md) |
| 0.23 | 1 | [Transition](../tailwindlabs-headlessui/headlessui-react-transition.md) |
| 0.24 | 3 | [ContextMenuSub](../radix-ui-primitives/radix-ui-react-context-menu-contextmenusub.md), [DropdownMenuSub](../radix-ui-primitives/radix-ui-react-dropdown-menu-dropdownmenusub.md), [MenubarSub](../radix-ui-primitives/radix-ui-react-menubar-menubarsub.md) |
| 0.24 | 1 | [Collapsible](../radix-ui-primitives/radix-ui-react-collapsible-collapsible.md) |
| 0.24 | 3 | [ContextMenu](../radix-ui-primitives/radix-ui-react-context-menu-contextmenu.md), [DropdownMenu](../radix-ui-primitives/radix-ui-react-dropdown-menu-dropdownmenu.md), [HoverCard](../radix-ui-primitives/radix-ui-react-hover-card-hovercard.md) |
| 0.24 | 1 | [NzResizeHandles](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzresizehandles.md) |
| 0.24 | 1 | [NzTreeView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-components-tree-view-tree-view-nztreeview.md) |
| 0.24 | 1 | [Typography](antd-typography.md) |
| 0.24 | 1 | [Legend](../tailwindlabs-headlessui/headlessui-react-legend.md) |
| 0.24 | 1 | [MenuSection](../tailwindlabs-headlessui/headlessui-react-menusection.md) |
| 0.25 | 1 | [ToggleGroupItem](../radix-ui-primitives/radix-ui-react-toggle-group-togglegroupitem.md) |
| 0.25 | 1 | [SliderThumb](../radix-ui-primitives/radix-ui-react-slider-sliderthumb.md) |
| 0.25 | 1 | [Tooltip · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-tooltip.md) |
| 0.25 | 1 | [Tooltip · @radix-ui/react-tooltip](../radix-ui-primitives/radix-ui-react-tooltip-tooltip.md) |
| 0.25 | 1 | [Menu · @radix-ui/react-menu](../radix-ui-primitives/radix-ui-react-menu-menu.md) |
| 0.25 | 1 | [Portal](../tailwindlabs-headlessui/headlessui-react-portal.md) |
| 0.25 | 1 | [Dialog · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-dialog.md) |
| 0.25 | 1 | [MenuSub](../radix-ui-primitives/radix-ui-react-menu-menusub.md) |
| 0.25 | 1 | [CommonGroup](../leboncoin-spark-ios/sparkcomponentselectioncontrols-commongroup.md) |
| 0.25 | 1 | [PopoverGroup](../tailwindlabs-headlessui/headlessui-react-popovergroup.md) |
| 0.26 | 1 | [Avatar](../radix-ui-primitives/radix-ui-react-avatar-avatar.md) |
| 0.26 | 1 | [RovingFocusGroup](../radix-ui-primitives/radix-ui-react-roving-focus-rovingfocusgroup.md) |
| 0.26 | 1 | [Dialog · @radix-ui/react-dialog](../radix-ui-primitives/radix-ui-react-dialog-dialog.md) |
| 0.26 | 1 | [Table.Body](../leboncoin-spark-web/spark-ui-components-table-body.md) |
| 0.26 | 3 | [Checkbox](../radix-ui-primitives/radix-ui-react-checkbox-checkbox.md), [Radio](../radix-ui-primitives/radix-ui-react-radio-group-radio.md), [Switch](../radix-ui-primitives/radix-ui-react-switch-switch.md) |
| 0.26 | 1 | [Toolbar](../radix-ui-primitives/radix-ui-react-toolbar-toolbar.md) |
| 0.26 | 1 | [SwitchGroup](../tailwindlabs-headlessui/headlessui-react-switchgroup.md) |
| 0.27 | 1 | [Tabs](../radix-ui-primitives/radix-ui-react-tabs-tabs.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/menu/index.tsx`
- Read on 2026-12-02
- Fingerprint `56a037153f60`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
