---
component: leboncoin/spark-web#packages/components/src/file-upload/FileUploadPreviewImage.tsx:FileUpload.PreviewImage
name: FileUpload.PreviewImage
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 81.16
dimensions:
  accessibility: 1
  api-design: 0.75
  code-quality: 0.9626
  composition: 1
  dependencies: 0.6354
  documentation: 0.6875
  i18n: 0.5
  performance: 0.7385
  resilience: 0.3333
  security: 0.8696
  testing: 0.78
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - input-naming
  - null-tolerance
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - validated-urls
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/drawer/DrawerBody.tsx:Drawer.Body
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxEmpty.tsx:Combobox.Empty
  - leboncoin/spark-web#packages/components/src/alert-dialog/AlertDialogBody.tsx:AlertDialog.Body
  - leboncoin/spark-web#packages/components/src/dialog/DialogBody.tsx:Dialog.Body
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxTrigger.tsx:Combobox.Trigger
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 311d748976d1
---

# FileUpload.PreviewImage

[← all components](../../README.md) · 81.2 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title FileUpload.PreviewImage
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["FileUpload.PreviewImage"]{1.000, 1.000, 0.750, 0.688, 0.780, 0.739, 0.963, 0.635, 0.500, 0.333, 1.000, 1.000, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 75% |
| Documentation | 0.10 | 70% | 5 of 7 | 69%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 78% |
| Performance | 0.05 | 60% | 3 of 5 | 74% |
| Code Quality | 0.08 | 70% | 8 of 8 | 96% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 50% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 33%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Missing optional inputs | Resilience & Error Handling | 33% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Input documentation | Documentation | 50% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref, className. |
| Input naming | API Design | 50% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: fallback (slot). |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/components/src/file-upload/FileUploadPreviewImage.tsx:33` | `react/set-state-in-effect` | error | Calling setState synchronously within an effect can trigger cascading renders |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div     text from computed
├─ img
└─ div  text from prop  ·  when imageLoaded is false
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title FileUpload.PreviewImage
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FileUpload.PreviewImage: [0.93, 0.50] radius: 8, color: #1a7f37
    Drawer.Body: [0.82, 0.38]
    Combobox.Empty: [0.64, 0.35]
    AlertDialog.Body +1 tied: [0.60, 0.45]
    Combobox.Trigger: [0.37, 0.10]
    Combobox.Label +1 tied: [0.37, 0.34]
    Dropdown.Divider: [0.08, 0.34]
    Combobox.Group +2 tied: [0.08, 0.36]
    SegmentedGauge.Track: [0.08, 0.40]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.14 | 1 | [Drawer.Body](spark-ui-components-drawer-body.md) |
| 0.16 | 1 | [Combobox.Empty](spark-ui-components-combobox-empty.md) |
| 0.16 | 2 | [AlertDialog.Body](spark-ui-components-alertdialog-body.md), [Dialog.Body](spark-ui-components-dialog-body.md) |
| 0.19 | 1 | [Combobox.Trigger](spark-ui-components-combobox-trigger.md) |
| 0.19 | 2 | [Combobox.Label](spark-ui-components-combobox-label.md), [Dropdown.Label](spark-ui-components-dropdown-label.md) |
| 0.22 | 1 | [Dropdown.Divider](spark-ui-components-dropdown-divider.md) |
| 0.22 | 3 | [Combobox.Group](spark-ui-components-combobox-group.md), [Dropdown.Group](spark-ui-components-dropdown-group.md), [Select.Group](spark-ui-components-select-group.md) |
| 0.22 | 1 | [SegmentedGauge.Track](spark-ui-components-segmentedgauge-track.md) |
| 0.22 | 1 | [FileUpload.Trigger](spark-ui-components-fileupload-trigger.md) |
| 0.23 | 1 | [Select.Trigger](spark-ui-components-select-trigger.md) |
| 0.23 | 2 | [InputGroup.LeadingAddon](spark-ui-components-inputgroup-leadingaddon.md), [InputGroup.TrailingAddon](spark-ui-components-inputgroup-trailingaddon.md) |
| 0.23 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.24 | 1 | [Popover.Header](spark-ui-components-popover-header.md) |
| 0.24 | 2 | [FormField.Label](spark-ui-components-formfield-label.md), [Slider.Label](spark-ui-components-slider-label.md) |
| 0.24 | 1 | [Carousel.Slides](spark-ui-components-carousel-slides.md) |
| 0.24 | 1 | [Avatar.Placeholder](spark-ui-components-avatar-placeholder.md) |
| 0.25 | 1 | [SegmentedGauge.Segment](spark-ui-components-segmentedgauge-segment.md) |
| 0.25 | 1 | [Dropdown.Items](spark-ui-components-dropdown-items.md) |
| 0.25 | 5 | [AlertDialog.Footer](spark-ui-components-alertdialog-footer.md), [AlertDialog.Header](spark-ui-components-alertdialog-header.md), [Dialog.Footer](spark-ui-components-dialog-footer.md), [Dialog.Header](spark-ui-components-dialog-header.md), [Drawer.Header](spark-ui-components-drawer-header.md) |
| 0.25 | 1 | [Switch](spark-ui-components-switch.md) |
| 0.25 | 1 | [Icon](spark-ui-components-icon.md) |
| 0.25 | 1 | [Carousel.Controls](spark-ui-components-carousel-controls.md) |
| 0.26 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.26 | 2 | [Slider.MaxValue](spark-ui-components-slider-maxvalue.md), [Slider.MinValue](spark-ui-components-slider-minvalue.md) |
| 0.26 | 1 | [CircularMeter.Content](spark-ui-components-circularmeter-content.md) |
| 0.26 | 1 | [TabsIndicator](../mui-base-ui/base-ui-react-tabsindicator.md) |
| 0.26 | 1 | [Stepper.Input](spark-ui-components-stepper-input.md) |
| 0.27 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.27 | 1 | [Carousel.PagePicker](spark-ui-components-carousel-pagepicker.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/file-upload/FileUploadPreviewImage.tsx`
- Read on 2026-12-02
- Fingerprint `311d748976d1`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
