---
component: leboncoin/spark-web#packages/components/src/tabs/TabsList.tsx:Tabs.List
name: Tabs.List
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 82.67
dimensions:
  accessibility: 0.75
  api-design: 0.9524
  code-quality: 0.7757
  composition: 1
  dependencies: 0.6354
  documentation: 0.6875
  i18n: 0.5
  performance: 0.6795
  resilience: 1
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - keyboard-operability
  - peer-dependency-correctness
  - simple-functions
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxTrigger.tsx:Combobox.Trigger
  - leboncoin/spark-web#packages/components/src/tabs/TabsTrigger.tsx:Tabs.Trigger
  - leboncoin/spark-web#packages/components/src/accordion/AccordionItemTrigger.tsx:Accordion.ItemTrigger
  - leboncoin/spark-web#packages/components/src/input/InputLeadingAddon.tsx:InputGroup.LeadingAddon
  - leboncoin/spark-web#packages/components/src/input/InputTrailingAddon.tsx:InputGroup.TrailingAddon
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 1b0ced62dab5
---

# Tabs.List

[← all components](../../README.md) · 82.7 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Tabs.List
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Tabs.List"]{0.750, 1.000, 0.952, 0.688, 0.831, 0.679, 0.776, 0.635, 0.500, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 4 | 75%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 95% |
| Documentation | 0.10 | 70% | 5 of 7 | 69%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 68% |
| Code Quality | 0.08 | 70% | 6 of 8 | 78% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 50% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Complexity | Code Quality | 35% | No function in the component is too complex to follow. | The most complex function scores 23 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input documentation | Documentation | 50% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, ref. |
| Input defaults | API Design | 67% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/components/src/tabs/TabsList.tsx:69` | `react/set-state-in-effect` | error | Calling setState synchronously within an effect can trigger cascading renders |
| `packages/components/src/tabs/TabsList.tsx:102` | `unicorn/no-invalid-remove-event-listener` | error | Invalid `removeEventListener` call. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

8 elements, nested 4 deep: 2 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div                          text from computed
├─ Button                    name "Scroll left"  ·  when arrows.prev is not 'hidden'  ·  aria-label="Scroll left"
│  └─ Icon
│     └─ ArrowVerticalLeft
├─ BaseTabs.List             text from prop
└─ Button                    name "Scroll right"  ·  when arrows.next is not 'hidden'  ·  aria-label="Scroll right"
   └─ Icon
      └─ ArrowVerticalRight
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [ArrowVerticalLeft](spark-ui-icons-arrowverticalleft.md) | `@spark-ui/icons/ArrowVerticalLeft` | 61.9 |
| [ArrowVerticalRight](spark-ui-icons-arrowverticalright.md) | `@spark-ui/icons/ArrowVerticalRight` | 61.9 |
| BaseTabs.List | `@base-ui/react/tabs` | _not audited_ |
| [Button](spark-ui-components-button.md) | `../button` | 86.2 |
| [Icon](spark-ui-components-icon.md) | `../icon` | 79.0 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [A11yTabs](spark-a11ytabs.md) | 51.1 |
| [CardAir](../huntabyte-bits-ui/docs-cardair.md) | 52.1 |
| [TabsDemo](../huntabyte-bits-ui/docs-tabsdemo.md) | 57.6 |
| [CardToggle](../huntabyte-bits-ui/docs-cardtoggle.md) | 58.4 |
| [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-tabs-page-page.md) | 62.9 |
| [DemoCodeTabs](../huntabyte-bits-ui/docs-democodetabs.md) | 65.3 |
| [TabsNestedTest](../sveltejs-kit/tests-tabsnestedtest.md) | 69.0 |
| [TabsTest](../sveltejs-kit/tests-tabstest.md) | 70.3 |

## How it compares

```mermaid
quadrantChart
    title Tabs.List
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Tabs.List: [0.93, 0.50] radius: 8, color: #1a7f37
    Combobox.Trigger: [0.82, 0.26]
    Tabs.Trigger: [0.63, 0.51]
    Accordion.ItemTrigger: [0.28, 0.48]
    InputGroup.LeadingAddon +1 tied: [0.25, 0.39]
    FileUpload.PreviewImage: [0.19, 0.47]
    Drawer.Body: [0.09, 0.41]
    Menu.CheckboxItem +1 tied: [0.09, 0.55]
    Button: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 1 | [Combobox.Trigger](spark-ui-components-combobox-trigger.md) |
| 0.31 | 1 | [Tabs.Trigger](spark-ui-components-tabs-trigger.md) |
| 0.34 | 1 | [Accordion.ItemTrigger](spark-ui-components-accordion-itemtrigger.md) |
| 0.34 | 2 | [InputGroup.LeadingAddon](spark-ui-components-inputgroup-leadingaddon.md), [InputGroup.TrailingAddon](spark-ui-components-inputgroup-trailingaddon.md) |
| 0.34 | 1 | [FileUpload.PreviewImage](spark-ui-components-fileupload-previewimage.md) |
| 0.35 | 1 | [Drawer.Body](spark-ui-components-drawer-body.md) |
| 0.35 | 2 | [Menu.CheckboxItem](spark-ui-components-menu-checkboxitem.md), [Menu.RadioItem](spark-ui-components-menu-radioitem.md) |
| 0.35 | 1 | [Button](../huntabyte-bits-ui/bits-ui-button.md) |
| 0.35 | 2 | [AlertDialog.Body](spark-ui-components-alertdialog-body.md), [Dialog.Body](spark-ui-components-dialog-body.md) |
| 0.35 | 1 | [SegmentedGauge.Track](spark-ui-components-segmentedgauge-track.md) |
| 0.35 | 1 | [DataTable](../tusen-ai-naive-ui/naive-ui-datatable.md) |
| 0.35 | 1 | [Dropdown.Trigger](spark-ui-components-dropdown-trigger.md) |
| 0.36 | 2 | [FormField.Label](spark-ui-components-formfield-label.md), [Slider.Label](spark-ui-components-slider-label.md) |
| 0.36 | 1 | [SegmentedGauge.Segment](spark-ui-components-segmentedgauge-segment.md) |
| 0.36 | 1 | [FocusTrap](../tailwindlabs-headlessui/playground-vue-focustrap.md) |
| 0.36 | 1 | [Breadcrumb.CurrentPage](spark-ui-components-breadcrumb-currentpage.md) |
| 0.36 | 1 | [Combobox.Empty](spark-ui-components-combobox-empty.md) |
| 0.36 | 1 | [Stepper.Input](spark-ui-components-stepper-input.md) |
| 0.36 | 1 | [DropdownMenu](../tusen-ai-naive-ui/naive-ui-dropdownmenu.md) |
| 0.36 | 1 | [Skeleton.Button](../ant-design-ant-design/antd-skeleton-button.md) |
| 0.36 | 1 | [Accordion.ItemHeader](spark-ui-components-accordion-itemheader.md) |
| 0.36 | 2 | [Combobox.Label](spark-ui-components-combobox-label.md), [Dropdown.Label](spark-ui-components-dropdown-label.md) |
| 0.36 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md) |
| 0.36 | 1 | [Skeleton.Input](../ant-design-ant-design/antd-skeleton-input.md) |
| 0.36 | 1 | [FileUpload.Trigger](spark-ui-components-fileupload-trigger.md) |
| 0.36 | 9 | [Accordion.Item](spark-ui-components-accordion-item.md), [Accordion.ItemContent](spark-ui-components-accordion-itemcontent.md), [AlertDialog.Action](spark-ui-components-alertdialog-action.md), [AlertDialog.Cancel](spark-ui-components-alertdialog-cancel.md), [AlertDialog.Trigger](spark-ui-components-alertdialog-trigger.md), [Dialog.Close](spark-ui-components-dialog-close.md) and 3 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 9. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/tabs/TabsList.tsx`
- Read on 2026-12-02
- Fingerprint `1b0ced62dab5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
