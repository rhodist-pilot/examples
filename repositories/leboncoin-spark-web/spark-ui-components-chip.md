---
component: leboncoin/spark-web#packages/components/src/chip/Chip.tsx:Chip
name: Chip
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 77.97
dimensions:
  accessibility: null
  api-design: 0.8571
  code-quality: 0.7607
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.7708
  i18n: 1
  performance: 0.697
  resilience: 0
  security: 1
  testing: 0.7692
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - no-debug-output
  - null-tolerance
  - peer-dependency-correctness
  - small-dependency-tree
  - small-files
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/tabs/Tabs.tsx:Tabs
  - leboncoin/spark-web#packages/components/src/input/InputGroup.tsx:InputGroup
  - leboncoin/spark-web#packages/components/src/form-field/FormField.tsx:FormField
  - leboncoin/spark-web#packages/components/src/progress/Progress.tsx:Progress
  - leboncoin/spark-web#packages/components/src/alert-dialog/AlertDialog.tsx:AlertDialog
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: b1194d2a7388
---

# Chip

[← all components](../../README.md) · 78.0 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Chip
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Chip"]{1.000, 0.857, 0.771, 0.769, 0.697, 0.761, 0.635, 1.000, 0.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 86% |
| Documentation | 0.10 | 70% | 6 of 7 | 77% |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 5 of 8 | 76% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Debug leftovers | Code Quality | 0% | The component ships no debugging output. | Remove the 11 debug artifact(s). They pollute the console, risk leaking information, and signal unfinished work. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 6 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |
| File size | Code Quality | 53% | The component is small enough to read in one sitting. | The component is 584 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/components/src/chip/Chip.stories.tsx:298` | `no-unused-expressions` | error | Expected expression to be used |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ChipContext
└─ ChipElement  text from prop
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| ChipContext | `./useChipContext` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Chip
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Chip: [0.93, 0.50] radius: 8, color: #1a7f37
    Tabs: [0.82, 0.90]
    InputGroup: [0.77, 0.27]
    FormField: [0.72, 0.90]
    Progress: [0.65, 0.61]
    AlertDialog: [0.43, 0.69]
    CircularMeter: [0.21, 0.88]
    Meter: [0.19, 0.80]
    Label: [0.08, 0.43]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [Tabs](spark-ui-components-tabs.md) |
| 0.29 | 1 | [InputGroup](spark-ui-components-inputgroup.md) |
| 0.29 | 1 | [FormField](spark-ui-components-formfield.md) |
| 0.30 | 1 | [Progress](spark-ui-components-progress.md) |
| 0.32 | 1 | [AlertDialog](spark-ui-components-alertdialog.md) |
| 0.34 | 1 | [CircularMeter](spark-ui-components-circularmeter.md) |
| 0.34 | 1 | [Meter](spark-ui-components-meter.md) |
| 0.35 | 1 | [Label](spark-ui-components-label.md) |
| 0.35 | 1 | [ToggleGroup](spark-ui-components-togglegroup.md) |
| 0.36 | 13 | [Accordion.Item](spark-ui-components-accordion-item.md), [Accordion.ItemContent](spark-ui-components-accordion-itemcontent.md), [AlertDialog.Action](spark-ui-components-alertdialog-action.md), [AlertDialog.Cancel](spark-ui-components-alertdialog-cancel.md), [AlertDialog.Trigger](spark-ui-components-alertdialog-trigger.md), [Dialog.Close](spark-ui-components-dialog-close.md) and 7 more |
| 0.36 | 1 | [RadioIndicator](spark-ui-components-radioindicator.md) |
| 0.36 | 2 | [Menu.CheckboxItem](spark-ui-components-menu-checkboxitem.md), [Menu.RadioItem](spark-ui-components-menu-radioitem.md) |
| 0.37 | 1 | [Dialog](spark-ui-components-dialog.md) |
| 0.37 | 1 | [Card](spark-ui-components-card.md) |
| 0.37 | 1 | [Drawer](spark-ui-components-drawer.md) |
| 0.37 | 1 | [LinkBox](spark-ui-components-linkbox.md) |
| 0.37 | 1 | [Slot](spark-ui-components-slot.md) |
| 0.37 | 1 | [Root](spark-ui-components-root.md) |
| 0.37 | 2 | [Badge](spark-ui-components-badge.md), [Kbd](spark-ui-components-kbd.md) |
| 0.38 | 1 | [RadioInput](spark-ui-components-radioinput.md) |
| 0.38 | 1 | [Accordion.ItemTrigger](spark-ui-components-accordion-itemtrigger.md) |
| 0.38 | 1 | [Tabs.Content](spark-ui-components-tabs-content.md) |
| 0.38 | 1 | [Breadcrumb.Link](spark-ui-components-breadcrumb-link.md) |
| 0.38 | 1 | [Menu.SubmenuTrigger](spark-ui-components-menu-submenutrigger.md) |
| 0.39 | 1 | [Accordion](spark-ui-components-accordion.md) |
| 0.39 | 1 | [InputAddon](spark-ui-components-inputaddon.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 13. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/chip/Chip.tsx`
- Read on 2026-12-02
- Fingerprint `b1194d2a7388`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
