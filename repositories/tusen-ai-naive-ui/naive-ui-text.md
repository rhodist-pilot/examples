---
component: tusen-ai/naive-ui#src/typography/src/text.tsx:Text
name: Text
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 68.09
dimensions:
  accessibility: null
  api-design: 0.7778
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.7721
  resilience: 0.8889
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 10
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - semver-compliance
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/code/src/Code.tsx:Code
  - tusen-ai/naive-ui#src/_internal/slot-machine/src/SlotMachine.tsx:SlotMachine
  - tusen-ai/naive-ui#src/time/src/Time.ts:Time
  - tusen-ai/naive-ui#src/data-table/src/TableParts/Cell.tsx:Cell
  - NG-ZORRO/ng-zorro-antd#components/breadcrumb/breadcrumb-item.component.ts:NzBreadCrumbItem
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 203aaadfbb76
---

# Text

[← all components](../../README.md) · 68.1 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Text
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Text"]{1.000, 0.778, 0.143, 0.000, 0.772, 1.000, 1.000, 0.889, 1.000, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 78% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 1 could not be checked | 77% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 89% |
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
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: code, type, delete, strong, italic, underline, depth, tag, as. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: slot 'default' was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
code    conditionally rendered
└─ del  conditionally rendered
del     conditionally rendered
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **del** — Rhodist could not tell what kind of element \<del> is.
- (~) **del** — Rhodist could not tell what kind of element \<del> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Text
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Text: [0.93, 0.50] radius: 8, color: #1a7f37
    Code · naive-ui: [0.82, 0.45]
    SlotMachine: [0.17, 0.54]
    Time: [0.16, 0.53]
    Cell: [0.15, 0.10]
    NzBreadCrumbItem: [0.15, 0.57]
    TreeNodeCheckbox: [0.14, 0.46]
    Blockquote · naive-ui: [0.11, 0.65]
    NotificationProvider: [0.08, 0.31]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [Code · naive-ui](naive-ui-code.md) |
| 0.29 | 1 | [SlotMachine](naive-ui-slotmachine.md) |
| 0.29 | 1 | [Time](naive-ui-time.md) |
| 0.29 | 1 | [Cell](naive-ui-cell.md) |
| 0.29 | 1 | [NzBreadCrumbItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbreadcrumbitem.md) |
| 0.29 | 1 | [TreeNodeCheckbox](naive-ui-treenodecheckbox.md) |
| 0.29 | 1 | [Blockquote · naive-ui](naive-ui-blockquote.md) |
| 0.30 | 1 | [NotificationProvider](naive-ui-notificationprovider.md) |
| 0.30 | 2 | [RadioLabel](../leboncoin-spark-web/spark-ui-components-radiolabel.md), [SwitchLabel](../leboncoin-spark-web/spark-ui-components-switchlabel.md) |
| 0.30 | 1 | [GradientText](naive-ui-gradienttext.md) |
| 0.30 | 1 | [WordCount](naive-ui-wordcount.md) |
| 0.30 | 1 | [NzTreeNodeBuiltinCheckbox](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodebuiltincheckbox.md) |
| 0.30 | 1 | [LogLine](naive-ui-logline.md) |
| 0.31 | 1 | [TabPanel](../tailwindlabs-headlessui/headlessui-vue-tabpanel.md) |
| 0.31 | 1 | [NzHighlight](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzhighlight.md) |
| 0.31 | 6 | [Badge](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-badge-badge.md), [Blockquote · docs](../huntabyte-bits-ui/docs-blockquote.md), [Code · docs](../huntabyte-bits-ui/docs-code.md), [P · docs](../huntabyte-bits-ui/docs-p.md), [PageHeaderDescription](../huntabyte-bits-ui/docs-pageheaderdescription.md), [Pre](../huntabyte-bits-ui/docs-pre.md) |
| 0.31 | 1 | [P · naive-ui](naive-ui-p.md) |
| 0.31 | 1 | [PriceTag](../acme-storefront/fixture-installed-storefront-pricetag.md) |
| 0.32 | 1 | [NzSkeletonElementImage](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementimage.md) |
| 0.32 | 1 | [AlertList](../acme-design-system/fixture-feature-vue-jsx-alertlist.md) |
| 0.32 | 1 | [SortButton](naive-ui-sortbutton.md) |
| 0.32 | 1 | [DropdownOption](naive-ui-dropdownoption.md) |
| 0.32 | 1 | [CollapseItemContent](naive-ui-collapseitemcontent.md) |
| 0.32 | 2 | [NzSkeletonElementAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementavatar.md), [NzSkeletonElementButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementbutton.md) |
| 0.32 | 1 | [DirectionProbe](../sveltejs-kit/tests-directionprobe.md) |
| 0.32 | 1 | [CommandLabel](../huntabyte-bits-ui/bits-ui-commandlabel.md) |
| 0.32 | 1 | [TransferList](naive-ui-src-transfer-src-transferlist-transferlist.md) |
| 0.32 | 1 | [PopoverPanel](../tailwindlabs-headlessui/headlessui-vue-popoverpanel.md) |
| 0.32 | 1 | [NzSkeletonElementInput](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementinput.md) |
| 0.32 | 1 | [LoadingBarProvider](naive-ui-loadingbarprovider.md) |
| 0.33 | 1 | [PopoverOverlay](../tailwindlabs-headlessui/headlessui-vue-popoveroverlay.md) |
| 0.33 | 2 | [Collapsible.Content](../leboncoin-spark-web/spark-ui-components-collapsible-content.md), [Collapsible.Trigger](../leboncoin-spark-web/spark-ui-components-collapsible-trigger.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/typography/src/text.tsx`
- Read on 2026-12-02
- Fingerprint `203aaadfbb76`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
