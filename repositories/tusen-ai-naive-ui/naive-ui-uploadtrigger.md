---
component: tusen-ai/naive-ui#src/upload/src/UploadTrigger.tsx:UploadTrigger
name: UploadTrigger
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 68.47
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 0.9763
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.8182
  resilience: 0.5
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 11
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - few-runtime-dependencies
  - input-documentation
  - loading-state-handling
  - semver-compliance
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/upload/src/UploadFileList.tsx:UploadFileList
  - tusen-ai/naive-ui#src/tree/src/TreeNode.tsx:TreeNode
  - shoelace-style/webawesome#packages/webawesome/src/components/markdown/markdown.ts:WaMarkdown
  - NG-ZORRO/ng-zorro-antd#components/list/list-item-meta-cell.ts:NzListItemMetaAvatar
  - tusen-ai/naive-ui#src/notification/src/NotificationContainer.tsx:NotificationContainer
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 6149f805c42b
---

# UploadTrigger

[← all components](../../README.md) · 68.5 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title UploadTrigger
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["UploadTrigger"]{1.000, 1.000, 0.143, 0.000, 0.818, 0.976, 1.000, 0.500, 1.000, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 1 could not be checked | 82% |
| Code Quality | 0.08 | 70% | 8 of 8 | 98% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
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
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: abstract. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: slot 'default' was added shipped as a patch bump; ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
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

2 elements, nested 2 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div                conditionally rendered
└─ NUploadDragger  conditionally rendered
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| NUploadDragger | `./UploadDragger` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title UploadTrigger
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    UploadTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    UploadFileList: [0.82, 0.43]
    TreeNode: [0.66, 0.10]
    WaMarkdown: [0.50, 0.81]
    NzListItemMetaAvatar: [0.35, 0.47]
    NotificationContainer: [0.31, 0.20]
    InputGroupLabel: [0.21, 0.29]
    A +3 tied: [0.15, 0.57]
    LayoutFooter: [0.08, 0.56]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.13 | 1 | [UploadFileList](naive-ui-uploadfilelist.md) |
| 0.14 | 1 | [TreeNode](naive-ui-treenode.md) |
| 0.15 | 1 | [WaMarkdown](../shoelace-style-webawesome/awesome-me-webawesome-wamarkdown.md) |
| 0.16 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.16 | 1 | [NotificationContainer](naive-ui-notificationcontainer.md) |
| 0.16 | 1 | [InputGroupLabel](naive-ui-inputgrouplabel.md) |
| 0.17 | 4 | [A](naive-ui-a.md), [InputGroup](naive-ui-inputgroup.md), [LayoutHeader](naive-ui-layoutheader.md), [UploadDragger](naive-ui-uploaddragger.md) |
| 0.17 | 1 | [LayoutFooter](naive-ui-layoutfooter.md) |
| 0.17 | 1 | [Message](naive-ui-message.md) |
| 0.17 | 1 | [NzListItemMetaDescription](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.17 | 1 | [MainTable](naive-ui-maintable.md) |
| 0.17 | 1 | [NzDropdownMenu](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) |
| 0.18 | 2 | [RouterLinkStub · @vue/test-utils](../vuejs-test-utils/vue-test-utils-routerlinkstub.md), [RouterLinkStub · @vue/test-utils](../vuejs-test-utils/vue-test-utils-routerlinkstub.md) |
| 0.18 | 1 | [CascaderSubmenu](naive-ui-cascadersubmenu.md) |
| 0.18 | 1 | [WaResizeObserver](../shoelace-style-webawesome/awesome-me-webawesome-waresizeobserver.md) |
| 0.19 | 1 | [CascaderOption](naive-ui-cascaderoption.md) |
| 0.19 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |
| 0.19 | 2 | [FloatingOverlay · @floating-ui/react](../floating-ui-floating-ui/floating-ui-react-floatingoverlay.md), [FloatingOverlay · @floating-ui/react](../floating-ui-floating-ui/floating-ui-react-floatingoverlay.md) |
| 0.19 | 1 | [MenuDivider](naive-ui-menudivider.md) |
| 0.19 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.19 | 1 | [Steps](../huntabyte-bits-ui/docs-steps.md) |
| 0.19 | 1 | [DropdownRenderOption](naive-ui-dropdownrenderoption.md) |
| 0.19 | 1 | [Timeline](naive-ui-timeline.md) |
| 0.19 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |
| 0.19 | 1 | [TabPane](naive-ui-tabpane.md) |
| 0.19 | 1 | [DatePicker](naive-ui-datepicker.md) |
| 0.19 | 1 | [CollapseItem](naive-ui-collapseitem.md) |
| 0.20 | 1 | [TransitionChild](../tailwindlabs-headlessui/headlessui-react-transitionchild.md) |
| 0.20 | 1 | [FormFieldDynamicUIView](../leboncoin-spark-ios/spark-formfielddynamicuiview.md) |
| 0.20 | 1 | [DropdownDivider](naive-ui-dropdowndivider.md) |
| 0.20 | 1 | [Col](naive-ui-col.md) |
| 0.20 | 1 | [AlertDescription](../huntabyte-bits-ui/docs-alertdescription.md) |
| 0.20 | 1 | [NzMessageContainer](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmessagecontainer.md) |
| 0.20 | 1 | [NzListItemExtra](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemextra.md) |
| 0.20 | 1 | [Stepper.Input](../leboncoin-spark-web/spark-ui-components-stepper-input.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/upload/src/UploadTrigger.tsx`
- Read on 2026-12-02
- Fingerprint `6149f805c42b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
