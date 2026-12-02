---
component: leboncoin/spark-web#packages/components/src/icon-button/IconButton.tsx:IconButton
name: IconButton
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 72.21
dimensions:
  accessibility: 0.5
  api-design: 0.8333
  code-quality: 0.9474
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.5625
  i18n: null
  performance: 0.697
  resilience: 0
  security: 1
  testing: 0.8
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
  - input-documentation
  - keyboard-operability
  - null-tolerance
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/textarea/Textarea.tsx:Textarea
  - leboncoin/spark-web#packages/components/src/file-upload/FileUploadItemDeleteTrigger.tsx:FileUpload.ItemDeleteTrigger
  - leboncoin/spark-web#packages/components/src/file-upload/FileUploadRejectedFileDeleteTrigger.tsx:FileUpload.RejectedFileDeleteTrigger
  - leboncoin/spark-web#packages/components/src/slot/Slot.tsx:Slot
  - leboncoin/spark-web#packages/components/src/badge/Badge.tsx:Badge
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: cb0977655350
---

# IconButton

[← all components](../../README.md) · 72.2 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title IconButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["IconButton"]{0.500, 1.000, 0.833, 0.563, 0.800, 0.697, 0.947, 0.635, 0.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 2 | 50%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: aria-label, ref. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Button
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Button](spark-ui-components-button.md) | `../button` | 86.2 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Carousel.NextButton](spark-ui-components-carousel-nextbutton.md) | 70.7 |
| [Carousel.PrevButton](spark-ui-components-carousel-prevbutton.md) | 70.7 |
| [ScrollingList.NextButton](spark-ui-components-scrollinglist-nextbutton.md) | 70.9 |
| [ScrollingList.PrevButton](spark-ui-components-scrollinglist-prevbutton.md) | 70.9 |
| [Combobox.Disclosure](spark-ui-components-combobox-disclosure.md) | 77.3 |
| [FileUpload.ItemDeleteTrigger](spark-ui-components-fileupload-itemdeletetrigger.md) | 77.7 |
| [FileUpload.RejectedFileDeleteTrigger](spark-ui-components-fileupload-rejectedfiledeletetrigger.md) | 77.7 |
| [Popover.CloseButton](spark-ui-components-popover-closebutton.md) | 77.9 |
| [Pagination.FirstPageTrigger](spark-ui-components-pagination-firstpagetrigger.md) | 79.0 |
| [Pagination.LastPageTrigger](spark-ui-components-pagination-lastpagetrigger.md) | 79.0 |
| [Pagination.NextTrigger](spark-ui-components-pagination-nexttrigger.md) | 79.0 |
| [Pagination.PrevTrigger](spark-ui-components-pagination-prevtrigger.md) | 79.0 |
| [Dialog.CloseButton](spark-ui-components-dialog-closebutton.md) | 81.7 |
| [Drawer.CloseButton](spark-ui-components-drawer-closebutton.md) | 81.7 |

## How it compares

```mermaid
quadrantChart
    title IconButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    IconButton: [0.93, 0.50] radius: 8, color: #1a7f37
    Textarea: [0.82, 0.90]
    FileUpload.ItemDeleteTrigger +1 tied: [0.27, 0.73]
    Slot: [0.26, 0.72]
    Badge +1 tied: [0.25, 0.60]
    Combobox.Disclosure: [0.17, 0.72]
    AlertDialog.Overlay +14 tied: [0.10, 0.67]
    InputAddon: [0.09, 0.76]
    Steps: [0.08, 0.24]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [Textarea](spark-ui-components-textarea.md) |
| 0.23 | 2 | [FileUpload.ItemDeleteTrigger](spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.23 | 1 | [Slot](spark-ui-components-slot.md) |
| 0.24 | 2 | [Badge](spark-ui-components-badge.md), [Kbd](spark-ui-components-kbd.md) |
| 0.24 | 1 | [Combobox.Disclosure](spark-ui-components-combobox-disclosure.md) |
| 0.25 | 15 | [AlertDialog.Overlay](spark-ui-components-alertdialog-overlay.md), [AlertDialog.Title](spark-ui-components-alertdialog-title.md), [Chip.LeadingIcon](spark-ui-components-chip-leadingicon.md), [Chip.TrailingIcon](spark-ui-components-chip-trailingicon.md), [Dialog.Overlay](spark-ui-components-dialog-overlay.md), [Dialog.Title](spark-ui-components-dialog-title.md) and 9 more |
| 0.25 | 1 | [InputAddon](spark-ui-components-inputaddon.md) |
| 0.25 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.26 | 1 | [Combobox.ClearButton](spark-ui-components-combobox-clearbutton.md) |
| 0.26 | 1 | [InputGroup.ClearButton](spark-ui-components-inputgroup-clearbutton.md) |
| 0.26 | 1 | [TextArea](../ant-design-x/ant-design-x-textarea.md) |
| 0.26 | 1 | [Popover.CloseButton](spark-ui-components-popover-closebutton.md) |
| 0.26 | 1 | [ActionButton](../ant-design-x/ant-design-x-actionbutton.md) |
| 0.27 | 1 | [MenuItem](../radix-ui-primitives/radix-ui-react-menu-menuitem.md) |
| 0.27 | 1 | [TextareaGroup.ClearButton](spark-ui-components-textareagroup-clearbutton.md) |
| 0.27 | 1 | [OneTimePasswordFieldHiddenInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.28 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.28 | 1 | [Label](spark-ui-components-label.md) |
| 0.28 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.28 | 4 | [AlertDialog.Description](spark-ui-components-alertdialog-description.md), [CheckboxIndicator](spark-ui-components-checkboxindicator.md), [Dialog.Description](spark-ui-components-dialog-description.md), [Drawer.Description](spark-ui-components-drawer-description.md) |
| 0.28 | 1 | [Accordion.Item](spark-ui-components-accordion-item.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 15. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/icon-button/IconButton.tsx`
- Read on 2026-12-02
- Fingerprint `cb0977655350`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
