---
component: tusen-ai/naive-ui#src/page-header/src/PageHeader.tsx:PageHeader
name: PageHeader
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 67.51
dimensions:
  accessibility: null
  api-design: 0.9167
  code-quality: 0.9053
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.8182
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 11
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-documentation
  - semver-compliance
  - simple-functions
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/result/src/Result.tsx:Result
  - tusen-ai/naive-ui#src/collapse/src/CollapseItem.tsx:CollapseItem
  - tusen-ai/naive-ui#src/empty/src/Empty.tsx:Empty
  - tusen-ai/naive-ui#src/message/src/Message.tsx:Message
  - tusen-ai/naive-ui#src/timeline/src/TimelineItem.tsx:TimelineItem
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: d6fa4de39647
---

# PageHeader

[← all components](../../README.md) · 67.5 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title PageHeader
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["PageHeader"]{1.000, 0.917, 0.143, 0.000, 0.818, 0.905, 1.000, 1.000, 0.750, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 92% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 1 could not be checked | 82% |
| Code Quality | 0.08 | 70% | 7 of 8 | 91% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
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
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: title, subtitle, extra, onBack. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Complexity | Code Quality | 40% | No function in the component is too complex to follow. | The most complex function scores 22 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

12 elements, nested 5 deep: 0 interactive, 10 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ div                 conditionally rendered
├─ div                 conditionally rendered
│  ├─ div
│  │  ├─ div           conditionally rendered
│  │  │  └─ NBaseIcon  conditionally rendered
│  │  ├─ div           conditionally rendered
│  │  ├─ div           conditionally rendered
│  │  └─ div           conditionally rendered
│  └─ div              conditionally rendered
├─ div                 conditionally rendered
└─ div                 conditionally rendered
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| NBaseIcon | `../../_internal` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title PageHeader
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PageHeader: [0.93, 0.50] radius: 8, color: #1a7f37
    Result: [0.82, 0.41]
    CollapseItem: [0.52, 0.33]
    Empty: [0.45, 0.41]
    Message: [0.33, 0.10]
    TimelineItem: [0.23, 0.46]
    TreeNode: [0.17, 0.16]
    TransferHeader · naive-ui: [0.13, 0.44]
    TransferHeader · naive-ui: [0.08, 0.33]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.15 | 1 | [Result](naive-ui-result.md) |
| 0.18 | 1 | [CollapseItem](naive-ui-collapseitem.md) |
| 0.19 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |
| 0.20 | 1 | [Message](naive-ui-message.md) |
| 0.21 | 1 | [TimelineItem](naive-ui-timelineitem.md) |
| 0.22 | 1 | [TreeNode](naive-ui-treenode.md) |
| 0.22 | 1 | [TransferHeader · naive-ui](naive-ui-src-legacy-transfer-src-transferheader-transferheader.md) |
| 0.23 | 1 | [TransferHeader · naive-ui](naive-ui-src-transfer-src-transferheader-transferheader.md) |
| 0.23 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.24 | 1 | [NotificationContainer](naive-ui-notificationcontainer.md) |
| 0.24 | 1 | [ToggleButton](naive-ui-togglebutton.md) |
| 0.24 | 1 | [Disclosure](../tailwindlabs-headlessui/playground-vue-disclosure.md) |
| 0.24 | 1 | [Monthrange](naive-ui-monthrange.md) |
| 0.24 | 1 | [OpenInStackblitz](../huntabyte-bits-ui/docs-openinstackblitz.md) |
| 0.24 | 1 | [ColorPickerTrigger](naive-ui-colorpickertrigger.md) |
| 0.24 | 1 | [MainTable](naive-ui-maintable.md) |
| 0.24 | 1 | [RawPurePanel](../ant-design-ant-design/antd-rawpurepanel.md) |
| 0.24 | 1 | [Month](naive-ui-month.md) |
| 0.24 | 1 | [DropdownMenu](naive-ui-dropdownmenu.md) |
| 0.24 | 1 | [Datetime](naive-ui-datetime.md) |
| 0.25 | 1 | [Callout](../leboncoin-spark-web/spark-callout.md) |
| 0.25 | 1 | [LogLoader](naive-ui-logloader.md) |
| 0.25 | 1 | [Col](naive-ui-col.md) |
| 0.25 | 1 | [DropdownDivider](naive-ui-dropdowndivider.md) |
| 0.25 | 1 | [Row](naive-ui-row.md) |
| 0.25 | 1 | [CascaderSubmenu](naive-ui-cascadersubmenu.md) |
| 0.25 | 1 | [UploadFileList](naive-ui-uploadfilelist.md) |
| 0.25 | 1 | [Daterange](naive-ui-daterange.md) |
| 0.25 | 1 | [DataTable](naive-ui-datatable.md) |
| 0.26 | 1 | [ToggleBar](naive-ui-togglebar.md) |
| 0.26 | 1 | [PairPreset](naive-ui-pairpreset.md) |
| 0.26 | 1 | [Thing](naive-ui-thing.md) |
| 0.26 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2015-ui-removescroll.md) |
| 0.26 | 1 | [Clear](naive-ui-clear.md) |
| 0.26 | 1 | [InputPreset](naive-ui-inputpreset.md) |
| 0.26 | 1 | [TransferListItem](naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) |
| 0.26 | 1 | [Shell](../tailwindlabs-headlessui/playground-react-shell.md) |
| 0.26 | 1 | [Wave](naive-ui-wave.md) |
| 0.26 | 1 | [DatePicker](naive-ui-datepicker.md) |
| 0.26 | 1 | [InputGroupLabel](naive-ui-inputgrouplabel.md) |

## Where these numbers came from

- Source: `src/page-header/src/PageHeader.tsx`
- Read on 2026-12-02
- Fingerprint `d6fa4de39647`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
