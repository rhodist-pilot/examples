---
component: leboncoin/spark-web#packages/components/src/select/SelectTrigger.tsx:Select.Trigger
name: Select.Trigger
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 77.48
dimensions:
  accessibility: null
  api-design: 0.8333
  code-quality: 0.9099
  composition: 1
  dependencies: 0.6354
  documentation: 0.5625
  i18n: 1
  performance: 0.6649
  resilience: 0
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - component-description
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
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxEmpty.tsx:Combobox.Empty
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxLabel.tsx:Combobox.Label
  - leboncoin/spark-web#packages/components/src/dropdown/DropdownLabel.tsx:Dropdown.Label
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxTrigger.tsx:Combobox.Trigger
  - leboncoin/spark-web#packages/components/src/drawer/DrawerBody.tsx:Drawer.Body
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3f97ab7dcbfd
---

# Select.Trigger

[← all components](../../README.md) · 77.5 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Select.Trigger
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Select.Trigger"]{1.000, 0.833, 0.563, 0.700, 0.665, 0.910, 0.635, 1.000, 0.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 66% |
| Code Quality | 0.08 | 70% | 7 of 8 | 91% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: aria-label, children, className, ref. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/components/src/select/SelectTrigger.tsx:33` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'setAriaLabel' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div                        text from prop
├─ span                    text from prop
│  └─ children             text from prop  ·  slot: default
└─ Icon
   └─ ArrowHorizontalDown
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [ArrowHorizontalDown](spark-ui-icons-arrowhorizontaldown.md) | `@spark-ui/icons/ArrowHorizontalDown` | 61.9 |
| [Icon](spark-ui-components-icon.md) | `../icon` | 79.0 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [SelectDemoCustomValue](../huntabyte-bits-ui/docs-selectdemocustomvalue.md) | 53.9 |
| [SelectDemo](../huntabyte-bits-ui/docs-selectdemo.md) | 53.9 |
| [SelectDemoAutoScrollDelay](../huntabyte-bits-ui/docs-selectdemoautoscrolldelay.md) | 53.9 |
| [SelectDemoMultiple](../huntabyte-bits-ui/docs-selectdemomultiple.md) | 53.9 |
| [SelectDemoTransition](../huntabyte-bits-ui/docs-selectdemotransition.md) | 53.9 |
| [SelectDemoCustom](../huntabyte-bits-ui/docs-selectdemocustom.md) | 54.4 |
| [A11ySelect](spark-a11yselect.md) | 54.5 |
| [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-select-page-page.md) | 57.6 |
| [HomeSelect](../huntabyte-bits-ui/docs-homeselect.md) | 60.6 |
| [SelectViewportTest](../sveltejs-kit/tests-selectviewporttest.md) | 67.4 |
| [SelectTest](../sveltejs-kit/tests-selecttest.md) | 68.7 |
| [SelectForceMountTest](../sveltejs-kit/tests-selectforcemounttest.md) | 69.1 |
| [SelectMultiTest](../sveltejs-kit/tests-selectmultitest.md) | 69.5 |
| [ContextMenuIntegrationTest](../sveltejs-kit/tests-contextmenuintegrationtest.md) | 70.6 |
| [SelectValueChildrenMultiTest](../sveltejs-kit/tests-selectvaluechildrenmultitest.md) | 70.7 |
| [SelectValueChildTest](../sveltejs-kit/tests-selectvaluechildtest.md) | 70.7 |
| [SelectFieldsetDisabledTest](../sveltejs-kit/tests-selectfieldsetdisabledtest.md) | 70.8 |
| [SelectValueLabelPersistSingleTest](../sveltejs-kit/tests-selectvaluelabelpersistsingletest.md) | 71.7 |
| [SelectValueLabelPersistTest](../sveltejs-kit/tests-selectvaluelabelpersisttest.md) | 71.7 |
| [SelectScrollJumpTest](../sveltejs-kit/tests-selectscrolljumptest.md) | 72.6 |
| [SelectSettlingContentTest](../sveltejs-kit/tests-selectsettlingcontenttest.md) | 72.6 |
| [SelectScrollButtonsTest](../sveltejs-kit/tests-selectscrollbuttonstest.md) | 73.0 |
| [ParentOutroTest](../sveltejs-kit/tests-parentoutrotest.md) | 75.3 |
| [SelectChildTriggerTest](../sveltejs-kit/tests-selectchildtriggertest.md) | 76.0 |

## How it compares

```mermaid
quadrantChart
    title Select.Trigger
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Select.Trigger: [0.93, 0.50] radius: 8, color: #1a7f37
    Combobox.Empty: [0.82, 0.48]
    Combobox.Label +1 tied: [0.62, 0.46]
    Combobox.Trigger: [0.58, 0.10]
    Drawer.Body: [0.52, 0.53]
    Field: [0.44, 0.21]
    Dropdown.Trigger: [0.40, 0.71]
    AlertDialog.Body +1 tied: [0.16, 0.64]
    Combobox.Group +2 tied: [0.08, 0.50]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 1 | [Combobox.Empty](spark-ui-components-combobox-empty.md) |
| 0.20 | 2 | [Combobox.Label](spark-ui-components-combobox-label.md), [Dropdown.Label](spark-ui-components-dropdown-label.md) |
| 0.20 | 1 | [Combobox.Trigger](spark-ui-components-combobox-trigger.md) |
| 0.21 | 1 | [Drawer.Body](spark-ui-components-drawer-body.md) |
| 0.21 | 1 | [Field](../acme-design-system/fixture-feature-react-composition-field.md) |
| 0.21 | 1 | [Dropdown.Trigger](spark-ui-components-dropdown-trigger.md) |
| 0.22 | 2 | [AlertDialog.Body](spark-ui-components-alertdialog-body.md), [Dialog.Body](spark-ui-components-dialog-body.md) |
| 0.23 | 3 | [Combobox.Group](spark-ui-components-combobox-group.md), [Dropdown.Group](spark-ui-components-dropdown-group.md), [Select.Group](spark-ui-components-select-group.md) |
| 0.23 | 1 | [FileUpload.PreviewImage](spark-ui-components-fileupload-previewimage.md) |
| 0.23 | 1 | [Combobox.ItemText](spark-ui-components-combobox-itemtext.md) |
| 0.23 | 1 | [FileUpload.Trigger](spark-ui-components-fileupload-trigger.md) |
| 0.25 | 2 | [Combobox.ItemIndicator](spark-ui-components-combobox-itemindicator.md), [Dropdown.ItemIndicator](spark-ui-components-dropdown-itemindicator.md) |
| 0.26 | 2 | [FormField.Label](spark-ui-components-formfield-label.md), [Slider.Label](spark-ui-components-slider-label.md) |
| 0.26 | 1 | [Dropdown.ItemText](spark-ui-components-dropdown-itemtext.md) |
| 0.26 | 1 | [Dropdown.Divider](spark-ui-components-dropdown-divider.md) |
| 0.27 | 2 | [InputGroup.LeadingAddon](spark-ui-components-inputgroup-leadingaddon.md), [InputGroup.TrailingAddon](spark-ui-components-inputgroup-trailingaddon.md) |
| 0.27 | 1 | [AccessibleIcon](../radix-ui-primitives/radix-ui-react-accessible-icon-accessibleicon.md) |
| 0.27 | 1 | [Dropdown.Value](spark-ui-components-dropdown-value.md) |
| 0.27 | 1 | [LogLoader](../tusen-ai-naive-ui/naive-ui-logloader.md) |
| 0.27 | 1 | [Icon](spark-ui-components-icon.md) |
| 0.28 | 1 | [Table.Grid](spark-ui-components-table-grid.md) |
| 0.28 | 1 | [IconWrapper](../ant-design-ant-design/antd-iconwrapper.md) |
| 0.28 | 1 | [SegmentedGauge.Label](spark-ui-components-segmentedgauge-label.md) |
| 0.28 | 1 | [Table.BulkBarSelectedCount](spark-ui-components-table-bulkbarselectedcount.md) |
| 0.28 | 1 | [SegmentedGauge.Track](spark-ui-components-segmentedgauge-track.md) |
| 0.28 | 1 | [Badge.Ribbon](../ant-design-ant-design/antd-badge-ribbon.md) |
| 0.28 | 1 | [Switch](../tailwindlabs-headlessui/playground-vue-switch.md) |
| 0.28 | 2 | [Combobox.Item](spark-ui-components-combobox-item.md), [Dropdown.Item](spark-ui-components-dropdown-item.md) |
| 0.28 | 1 | [Carousel.Slides](spark-ui-components-carousel-slides.md) |
| 0.28 | 1 | [Item](../ant-design-ant-design/antd-item.md) |
| 0.28 | 1 | [Dropdown.Items](spark-ui-components-dropdown-items.md) |
| 0.28 | 1 | [AlertDialog.Footer](spark-ui-components-alertdialog-footer.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/select/SelectTrigger.tsx`
- Read on 2026-12-02
- Fingerprint `3f97ab7dcbfd`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
