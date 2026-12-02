---
component: leboncoin/spark-web#packages/components/src/select/SelectItems.tsx:Select.Items
name: Select.Items
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 77.36
dimensions:
  accessibility: 0.9048
  api-design: 0.6
  code-quality: 1
  composition: 0.8
  dependencies: 0.6354
  documentation: 0.5625
  i18n: 1
  performance: 0.697
  resilience: 0
  security: 1
  testing: 0.7692
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - focus-management
  - form-integration
  - input-documentation
  - peer-dependency-correctness
  - required-input-defaults
  - small-dependency-tree
  - tree-shakability
  - typed-inputs
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/scrolling-list/ScrollingListSkipButton.tsx:ScrollingList.SkipButton
  - leboncoin/spark-web#packages/components/src/slider/SliderThumb.tsx:Slider.Thumb
  - leboncoin/spark-web#packages/components/src/circular-meter/CircularMeterLabel.tsx:CircularMeter.Label
  - leboncoin/spark-web#packages/components/src/meter/MeterLabel.tsx:Meter.Label
  - leboncoin/spark-web#packages/components/src/progress/ProgressLabel.tsx:Progress.Label
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 8278c131304a
---

# Select.Items

[← all components](../../README.md) · 77.4 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Select.Items
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Select.Items"]{0.905, 1.000, 0.600, 0.563, 0.769, 0.697, 1.000, 0.635, 1.000, 0.000, 0.800, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 7 | 90% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 4 | 80% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Focus management | Accessibility | 0% | A component that shows and hides content moves focus into it when it opens, keeps focus inside while it is open, and returns focus when it closes. | Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, className, ref. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'children', 'className', 'ref', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: children, className, ref. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
select       text from prop  ·  aria-labelledby="(dynamic)"
└─ children  text from prop  ·  slot: default
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [A11ySelect](spark-a11yselect.md) | 54.5 |

## How it compares

```mermaid
quadrantChart
    title Select.Items
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Select.Items: [0.93, 0.50] radius: 8, color: #1a7f37
    ScrollingList.SkipButton: [0.82, 0.31]
    Slider.Thumb: [0.56, 0.59]
    CircularMeter.Label: [0.51, 0.32]
    Meter.Label +1 tied: [0.34, 0.32]
    Button · playground-vue: [0.15, 0.10]
    Table.BulkBarClearButton +1 tied: [0.10, 0.45]
    Dropdown.Popover: [0.09, 0.57]
    Dialog.CloseButton +1 tied: [0.08, 0.89]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 1 | [ScrollingList.SkipButton](spark-ui-components-scrollinglist-skipbutton.md) |
| 0.33 | 1 | [Slider.Thumb](spark-ui-components-slider-thumb.md) |
| 0.33 | 1 | [CircularMeter.Label](spark-ui-components-circularmeter-label.md) |
| 0.34 | 2 | [Meter.Label](spark-ui-components-meter-label.md), [Progress.Label](spark-ui-components-progress-label.md) |
| 0.34 | 1 | [Button · playground-vue](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.34 | 2 | [Table.BulkBarClearButton](spark-ui-components-table-bulkbarclearbutton.md), [Table.BulkBarSelectAllButton](spark-ui-components-table-bulkbarselectallbutton.md) |
| 0.34 | 1 | [Dropdown.Popover](spark-ui-components-dropdown-popover.md) |
| 0.34 | 2 | [Dialog.CloseButton](spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](spark-ui-components-drawer-closebutton.md) |
| 0.35 | 2 | [FileUpload.ItemDeleteTrigger](spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.35 | 1 | [IconButton](spark-ui-components-iconbutton.md) |
| 0.36 | 1 | [AlertDialogProvider](spark-ui-components-alertdialogprovider.md) |
| 0.36 | 1 | [FileUpload.Dropzone](spark-ui-components-fileupload-dropzone.md) |
| 0.36 | 1 | [ContextMenuTrigger](../huntabyte-bits-ui/bits-ui-contextmenutrigger.md) |
| 0.36 | 1 | [Breadcrumb.CurrentPage](spark-ui-components-breadcrumb-currentpage.md) |
| 0.36 | 1 | [A](../huntabyte-bits-ui/docs-a.md) |
| 0.36 | 1 | [ActionButton](../ant-design-x/ant-design-x-actionbutton.md) |
| 0.36 | 1 | [MobileLink](../huntabyte-bits-ui/docs-mobilelink.md) |
| 0.36 | 1 | [MenuItem](../acme-design-system/fixture-feature-barrel-compound-menuitem.md) |
| 0.36 | 1 | [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) |
| 0.36 | 2 | [Stepper.DecrementButton](spark-ui-components-stepper-decrementbutton.md), [Stepper.IncrementButton](spark-ui-components-stepper-incrementbutton.md) |
| 0.36 | 1 | [InputIcon](spark-ui-components-inputicon.md) |
| 0.36 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.36 | 2 | [CircularMeter.Value](spark-ui-components-circularmeter-value.md), [Progress.Value](spark-ui-components-progress-value.md) |
| 0.36 | 1 | [Button · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) |
| 0.36 | 2 | [MenubarTrigger](../huntabyte-bits-ui/bits-ui-menubartrigger.md), [SelectTrigger](../huntabyte-bits-ui/bits-ui-selecttrigger.md) |
| 0.36 | 1 | [CircularMeter.Content](spark-ui-components-circularmeter-content.md) |
| 0.37 | 1 | [MenuSubTrigger](../huntabyte-bits-ui/bits-ui-menusubtrigger.md) |
| 0.37 | 6 | [CommandGroupHeading](../huntabyte-bits-ui/bits-ui-commandgroupheading.md), [CommandViewport](../huntabyte-bits-ui/bits-ui-commandviewport.md), [DateFieldLabel](../huntabyte-bits-ui/bits-ui-datefieldlabel.md), [DatePickerCalendar](../huntabyte-bits-ui/bits-ui-datepickercalendar.md), [DateRangePickerCalendar](../huntabyte-bits-ui/bits-ui-daterangepickercalendar.md), [DialogDescription](../huntabyte-bits-ui/bits-ui-dialogdescription.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/select/SelectItems.tsx`
- Read on 2026-12-02
- Fingerprint `8278c131304a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
