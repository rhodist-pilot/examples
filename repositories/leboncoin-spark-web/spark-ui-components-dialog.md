---
component: leboncoin/spark-web#packages/components/src/dialog/Dialog.tsx:Dialog
name: Dialog
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 78.89
dimensions:
  accessibility: null
  api-design: 0.775
  code-quality: 0.806
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.8125
  i18n: null
  performance: 0.697
  resilience: 0.3333
  security: 1
  testing: 0.7692
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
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
  - leboncoin/spark-web#packages/components/src/drawer/Drawer.tsx:Drawer
  - leboncoin/spark-web#packages/components/src/alert-dialog/AlertDialog.tsx:AlertDialog
  - leboncoin/spark-web#packages/components/src/toggle-group/ToggleGroup.tsx:ToggleGroup
  - leboncoin/spark-web#packages/components/src/link-box/LinkBox.tsx:LinkBox
  - leboncoin/spark-web#packages/components/src/collapsible/Root.tsx:Root
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 1db1854363b5
---

# Dialog

[← all components](../../README.md) · 78.9 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Dialog
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Dialog"]{1.000, 0.775, 0.813, 0.769, 0.697, 0.806, 0.635, 0.333, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 7 | 78% |
| Documentation | 0.10 | 70% | 6 of 7 | 81% |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 5 of 8 | 81% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 33%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Debug leftovers | Code Quality | 0% | The component ships no debugging output. | Remove the 1 debug artifact(s). They pollute the console, risk leaking information, and signal unfinished work. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 20% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Missing optional inputs | Resilience & Error Handling | 33% | Every optional input can be left out without breaking the component. | Add defensive access for the 4 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 10 deep import(s) with imports from package entry points, which survive internal restructuring. |
| File size | Code Quality | 66% | The component is small enough to read in one sitting. | The component is 506 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
DialogProvider
└─ BaseDialog.Root
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| BaseDialog.Root | `@base-ui/react/dialog` | _not audited_ |
| [DialogProvider](spark-ui-components-dialogprovider.md) | `./DialogContext` | 77.5 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Dialog
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Dialog · spark-ui/components: [0.93, 0.50] radius: 8, color: #1a7f37
    Drawer · spark-ui/components: [0.82, 0.54]
    AlertDialog · spark-ui/components: [0.42, 0.58]
    ToggleGroup: [0.16, 0.64]
    LinkBox: [0.15, 0.48]
    Root: [0.14, 0.69]
    Card: [0.14, 0.72]
    CollapsibleRoot: [0.09, 0.10]
    Tabs: [0.08, 0.70]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.03 | 1 | [Drawer · @spark-ui/components](spark-ui-components-drawer.md) |
| 0.19 | 1 | [AlertDialog · @spark-ui/components](spark-ui-components-alertdialog.md) |
| 0.30 | 1 | [ToggleGroup](spark-ui-components-togglegroup.md) |
| 0.30 | 1 | [LinkBox](spark-ui-components-linkbox.md) |
| 0.31 | 1 | [Root](spark-ui-components-root.md) |
| 0.31 | 1 | [Card](spark-ui-components-card.md) |
| 0.33 | 1 | [CollapsibleRoot](../mui-base-ui/base-ui-react-collapsibleroot.md) |
| 0.33 | 1 | [Tabs](spark-ui-components-tabs.md) |
| 0.33 | 1 | [FormField](spark-ui-components-formfield.md) |
| 0.33 | 1 | [Tag](spark-ui-components-tag.md) |
| 0.34 | 1 | [RatingDisplay](spark-ui-components-ratingdisplay.md) |
| 0.34 | 1 | [Disclosure · @headlessui/vue](../tailwindlabs-headlessui/headlessui-vue-disclosure.md) |
| 0.34 | 2 | [RadioLabel](spark-ui-components-radiolabel.md), [SwitchLabel](spark-ui-components-switchlabel.md) |
| 0.34 | 1 | [Accordion](spark-ui-components-accordion.md) |
| 0.35 | 1 | [Select](spark-ui-components-select.md) |
| 0.35 | 1 | [AccordionItem](../mui-base-ui/base-ui-react-accordionitem.md) |
| 0.35 | 1 | [Popover](spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.35 | 1 | [LinkBox.Link](spark-ui-components-linkbox-link.md) |
| 0.35 | 1 | [TextareaGroup](spark-ui-components-textareagroup.md) |
| 0.35 | 2 | [Collapsible.Content](spark-ui-components-collapsible-content.md), [Collapsible.Trigger](spark-ui-components-collapsible-trigger.md) |
| 0.35 | 1 | [Typography](../ant-design-ant-design/antd-typography.md) |
| 0.35 | 1 | [Dialog · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-dialog.md) |
| 0.35 | 1 | [InputField](spark-inputfield.md) |
| 0.36 | 1 | [TextLink](spark-ui-components-textlink.md) |
| 0.36 | 1 | [Disclosure · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-disclosure.md) |
| 0.36 | 1 | [MenuCheckboxItem](../mui-base-ui/base-ui-react-menucheckboxitem.md) |
| 0.36 | 1 | [NzCollapse](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcollapse.md) |
| 0.36 | 1 | [Avatar.Image](spark-ui-components-avatar-image.md) |
| 0.36 | 1 | [Card.Content](spark-ui-components-card-content.md) |
| 0.36 | 1 | [AlertDialog · @radix-ui/react-alert-dialog](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialog.md) |
| 0.36 | 1 | [Pagination](spark-ui-components-pagination.md) |
| 0.37 | 1 | [NzSpaceCompact](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzspacecompact.md) |
| 0.37 | 1 | [NzGraphEdge](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzgraphedge.md) |
| 0.37 | 1 | [Chip](spark-ui-components-chip.md) |
| 0.37 | 1 | [NzLayout](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlayout.md) |
| 0.37 | 1 | [Drawer · antd](../ant-design-ant-design/antd-drawer.md) |
| 0.37 | 1 | [NzTreeNodeSwitcher](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodeswitcher.md) |
| 0.37 | 1 | [Combobox](spark-ui-components-combobox.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/dialog/Dialog.tsx`
- Read on 2026-12-02
- Fingerprint `1db1854363b5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
