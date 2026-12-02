---
component: leboncoin/spark-web#packages/components/src/accordion/Accordion.tsx:Accordion
name: Accordion
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 81.34
dimensions:
  accessibility: null
  api-design: 0.9375
  code-quality: 0.9158
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.757
  i18n: 0.8
  performance: 0.697
  resilience: 0.2778
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - peer-dependency-correctness
  - pluralization
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/toggle-group/ToggleGroup.tsx:ToggleGroup
  - leboncoin/spark-web#packages/components/src/alert-dialog/AlertDialog.tsx:AlertDialog
  - leboncoin/spark-web#packages/components/src/radio-group/RadioGroup.tsx:RadioGroup
  - leboncoin/spark-web#packages/components/src/dialog/Dialog.tsx:Dialog
  - leboncoin/spark-web#packages/components/src/drawer/Drawer.tsx:Drawer
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e5a89bf2b83c
---

# Accordion

[← all components](../../README.md) · 81.3 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Accordion
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Accordion"]{1.000, 0.938, 0.757, 0.800, 0.697, 0.916, 0.635, 0.800, 0.278, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 6 of 7 | 94% |
| Documentation | 0.10 | 70% | 6 of 7 | 76% |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 7 of 8 | 92% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 28%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
AccordionContext
└─ BaseAccordion.Root  text from prop
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| AccordionContext | — | _not audited_ |
| BaseAccordion.Root | `@base-ui/react/accordion` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Accordion
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Accordion: [0.93, 0.50] radius: 8, color: #1a7f37
    ToggleGroup: [0.82, 0.68]
    AlertDialog: [0.72, 0.50]
    RadioGroup: [0.50, 0.79]
    Dialog: [0.25, 0.23]
    Drawer: [0.22, 0.37]
    Tabs: [0.12, 0.89]
    FormField: [0.08, 0.90]
    CircularMeter: [0.08, 0.86]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [ToggleGroup](spark-ui-components-togglegroup.md) |
| 0.30 | 1 | [AlertDialog](spark-ui-components-alertdialog.md) |
| 0.32 | 1 | [RadioGroup](spark-ui-components-radiogroup.md) |
| 0.34 | 1 | [Dialog](spark-ui-components-dialog.md) |
| 0.35 | 1 | [Drawer](spark-ui-components-drawer.md) |
| 0.36 | 1 | [Tabs](spark-ui-components-tabs.md) |
| 0.36 | 1 | [FormField](spark-ui-components-formfield.md) |
| 0.36 | 1 | [CircularMeter](spark-ui-components-circularmeter.md) |
| 0.37 | 1 | [Progress](spark-ui-components-progress.md) |
| 0.37 | 1 | [Meter](spark-ui-components-meter.md) |
| 0.38 | 1 | [Divider](spark-ui-components-divider.md) |
| 0.39 | 1 | [InputGroup](spark-ui-components-inputgroup.md) |
| 0.39 | 1 | [Chip](spark-ui-components-chip.md) |
| 0.40 | 1 | [Slider](spark-ui-components-slider.md) |
| 0.40 | 1 | [ProgressTrackerView](../leboncoin-spark-ios/sparkcomponentprogresstracker-progresstrackerview.md) |
| 0.40 | 1 | [TabView](../leboncoin-spark-ios/sparkcomponenttab-tabview.md) |
| 0.40 | 1 | [RadioInput](spark-ui-components-radioinput.md) |
| 0.41 | 1 | [Tabs.Content](spark-ui-components-tabs-content.md) |
| 0.42 | 1 | [NzCollapse](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcollapse.md) |
| 0.42 | 1 | [Label](spark-ui-components-label.md) |
| 0.42 | 1 | [CheckboxGroup](spark-ui-components-checkboxgroup.md) |
| 0.43 | 1 | [NzSpaceCompact](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzspacecompact.md) |
| 0.43 | 13 | [Accordion.Item](spark-ui-components-accordion-item.md), [Accordion.ItemContent](spark-ui-components-accordion-itemcontent.md), [AlertDialog.Action](spark-ui-components-alertdialog-action.md), [AlertDialog.Cancel](spark-ui-components-alertdialog-cancel.md), [AlertDialog.Trigger](spark-ui-components-alertdialog-trigger.md), [Dialog.Close](spark-ui-components-dialog-close.md) and 7 more |
| 0.43 | 2 | [Menu.CheckboxItem](spark-ui-components-menu-checkboxitem.md), [Menu.RadioItem](spark-ui-components-menu-radioitem.md) |
| 0.43 | 1 | [RadioIndicator](spark-ui-components-radioindicator.md) |
| 0.43 | 1 | [DropdownMultipleField](spark-dropdownmultiplefield.md) |
| 0.43 | 1 | [Card](spark-ui-components-card.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 13. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/accordion/Accordion.tsx`
- Read on 2026-12-02
- Fingerprint `e5a89bf2b83c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
