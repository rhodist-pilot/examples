---
component: leboncoin/spark-web#packages/components/src/meter/Meter.tsx:Meter
name: Meter
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 83.21
dimensions:
  accessibility: 1
  api-design: 0.8889
  code-quality: 0.9099
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.7292
  i18n: 1
  performance: 0.697
  resilience: 0.3333
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/circular-meter/CircularMeter.tsx:CircularMeter
  - leboncoin/spark-web#packages/components/src/tabs/Tabs.tsx:Tabs
  - leboncoin/spark-web#packages/components/src/progress/Progress.tsx:Progress
  - leboncoin/spark-web#packages/components/src/form-field/FormField.tsx:FormField
  - leboncoin/spark-web#packages/components/src/divider/Divider.tsx:Divider
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: f57edea36901
---

# Meter

[← all components](../../README.md) · 83.2 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Meter
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Meter"]{1.000, 1.000, 0.889, 0.729, 0.700, 0.697, 0.910, 0.635, 1.000, 0.333, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 89% |
| Documentation | 0.10 | 70% | 5 of 7 | 73% |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 7 of 8 | 91% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 33%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Input defaults | API Design | 33% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 33% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input documentation | Documentation | 67% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/components/src/meter/Meter.stories.tsx:37` | `react/jsx-key` | error | Missing "key" prop for element in iterator. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
MeterContext
└─ BaseMeter.Root  text from prop  ·  aria-labelledby="(dynamic)"
   └─ children     text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| BaseMeter.Root | `@base-ui/react/meter` | _not audited_ |
| MeterContext | `./MeterContext` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Meter
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Meter: [0.93, 0.50] radius: 8, color: #1a7f37
    CircularMeter: [0.82, 0.56]
    Tabs: [0.27, 0.57]
    Progress: [0.24, 0.36]
    FormField: [0.21, 0.57]
    Divider: [0.14, 0.63]
    Accordion.ItemTrigger: [0.09, 0.43]
    InputGroup: [0.08, 0.10]
    Card: [0.08, 0.59]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.05 | 1 | [CircularMeter](spark-ui-components-circularmeter.md) |
| 0.18 | 1 | [Tabs](spark-ui-components-tabs.md) |
| 0.19 | 1 | [Progress](spark-ui-components-progress.md) |
| 0.20 | 1 | [FormField](spark-ui-components-formfield.md) |
| 0.22 | 1 | [Divider](spark-ui-components-divider.md) |
| 0.23 | 1 | [Accordion.ItemTrigger](spark-ui-components-accordion-itemtrigger.md) |
| 0.23 | 1 | [InputGroup](spark-ui-components-inputgroup.md) |
| 0.23 | 1 | [Card](spark-ui-components-card.md) |
| 0.24 | 1 | [Label](spark-ui-components-label.md) |
| 0.25 | 1 | [Accordion.ItemHeader](spark-ui-components-accordion-itemheader.md) |
| 0.25 | 1 | [Layout](../ant-design-ant-design/antd-layout.md) |
| 0.25 | 1 | [Popover.Content](spark-ui-components-popover-content.md) |
| 0.25 | 2 | [Menu.CheckboxItem](spark-ui-components-menu-checkboxitem.md), [Menu.RadioItem](spark-ui-components-menu-radioitem.md) |
| 0.25 | 1 | [FormField.StateMessage](spark-ui-components-formfield-statemessage.md) |
| 0.26 | 2 | [Popover.Anchor](spark-ui-components-popover-anchor.md), [Popover.Trigger](spark-ui-components-popover-trigger.md) |
| 0.26 | 13 | [Accordion.Item](spark-ui-components-accordion-item.md), [Accordion.ItemContent](spark-ui-components-accordion-itemcontent.md), [AlertDialog.Action](spark-ui-components-alertdialog-action.md), [AlertDialog.Cancel](spark-ui-components-alertdialog-cancel.md), [AlertDialog.Trigger](spark-ui-components-alertdialog-trigger.md), [Dialog.Close](spark-ui-components-dialog-close.md) and 7 more |
| 0.26 | 1 | [Popover](spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.27 | 1 | [Combobox.Popover](spark-ui-components-combobox-popover.md) |
| 0.27 | 1 | [NzSpaceCompact](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzspacecompact.md) |
| 0.27 | 1 | [Pagination](spark-ui-components-pagination.md) |
| 0.27 | 1 | [Root](spark-ui-components-root.md) |
| 0.27 | 1 | [LinkBox](spark-ui-components-linkbox.md) |
| 0.28 | 1 | [Menu.SubmenuTrigger](spark-ui-components-menu-submenutrigger.md) |
| 0.28 | 1 | [RadioIndicator](spark-ui-components-radioindicator.md) |
| 0.28 | 2 | [Badge](spark-ui-components-badge.md), [Kbd](spark-ui-components-kbd.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 13. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/meter/Meter.tsx`
- Read on 2026-12-02
- Fingerprint `f57edea36901`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
