---
component: leboncoin/spark-web#packages/components/src/combobox/ComboboxTrigger.tsx:Combobox.Trigger
name: Combobox.Trigger
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 70.6
dimensions:
  accessibility: 0.3333
  api-design: 0.8333
  code-quality: 0.8389
  composition: 1
  dependencies: 0.6354
  documentation: 0.5625
  i18n: 1
  performance: 0.5775
  resilience: 0
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - keyboard-operability
  - null-tolerance
  - peer-dependency-correctness
  - semantic-elements
  - small-bundle
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxEmpty.tsx:Combobox.Empty
  - leboncoin/spark-web#packages/components/src/file-upload/FileUploadPreviewImage.tsx:FileUpload.PreviewImage
  - leboncoin/spark-web#packages/components/src/drawer/DrawerBody.tsx:Drawer.Body
  - leboncoin/spark-web#packages/components/src/select/SelectTrigger.tsx:Select.Trigger
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxLabel.tsx:Combobox.Label
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: c11dcabaaea6
---

# Combobox.Trigger

[← all components](../../README.md) · 70.6 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Combobox.Trigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Combobox.Trigger"]{0.333, 1.000, 0.833, 0.563, 0.800, 0.578, 0.839, 0.635, 1.000, 0.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 3 | 33%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 58%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 84% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, children, ref. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Bundle size | Performance | 56% | The component's built code stays within the organization's budget for its category. | Raw bundle is 57639 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/components/src/combobox/ComboboxTrigger.tsx:63` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'ctx' |
| `packages/components/src/combobox/ComboboxTrigger.tsx:67` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'scrollToRight' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 4 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
└─ PopoverAnchor
   └─ div         text from prop
      └─ div      text from prop
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **div** — \<div> is made interactive but has no role. A built-in element such as a button tells assistive technology what it is without one.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Fragment](../sveltejs-svelte/svelte-fragment.md) | `react` | 55.4 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Combobox](../huntabyte-bits-ui/docs-combobox.md) | 52.9 |
| [ComboboxDemo](../huntabyte-bits-ui/docs-comboboxdemo.md) | 53.9 |
| [ComboboxDemoAutoScrollDelay](../huntabyte-bits-ui/docs-comboboxdemoautoscrolldelay.md) | 53.9 |
| [ComboboxDemoTransition](../huntabyte-bits-ui/docs-comboboxdemotransition.md) | 53.9 |
| [A11yCombobox](spark-a11ycombobox.md) | 56.6 |
| [ComboboxWithinDialog](spark-comboboxwithindialog.md) | 63.1 |
| [SsrIdsTest](../huntabyte-bits-ui/bits-ui-ssridstest.md) | 65.5 |
| [ComboboxForceMountTest](../sveltejs-kit/tests-comboboxforcemounttest.md) | 67.7 |
| [ComboboxMultiTest](../sveltejs-kit/tests-comboboxmultitest.md) | 68.0 |
| [ComboboxTest](../sveltejs-kit/tests-comboboxtest.md) | 68.7 |
| [ComboboxFieldsetDisabledTest](../sveltejs-kit/tests-comboboxfieldsetdisabledtest.md) | 70.8 |
| [ComboboxTriggerInputTest](../sveltejs-kit/tests-comboboxtriggerinputtest.md) | 76.0 |

## How it compares

```mermaid
quadrantChart
    title Combobox.Trigger
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Combobox.Trigger: [0.93, 0.50] radius: 8, color: #1a7f37
    Combobox.Empty: [0.82, 0.73]
    FileUpload.PreviewImage: [0.69, 0.88]
    Drawer.Body: [0.60, 0.77]
    Select.Trigger: [0.51, 0.75]
    Combobox.Label +1 tied: [0.45, 0.72]
    AlertDialog.Body +1 tied: [0.32, 0.83]
    Combobox.Group +2 tied: [0.23, 0.75]
    FileUpload.Trigger: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.18 | 1 | [Combobox.Empty](spark-ui-components-combobox-empty.md) |
| 0.19 | 1 | [FileUpload.PreviewImage](spark-ui-components-fileupload-previewimage.md) |
| 0.20 | 1 | [Drawer.Body](spark-ui-components-drawer-body.md) |
| 0.20 | 1 | [Select.Trigger](spark-ui-components-select-trigger.md) |
| 0.21 | 2 | [Combobox.Label](spark-ui-components-combobox-label.md), [Dropdown.Label](spark-ui-components-dropdown-label.md) |
| 0.22 | 2 | [AlertDialog.Body](spark-ui-components-alertdialog-body.md), [Dialog.Body](spark-ui-components-dialog-body.md) |
| 0.22 | 3 | [Combobox.Group](spark-ui-components-combobox-group.md), [Dropdown.Group](spark-ui-components-dropdown-group.md), [Select.Group](spark-ui-components-select-group.md) |
| 0.23 | 1 | [FileUpload.Trigger](spark-ui-components-fileupload-trigger.md) |
| 0.24 | 2 | [FormField.Label](spark-ui-components-formfield-label.md), [Slider.Label](spark-ui-components-slider-label.md) |
| 0.24 | 2 | [InputGroup.LeadingAddon](spark-ui-components-inputgroup-leadingaddon.md), [InputGroup.TrailingAddon](spark-ui-components-inputgroup-trailingaddon.md) |
| 0.24 | 1 | [Dropdown.Divider](spark-ui-components-dropdown-divider.md) |
| 0.26 | 1 | [AccessibleIcon](../radix-ui-primitives/radix-ui-react-accessible-icon-accessibleicon.md) |
| 0.26 | 1 | [Icon](spark-ui-components-icon.md) |
| 0.26 | 1 | [SegmentedGauge.Track](spark-ui-components-segmentedgauge-track.md) |
| 0.26 | 1 | [Dropdown.Trigger](spark-ui-components-dropdown-trigger.md) |
| 0.27 | 1 | [Carousel.Slides](spark-ui-components-carousel-slides.md) |
| 0.27 | 1 | [Stepper.Input](spark-ui-components-stepper-input.md) |
| 0.27 | 1 | [Tabs.Trigger](spark-ui-components-tabs-trigger.md) |
| 0.27 | 1 | [Skeleton.Node](../ant-design-ant-design/antd-skeleton-node.md) |
| 0.28 | 1 | [Popover.Header](spark-ui-components-popover-header.md) |
| 0.28 | 2 | [Slider.MaxValue](spark-ui-components-slider-maxvalue.md), [Slider.MinValue](spark-ui-components-slider-minvalue.md) |
| 0.28 | 1 | [Carousel.PagePicker](spark-ui-components-carousel-pagepicker.md) |
| 0.28 | 1 | [Field](../acme-design-system/fixture-feature-react-composition-field.md) |
| 0.28 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md) |
| 0.28 | 1 | [Slider.Thumb](spark-ui-components-slider-thumb.md) |
| 0.28 | 1 | [Combobox.Popover](spark-ui-components-combobox-popover.md) |
| 0.28 | 1 | [SingleContent](../react-component-select/rc-component-select-singlecontent.md) |
| 0.28 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.28 | 1 | [Dropdown.Items](spark-ui-components-dropdown-items.md) |
| 0.28 | 3 | [AlertDialog.Footer](spark-ui-components-alertdialog-footer.md), [AlertDialog.Header](spark-ui-components-alertdialog-header.md), [Dialog.Footer](spark-ui-components-dialog-footer.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/combobox/ComboboxTrigger.tsx`
- Read on 2026-12-02
- Fingerprint `c11dcabaaea6`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
