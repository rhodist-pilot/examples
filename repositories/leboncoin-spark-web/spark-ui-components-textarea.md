---
component: leboncoin/spark-web#packages/components/src/textarea/Textarea.tsx:Textarea
name: Textarea
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 81.62
dimensions:
  accessibility: 0.9063
  api-design: 0.9167
  code-quality: 1
  composition: 0.6
  dependencies: 0.6354
  documentation: 0.5625
  i18n: null
  performance: 0.6835
  resilience: 0.5
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - form-integration
  - input-defaults
  - input-documentation
  - keyboard-operability
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/icon-button/IconButton.tsx:IconButton
  - leboncoin/spark-web#packages/components/src/file-upload/FileUploadItemDeleteTrigger.tsx:FileUpload.ItemDeleteTrigger
  - leboncoin/spark-web#packages/components/src/file-upload/FileUploadRejectedFileDeleteTrigger.tsx:FileUpload.RejectedFileDeleteTrigger
  - leboncoin/spark-web#packages/components/src/slot/Slot.tsx:Slot
  - leboncoin/spark-web#packages/components/src/badge/Badge.tsx:Badge
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 84078e46fb15
---

# Textarea

[← all components](../../README.md) · 81.6 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Textarea
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Textarea"]{0.906, 1.000, 0.917, 0.563, 0.800, 0.683, 1.000, 0.635, 0.500, 0.600, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 5 | 91% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 92% |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 68% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 60% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: isResizable, ref. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Keyboard operability | Accessibility | 50% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 2 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Input
└─ textarea
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **Input** — Interactive, with no accessible name.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Input](spark-ui-components-input.md) | `../input` | 84.2 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [A11yTextarea](spark-a11ytextarea.md) | 57.0 |

## How it compares

```mermaid
quadrantChart
    title Textarea
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Textarea: [0.93, 0.50] radius: 8, color: #1a7f37
    IconButton: [0.82, 0.12]
    FileUpload.ItemDeleteTrigger +1 tied: [0.24, 0.34]
    Slot: [0.15, 0.33]
    Badge +1 tied: [0.14, 0.22]
    InputGroup.ClearButton: [0.11, 0.58]
    Input · spark-ui/components: [0.10, 0.60]
    Combobox.ClearButton: [0.10, 0.41]
    TextArea: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [IconButton](spark-ui-components-iconbutton.md) |
| 0.28 | 2 | [FileUpload.ItemDeleteTrigger](spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.30 | 1 | [Slot](spark-ui-components-slot.md) |
| 0.30 | 2 | [Badge](spark-ui-components-badge.md), [Kbd](spark-ui-components-kbd.md) |
| 0.31 | 1 | [InputGroup.ClearButton](spark-ui-components-inputgroup-clearbutton.md) |
| 0.31 | 1 | [Input · @spark-ui/components](spark-ui-components-input.md) |
| 0.31 | 1 | [Combobox.ClearButton](spark-ui-components-combobox-clearbutton.md) |
| 0.32 | 1 | [TextArea](../ant-design-x/ant-design-x-textarea.md) |
| 0.32 | 1 | [MenuItem](../radix-ui-primitives/radix-ui-react-menu-menuitem.md) |
| 0.32 | 1 | [ActionButton](../ant-design-x/ant-design-x-actionbutton.md) |
| 0.32 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.32 | 1 | [OneTimePasswordFieldHiddenInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.32 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.33 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.33 | 15 | [AlertDialog.Overlay](spark-ui-components-alertdialog-overlay.md), [AlertDialog.Title](spark-ui-components-alertdialog-title.md), [Chip.LeadingIcon](spark-ui-components-chip-leadingicon.md), [Chip.TrailingIcon](spark-ui-components-chip-trailingicon.md), [Dialog.Overlay](spark-ui-components-dialog-overlay.md), [Dialog.Title](spark-ui-components-dialog-title.md) and 9 more |
| 0.33 | 1 | [Input · playground-react](../tailwindlabs-headlessui/playground-react-input.md) |
| 0.33 | 1 | [InputAddon](spark-ui-components-inputaddon.md) |
| 0.33 | 1 | [NzSelectClear](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzselectclear.md) |
| 0.33 | 1 | [Button](../ant-design-ant-design/antd-button.md) |
| 0.33 | 1 | [Chip.ClearButton](spark-ui-components-chip-clearbutton.md) |
| 0.33 | 2 | [ScrollingList.NextButton](spark-ui-components-scrollinglist-nextbutton.md), [ScrollingList.PrevButton](spark-ui-components-scrollinglist-prevbutton.md) |
| 0.34 | 1 | [Combobox.Disclosure](spark-ui-components-combobox-disclosure.md) |
| 0.34 | 1 | [Popover.CloseButton](spark-ui-components-popover-closebutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 15. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/textarea/Textarea.tsx`
- Read on 2026-12-02
- Fingerprint `84078e46fb15`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
