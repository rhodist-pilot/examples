---
component: tusen-ai/naive-ui#src/tree/src/TreeNodeContent.tsx:TreeNodeContent
name: TreeNodeContent
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 63.25
dimensions:
  accessibility: null
  api-design: 0.7188
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.8182
  resilience: 0.5555
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 13
failing:
  - changelog
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-runtime-dependencies
  - input-documentation
  - required-input-defaults
  - semver-compliance
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/tree/src/TreeNodeSwitcher.tsx:TreeNodeSwitcher
  - tusen-ai/naive-ui#src/tree/src/TreeNodeCheckbox.tsx:TreeNodeCheckbox
  - tusen-ai/naive-ui#src/color-picker/src/ColorPickerTrigger.tsx:ColorPickerTrigger
  - tusen-ai/naive-ui#src/data-table/src/TableParts/ExpandTrigger.tsx:ExpandTrigger
  - tusen-ai/naive-ui#src/statistic/src/Statistic.tsx:Statistic
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e3df9b097ebc
---

# TreeNodeContent

[← all components](../../README.md) · 63.3 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title TreeNodeContent
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["TreeNodeContent"]{1.000, 0.719, 0.143, 0.000, 0.818, 1.000, 1.000, 0.555, 0.750, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 7 | 72% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 1 could not be checked | 82% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 56% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: clsPrefix, disabled, checked, selected, onClick, onDragstart, tmNode, nodeProps. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'tmNode', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Typed inputs | API Design | 50% | Every input declares its type. | Add types to every public input. Untyped: onClick, onDragstart, tmNode, nodeProps. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 3 deep: 0 interactive, 5 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
span
├─ div        conditionally rendered
│  └─ prefix  conditionally rendered
├─ div
│  └─ label   conditionally rendered
└─ div        conditionally rendered
   └─ suffix  conditionally rendered
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **prefix** — Rhodist could not tell what kind of element \<prefix> is.
- (~) **suffix** — Rhodist could not tell what kind of element \<suffix> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title TreeNodeContent
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TreeNodeContent: [0.93, 0.50] radius: 8, color: #1a7f37
    TreeNodeSwitcher: [0.82, 0.56]
    TreeNodeCheckbox: [0.41, 0.62]
    ColorPickerTrigger: [0.34, 0.57]
    ExpandTrigger: [0.18, 0.47]
    Statistic: [0.11, 0.64]
    SlotMachineNumber: [0.09, 0.59]
    TabsButton: [0.08, 0.52]
    NzSkeletonElementImage: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.20 | 1 | [TreeNodeSwitcher](naive-ui-treenodeswitcher.md) |
| 0.26 | 1 | [TreeNodeCheckbox](naive-ui-treenodecheckbox.md) |
| 0.27 | 1 | [ColorPickerTrigger](naive-ui-colorpickertrigger.md) |
| 0.29 | 1 | [ExpandTrigger](naive-ui-expandtrigger.md) |
| 0.30 | 1 | [Statistic](naive-ui-statistic.md) |
| 0.30 | 1 | [SlotMachineNumber](naive-ui-slotmachinenumber.md) |
| 0.31 | 1 | [TabsButton](naive-ui-tabsbutton.md) |
| 0.31 | 1 | [NzSkeletonElementImage](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementimage.md) |
| 0.31 | 1 | [SlotMachine](naive-ui-slotmachine.md) |
| 0.31 | 1 | [NzTreeNodeBuiltinCheckbox](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodebuiltincheckbox.md) |
| 0.32 | 1 | [TransferListItem · naive-ui](naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) |
| 0.32 | 1 | [NzHighlight](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzhighlight.md) |
| 0.32 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |
| 0.32 | 1 | [WordCount](naive-ui-wordcount.md) |
| 0.32 | 1 | [ToggleButton](naive-ui-togglebutton.md) |
| 0.32 | 1 | [TransferListItem · naive-ui](naive-ui-src-legacy-transfer-src-transferlistitem-transferlistitem.md) |
| 0.32 | 1 | [LogLine](naive-ui-logline.md) |
| 0.32 | 1 | [LogLoader](naive-ui-logloader.md) |
| 0.33 | 1 | [PairPreset](naive-ui-pairpreset.md) |
| 0.33 | 1 | [InputPreset](naive-ui-inputpreset.md) |
| 0.33 | 1 | [Code](naive-ui-code.md) |
| 0.33 | 1 | [UIControlStateLabel](../leboncoin-spark-ios/spark-uicontrolstatelabel.md) |
| 0.33 | 1 | [Blockquote](naive-ui-blockquote.md) |
| 0.33 | 1 | [NzSkeletonElementInput](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementinput.md) |
| 0.33 | 1 | [GradientText](naive-ui-gradienttext.md) |
| 0.33 | 2 | [NzSkeletonElementAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementavatar.md), [NzSkeletonElementButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementbutton.md) |
| 0.33 | 1 | [PanelHeader](naive-ui-panelheader.md) |
| 0.33 | 1 | [AccordionDemoCustomItem](../huntabyte-bits-ui/docs-accordiondemocustomitem.md) |
| 0.34 | 1 | [CollapseItem](naive-ui-collapseitem.md) |
| 0.34 | 1 | [ColorInputUnit](naive-ui-colorinputunit.md) |
| 0.34 | 1 | [BreadcrumbItem](naive-ui-breadcrumbitem.md) |
| 0.34 | 1 | [ToggleBar](naive-ui-togglebar.md) |
| 0.34 | 1 | [ColorInput](naive-ui-colorinput.md) |
| 0.34 | 1 | [Equation](naive-ui-equation.md) |
| 0.34 | 1 | [P](naive-ui-p.md) |
| 0.34 | 1 | [SingleNumber](../ant-design-ant-design/antd-singlenumber.md) |
| 0.34 | 1 | [Badge](naive-ui-badge.md) |
| 0.34 | 1 | [NzSubmenuInlineChild](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsubmenuinlinechild.md) |
| 0.34 | 1 | [Text](naive-ui-text.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/tree/src/TreeNodeContent.tsx`
- Read on 2026-12-02
- Fingerprint `e3df9b097ebc`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
