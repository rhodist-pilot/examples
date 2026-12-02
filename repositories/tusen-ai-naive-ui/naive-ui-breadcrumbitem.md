---
component: tusen-ai/naive-ui#src/breadcrumb/src/BreadcrumbItem.tsx:BreadcrumbItem
name: BreadcrumbItem
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 74.95
dimensions:
  accessibility: 1
  api-design: 0.9429
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.8182
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 9
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - input-documentation
  - semver-compliance
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-web#packages/components/src/pagination/PaginationEllipsis.tsx:Pagination.Ellipsis
  - tusen-ai/naive-ui#src/tabs/src/TabsButton.tsx:TabsButton
  - NG-ZORRO/ng-zorro-antd#components/tree/tree-node-checkbox.component.ts:NzTreeNodeBuiltinCheckbox
  - tusen-ai/naive-ui#src/_internal/close/src/Close.tsx:Close
  - NG-ZORRO/ng-zorro-antd#components/tabs/tab-body.component.ts:NzTabBody
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 765f6e2feb42
---

# BreadcrumbItem

[← all components](../../README.md) · 75.0 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title BreadcrumbItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["BreadcrumbItem"]{1.000, 1.000, 0.943, 0.143, 0.000, 0.818, 1.000, 1.000, 1.000, 1.000, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 2 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 6 of 6 | 94% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 1 could not be checked | 82% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: separator, href, clickable, showSeparator, onClick. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: ref forwarding was added shipped as a patch bump; slot 'separator' was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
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

4 elements, nested 3 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
li
├─ htmlTagRef.value    aria-current="(dynamic)"
└─ span                conditionally rendered  ·  aria-hidden="true"
   └─ slots.separator
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **htmlTagRef.value** — Rhodist could not tell what kind of element \<htmlTagRef.value> is.
- (~) **slots.separator** — Rhodist could not tell what kind of element \<slots.separator> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title BreadcrumbItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    BreadcrumbItem: [0.93, 0.50] radius: 8, color: #1a7f37
    Pagination.Ellipsis: [0.82, 0.58]
    TabsButton: [0.61, 0.10]
    NzTreeNodeBuiltinCheckbox: [0.49, 0.28]
    Close: [0.31, 0.40]
    NzTabBody: [0.25, 0.70]
    ListItem: [0.13, 0.29]
    Loading: [0.12, 0.38]
    Li · naive-ui: [0.08, 0.35]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.30 | 1 | [Pagination.Ellipsis](../leboncoin-spark-web/spark-ui-components-pagination-ellipsis.md) |
| 0.31 | 1 | [TabsButton](naive-ui-tabsbutton.md) |
| 0.31 | 1 | [NzTreeNodeBuiltinCheckbox](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodebuiltincheckbox.md) |
| 0.32 | 1 | [Close](naive-ui-close.md) |
| 0.32 | 1 | [NzTabBody](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabbody.md) |
| 0.32 | 1 | [ListItem](naive-ui-listitem.md) |
| 0.32 | 1 | [Loading](naive-ui-loading.md) |
| 0.33 | 1 | [Li · naive-ui](naive-ui-li.md) |
| 0.33 | 1 | [Time](naive-ui-time.md) |
| 0.33 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.33 | 1 | [LogLoader](naive-ui-logloader.md) |
| 0.33 | 1 | [NzTreeIndent](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreeindent.md) |
| 0.33 | 1 | [NzSkeletonElementImage](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementimage.md) |
| 0.33 | 1 | [DropdownOption](naive-ui-dropdownoption.md) |
| 0.33 | 1 | [ToggleButton](naive-ui-togglebutton.md) |
| 0.34 | 1 | [Breadcrumb.Separator](../ant-design-ant-design/antd-breadcrumb-separator.md) |
| 0.34 | 1 | [NzHighlight](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzhighlight.md) |
| 0.34 | 1 | [Li · docs](../huntabyte-bits-ui/docs-li.md) |
| 0.34 | 1 | [LogLine](naive-ui-logline.md) |
| 0.34 | 1 | [CollapseItemContent](naive-ui-collapseitemcontent.md) |
| 0.34 | 1 | [WordCount](naive-ui-wordcount.md) |
| 0.34 | 1 | [TreeNodeContent](naive-ui-treenodecontent.md) |
| 0.34 | 1 | [NzStatisticContentValue](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.34 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |
| 0.34 | 1 | [DropdownGroup](naive-ui-dropdowngroup.md) |
| 0.34 | 1 | [ColorPickerTrigger](naive-ui-colorpickertrigger.md) |
| 0.34 | 1 | [LoadingBarProvider](naive-ui-loadingbarprovider.md) |
| 0.34 | 1 | [NotificationProvider](naive-ui-notificationprovider.md) |
| 0.35 | 1 | [SelectionMenu](naive-ui-selectionmenu.md) |
| 0.35 | 1 | [ColorIndicator](naive-ui-colorindicator.md) |
| 0.35 | 1 | [Code](naive-ui-code.md) |
| 0.35 | 1 | [TreeNodeSwitcher](naive-ui-treenodeswitcher.md) |
| 0.35 | 1 | [Result](naive-ui-result.md) |
| 0.35 | 1 | [SortButton](naive-ui-sortbutton.md) |
| 0.35 | 1 | [MenuItemIndicator](../radix-ui-primitives/radix-ui-react-menu-menuitemindicator.md) |
| 0.35 | 1 | [NzAlertMarquee](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzalertmarquee.md) |
| 0.35 | 1 | [CollapseItem](naive-ui-collapseitem.md) |
| 0.35 | 1 | [FileUpload.AcceptedFile](../leboncoin-spark-web/spark-ui-components-fileupload-acceptedfile.md) |
| 0.35 | 1 | [NzCronExpressionLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionlabel.md) |
| 0.35 | 1 | [NScrollbar](naive-ui-nscrollbar.md) |

## Where these numbers came from

- Source: `src/breadcrumb/src/BreadcrumbItem.tsx`
- Read on 2026-12-02
- Fingerprint `765f6e2feb42`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
