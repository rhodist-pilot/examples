---
component: tusen-ai/naive-ui#src/thing/src/Thing.tsx:Thing
name: Thing
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 66.6
dimensions:
  accessibility: null
  api-design: 0.8667
  code-quality: 0.8105
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.7618
  resilience: 0.7778
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 10
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - input-documentation
  - semver-compliance
  - simple-functions
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/steps/src/Step.tsx:Step
  - tusen-ai/naive-ui#src/result/src/Result.tsx:Result
  - tusen-ai/naive-ui#src/page-header/src/PageHeader.tsx:PageHeader
  - tusen-ai/naive-ui#src/empty/src/Empty.tsx:Empty
  - tusen-ai/naive-ui#src/legacy-grid/src/Row.tsx:Row
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 21ab1657da7d
---

# Thing

[← all components](../../README.md) · 66.6 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Thing
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Thing"]{1.000, 0.867, 0.143, 0.000, 0.762, 0.810, 1.000, 0.778, 1.000, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 87% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 1 could not be checked | 76% |
| Code Quality | 0.08 | 70% | 7 of 8 | 81% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 78% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: title, titleExtra, description, descriptionClass, descriptionStyle, content, contentClass, contentStyle, contentIndented. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: slot 'action' was added shipped as a patch bump; slot 'avatar' was added shipped as a patch bump; slot 'default' was added shipped as a patch bump; slot 'description' was added shipped as a patch bump; slot 'footer' was added shipped as a patch bump; ref forwarding was added shipped as a patch bump; slot 'header' was added shipped as a patch bump; slot 'header-extra' was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 45 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `src/thing/src/Thing.tsx:5` | `no-unused-vars` | error | Identifier 'Fragment' is imported but never used. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

17 elements, nested 6 deep: 0 interactive, 14 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ div              conditionally rendered
└─ div
   ├─ div           conditionally rendered
   │  ├─ div        conditionally rendered
   │  └─ div        conditionally rendered
   │     ├─ div
   │     │  ├─ div  conditionally rendered
   │     │  └─ div  conditionally rendered
   │     └─ div     conditionally rendered
   ├─ div           conditionally rendered
   │  ├─ div        conditionally rendered
   │  └─ div        conditionally rendered
   ├─ div           conditionally rendered
   ├─ div           conditionally rendered
   ├─ div           conditionally rendered
   └─ div           conditionally rendered
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Thing
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Thing: [0.93, 0.50] radius: 8, color: #1a7f37
    Step: [0.82, 0.51]
    Result: [0.72, 0.32]
    PageHeader: [0.67, 0.58]
    Empty: [0.51, 0.33]
    Row: [0.47, 0.82]
    CollapseItem: [0.30, 0.11]
    MessageProvider: [0.11, 0.36]
    InputGroupLabel: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [Step](naive-ui-step.md) |
| 0.25 | 1 | [Result](naive-ui-result.md) |
| 0.26 | 1 | [PageHeader](naive-ui-pageheader.md) |
| 0.26 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |
| 0.27 | 1 | [Row](naive-ui-row.md) |
| 0.27 | 1 | [CollapseItem](naive-ui-collapseitem.md) |
| 0.28 | 1 | [MessageProvider](naive-ui-messageprovider.md) |
| 0.29 | 1 | [InputGroupLabel](naive-ui-inputgrouplabel.md) |
| 0.29 | 1 | [TabPane](naive-ui-tabpane.md) |
| 0.29 | 1 | [NIconWrapper](naive-ui-niconwrapper.md) |
| 0.29 | 1 | [TimelineItem](naive-ui-timelineitem.md) |
| 0.29 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.29 | 1 | [LayoutFooter](naive-ui-layoutfooter.md) |
| 0.30 | 1 | [Watermark](naive-ui-watermark.md) |
| 0.30 | 1 | [Timeline](naive-ui-timeline.md) |
| 0.30 | 1 | [CommandItem](../huntabyte-bits-ui/bits-ui-commanditem.md) |
| 0.30 | 1 | [Col](naive-ui-col.md) |
| 0.30 | 1 | [OpenInStackblitz](../huntabyte-bits-ui/docs-openinstackblitz.md) |
| 0.30 | 1 | [NzDropdownMenu](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) |
| 0.30 | 1 | [FormItem](naive-ui-formitem.md) |
| 0.30 | 1 | [Spin](naive-ui-spin.md) |
| 0.30 | 1 | [ColorIndicator](naive-ui-colorindicator.md) |
| 0.30 | 1 | [AspectRatio](../huntabyte-bits-ui/bits-ui-aspectratio.md) |
| 0.30 | 1 | [Affix](naive-ui-affix.md) |
| 0.30 | 1 | [Date](naive-ui-date.md) |
| 0.30 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.31 | 1 | [Message](naive-ui-message.md) |
| 0.31 | 1 | [Link](naive-ui-link.md) |
| 0.31 | 1 | [Clear](naive-ui-clear.md) |
| 0.31 | 1 | [CommandGroupItems](../huntabyte-bits-ui/bits-ui-commandgroupitems.md) |
| 0.31 | 1 | [NzListItemMetaDescription](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.31 | 1 | [WaMutationObserver](../shoelace-style-webawesome/awesome-me-webawesome-wamutationobserver.md) |
| 0.31 | 1 | [TransferHeader](naive-ui-src-transfer-src-transferheader-transferheader.md) |
| 0.31 | 1 | [DropdownMenu](naive-ui-dropdownmenu.md) |
| 0.31 | 1 | [FooterCol](../ng-zorro-ng-zorro-antd/ng-zorro-antd-footercol.md) |
| 0.31 | 1 | [Steps](../huntabyte-bits-ui/docs-steps.md) |
| 0.32 | 1 | [UploadFileList](naive-ui-uploadfilelist.md) |
| 0.32 | 1 | [Tabs](../acme-design-system/fixture-feature-vue-compound-tabs.md) |
| 0.32 | 1 | [TreeNode](naive-ui-treenode.md) |
| 0.32 | 1 | [A](naive-ui-a.md) |

## Where these numbers came from

- Source: `src/thing/src/Thing.tsx`
- Read on 2026-12-02
- Fingerprint `21ab1657da7d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
