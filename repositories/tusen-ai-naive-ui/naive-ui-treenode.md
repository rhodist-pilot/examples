---
component: tusen-ai/naive-ui#src/tree/src/TreeNode.tsx:TreeNode
name: TreeNode
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 56.84
dimensions:
  accessibility: null
  api-design: 0.75
  code-quality: 0.8072
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.3074
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 18
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - few-runtime-dependencies
  - input-documentation
  - loading-state-handling
  - required-input-defaults
  - semver-compliance
  - simple-functions
  - small-bundle
  - small-compressed-bundle
  - small-files
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/upload/src/UploadTrigger.tsx:UploadTrigger
  - tusen-ai/naive-ui#src/message/src/Message.tsx:Message
  - tusen-ai/naive-ui#src/collapse/src/CollapseItem.tsx:CollapseItem
  - tusen-ai/naive-ui#src/notification/src/NotificationContainer.tsx:NotificationContainer
  - tusen-ai/naive-ui#src/result/src/Result.tsx:Result
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: af8514f8f04d
---

# TreeNode

[← all components](../../README.md) · 56.8 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title TreeNode
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["TreeNode"]{1.000, 0.750, 0.143, 0.000, 0.307, 0.807, 1.000, 0.000, 0.750, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 3 | 75% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 31%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 81% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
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
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: clsPrefix, tmNode. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'tmNode', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 56 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 73347 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Compressed bundle size | Performance | 35% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 11824 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Typed inputs | API Design | 50% | Every input declares its type. | Add types to every public input. Untyped: tmNode. |
| File size | Code Quality | 67% | The component is small enough to read in one sitting. | The component is 499 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 4 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ div
   ├─ div                conditionally rendered
   │  └─ div
   ├─ NTreeNodeSwitcher  conditionally rendered
   └─ NTreeNodeContent
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| NTreeNodeContent | `./TreeNodeContent` | _not audited_ |
| NTreeNodeSwitcher | `./TreeNodeSwitcher` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [MotionTreeNode](../react-component-tree/rc-component-tree-motiontreenode.md) | 60.2 |

## How it compares

```mermaid
quadrantChart
    title TreeNode
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TreeNode: [0.93, 0.50] radius: 8, color: #1a7f37
    UploadTrigger: [0.82, 0.90]
    Message: [0.74, 0.44]
    CollapseItem: [0.67, 0.69]
    NotificationContainer: [0.40, 0.60]
    Result: [0.39, 0.77]
    Disclosure: [0.26, 0.73]
    MainTable: [0.09, 0.80]
    Empty: [0.08, 0.77]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.14 | 1 | [UploadTrigger](naive-ui-uploadtrigger.md) |
| 0.14 | 1 | [Message](naive-ui-message.md) |
| 0.15 | 1 | [CollapseItem](naive-ui-collapseitem.md) |
| 0.16 | 1 | [NotificationContainer](naive-ui-notificationcontainer.md) |
| 0.16 | 1 | [Result](naive-ui-result.md) |
| 0.16 | 1 | [Disclosure](../tailwindlabs-headlessui/playground-vue-disclosure.md) |
| 0.17 | 1 | [MainTable](naive-ui-maintable.md) |
| 0.17 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |
| 0.17 | 1 | [CascaderSubmenu](naive-ui-cascadersubmenu.md) |
| 0.18 | 1 | [CascaderOption](naive-ui-cascaderoption.md) |
| 0.18 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.18 | 1 | [UploadFileList](naive-ui-uploadfilelist.md) |
| 0.19 | 1 | [DropdownDivider](naive-ui-dropdowndivider.md) |
| 0.19 | 1 | [DataTable](naive-ui-datatable.md) |
| 0.19 | 1 | [TransferHeader](naive-ui-src-legacy-transfer-src-transferheader-transferheader.md) |
| 0.19 | 1 | [RawPurePanel](../ant-design-ant-design/antd-rawpurepanel.md) |
| 0.19 | 2 | [RouterLinkStub · @vue/test-utils](../vuejs-test-utils/vue-test-utils-routerlinkstub.md), [RouterLinkStub · @vue/test-utils](../vuejs-test-utils/vue-test-utils-routerlinkstub.md) |
| 0.19 | 1 | [DatePicker](naive-ui-datepicker.md) |
| 0.19 | 1 | [ToggleButton](naive-ui-togglebutton.md) |
| 0.19 | 1 | [LogLoader](naive-ui-logloader.md) |
| 0.19 | 2 | [FloatingOverlay · @floating-ui/react](../floating-ui-floating-ui/floating-ui-react-floatingoverlay.md), [FloatingOverlay · @floating-ui/react](../floating-ui-floating-ui/floating-ui-react-floatingoverlay.md) |
| 0.20 | 1 | [DropdownRenderOption](naive-ui-dropdownrenderoption.md) |
| 0.20 | 1 | [Col](naive-ui-col.md) |
| 0.20 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |
| 0.20 | 1 | [MenuDivider](naive-ui-menudivider.md) |
| 0.20 | 1 | [Month](naive-ui-month.md) |
| 0.20 | 1 | [Stepper.Input](../leboncoin-spark-web/spark-ui-components-stepper-input.md) |
| 0.20 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2015-ui-removescroll.md) |
| 0.20 | 1 | [Shell](../tailwindlabs-headlessui/playground-react-shell.md) |
| 0.20 | 1 | [InputOTP.Separator](../leboncoin-spark-web/spark-ui-components-inputotp-separator.md) |
| 0.20 | 1 | [NzMessageContainer](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmessagecontainer.md) |
| 0.20 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) |
| 0.20 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) |
| 0.20 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.20 | 1 | [Page](../tailwindlabs-headlessui/playground-react-page.md) |
| 0.20 | 1 | [Wave](naive-ui-wave.md) |
| 0.20 | 1 | [TransitionChild](../tailwindlabs-headlessui/headlessui-react-transitionchild.md) |
| 0.20 | 1 | [Switch](../tailwindlabs-headlessui/playground-vue-switch.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/tree/src/TreeNode.tsx`
- Read on 2026-12-02
- Fingerprint `af8514f8f04d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
