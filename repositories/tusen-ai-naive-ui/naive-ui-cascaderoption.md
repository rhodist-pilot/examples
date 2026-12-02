---
component: tusen-ai/naive-ui#src/cascader/src/CascaderOption.tsx:CascaderOption
name: CascaderOption
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 55.11
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.9053
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.3641
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 17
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
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - NG-ZORRO/ng-zorro-antd#components/cron-expression/cron-expression-label.component.ts:NzCronExpressionLabel
  - tusen-ai/naive-ui#src/log/src/LogLoader.tsx:LogLoader
  - tusen-ai/naive-ui#src/heatmap/src/ColorIndicator.tsx:ColorIndicator
  - tusen-ai/naive-ui#src/tree/src/TreeNode.tsx:TreeNode
  - vuejs/test-utils#dist/vue-test-utils.esm-bundler.mjs:RouterLinkStub
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: ecf9246189b5
---

# CascaderOption

[← all components](../../README.md) · 55.1 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title CascaderOption
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["CascaderOption"]{1.000, 0.500, 0.143, 0.000, 0.364, 0.905, 1.000, 0.000, 0.750, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 3 | 50%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 36%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 91% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: tmNode. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'tmNode', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 60625 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: tmNode. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Complexity | Code Quality | 40% | No function in the component is too complex to follow. | The most complex function scores 22 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Compressed bundle size | Performance | 50% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 10226 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ span
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title CascaderOption
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CascaderOption: [0.93, 0.50] radius: 8, color: #1a7f37
    NzCronExpressionLabel: [0.82, 0.90]
    LogLoader: [0.69, 0.58]
    ColorIndicator: [0.55, 0.63]
    TreeNode: [0.26, 0.53]
    RouterLinkStub · vue/test-utils +1 tied: [0.21, 0.60]
    FloatingOverlay · floating-ui/react +1 tied: [0.15, 0.49]
    DropdownRenderOption: [0.13, 0.57]
    SwitchOff +1 tied: [0.08, 0.61]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.16 | 1 | [NzCronExpressionLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionlabel.md) |
| 0.17 | 1 | [LogLoader](naive-ui-logloader.md) |
| 0.17 | 1 | [ColorIndicator](naive-ui-colorindicator.md) |
| 0.18 | 1 | [TreeNode](naive-ui-treenode.md) |
| 0.18 | 2 | [RouterLinkStub · @vue/test-utils](../vuejs-test-utils/vue-test-utils-routerlinkstub.md), [RouterLinkStub · @vue/test-utils](../vuejs-test-utils/vue-test-utils-routerlinkstub.md) |
| 0.18 | 2 | [FloatingOverlay · @floating-ui/react](../floating-ui-floating-ui/floating-ui-react-floatingoverlay.md), [FloatingOverlay · @floating-ui/react](../floating-ui-floating-ui/floating-ui-react-floatingoverlay.md) |
| 0.18 | 1 | [DropdownRenderOption](naive-ui-dropdownrenderoption.md) |
| 0.18 | 2 | [SwitchOff](../huntabyte-bits-ui/docs-switchoff.md), [SwitchOn](../huntabyte-bits-ui/docs-switchon.md) |
| 0.19 | 1 | [UploadTrigger](naive-ui-uploadtrigger.md) |
| 0.19 | 1 | [MenuDivider](naive-ui-menudivider.md) |
| 0.19 | 1 | [Switch](../tailwindlabs-headlessui/playground-vue-switch.md) |
| 0.19 | 1 | [InputOTPSlot](../leboncoin-spark-ios/sparkcomponentinputotp-inputotpslot.md) |
| 0.19 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |
| 0.19 | 1 | [DropdownDivider](naive-ui-dropdowndivider.md) |
| 0.19 | 1 | [WaMarkdown](../shoelace-style-webawesome/awesome-me-webawesome-wamarkdown.md) |
| 0.19 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.19 | 1 | [SparkUIDivider](../leboncoin-spark-ios/spark-sparkuidivider.md) |
| 0.19 | 2 | [SliderDemo](../huntabyte-bits-ui/docs-sliderdemo.md), [SliderDemoVertical](../huntabyte-bits-ui/docs-sliderdemovertical.md) |
| 0.20 | 1 | [ContentView](../leboncoin-spark-ios/spark-contentview.md) |
| 0.20 | 1 | [Col](naive-ui-col.md) |
| 0.20 | 1 | [InputOTP.Separator](../leboncoin-spark-web/spark-ui-components-inputotp-separator.md) |
| 0.20 | 1 | [NotificationContainer](naive-ui-notificationcontainer.md) |
| 0.20 | 1 | [MeterDemo](../huntabyte-bits-ui/docs-meterdemo.md) |
| 0.20 | 1 | [InputGroupLabel](naive-ui-inputgrouplabel.md) |
| 0.21 | 1 | [ContextMenuTrigger](../radix-ui-primitives/radix-ui-react-context-menu-contextmenutrigger.md) |
| 0.21 | 4 | [A](naive-ui-a.md), [InputGroup](naive-ui-inputgroup.md), [LayoutHeader](naive-ui-layoutheader.md), [UploadDragger](naive-ui-uploaddragger.md) |
| 0.21 | 1 | [Wave](naive-ui-wave.md) |
| 0.21 | 1 | [Tab](naive-ui-tab.md) |
| 0.21 | 1 | [MainTable](naive-ui-maintable.md) |
| 0.21 | 1 | [Message](naive-ui-message.md) |
| 0.21 | 1 | [InputOTP.Group](../leboncoin-spark-web/spark-ui-components-inputotp-group.md) |
| 0.21 | 1 | [RefOptionList](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) |
| 0.21 | 1 | [NzListItemMetaDescription](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetadescription.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/cascader/src/CascaderOption.tsx`
- Read on 2026-12-02
- Fingerprint `ecf9246189b5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
