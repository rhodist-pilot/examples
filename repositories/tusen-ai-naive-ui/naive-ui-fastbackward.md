---
component: tusen-ai/naive-ui#src/_internal/icons/FastBackward.tsx:FastBackward
name: FastBackward
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 65.06
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.5
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 10
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - semver-compliance
  - state-coverage
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/_internal/icons/ArrowDown.tsx:ArrowDown
  - tusen-ai/naive-ui#src/_internal/icons/FastForward.tsx:FastForward
  - tusen-ai/naive-ui#src/_internal/icons/Filter.tsx:Filter
  - tusen-ai/naive-ui#src/_internal/icons/More.tsx:More
  - tusen-ai/naive-ui#src/_internal/icons/File.tsx:File
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: aedc4625fd2b
---

# FastBackward

[← all components](../../README.md) · 65.1 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title FastBackward
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["FastBackward"]{1.000, 1.000, 0.000, 0.000, 0.500, 1.000, 1.000, 0.750, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 4 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
svg
└─ g
   └─ g
      └─ path
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **g** — Rhodist could not tell what kind of element \<g> is.
- (~) **g** — Rhodist could not tell what kind of element \<g> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.

## What it is built on

This component renders no other component.

## Measures the same as

Rhodist measured this component as identical to 4 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [ArrowDown](naive-ui-arrowdown.md) | identical |
| [FastForward](naive-ui-fastforward.md) | identical |
| [Filter](naive-ui-filter.md) | identical |
| [More](naive-ui-more.md) | identical |

## How it compares

```mermaid
quadrantChart
    title FastBackward
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FastBackward +4 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    File: [0.82, 0.50]
    ArrowUp +3 tied: [0.82, 0.52]
    Photo: [0.76, 0.50]
    ArrowBack +2 tied: [0.47, 0.53]
    Add +8 tied: [0.47, 0.50]
    Arrow: [0.38, 0.90]
    EyeOff: [0.35, 0.50]
    Logo: [0.08, 0.44]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 4 | [ArrowDown](naive-ui-arrowdown.md), [FastForward](naive-ui-fastforward.md), [Filter](naive-ui-filter.md), [More](naive-ui-more.md) |
| 0.03 | 1 | [File](naive-ui-file.md) |
| 0.03 | 4 | [ArrowUp](naive-ui-arrowup.md), [Checkmark](naive-ui-checkmark.md), [MaximizeIcon](naive-ui-maximizeicon.md), [ResizeSmall](naive-ui-resizesmall.md) |
| 0.03 | 1 | [Photo](naive-ui-photo.md) |
| 0.06 | 3 | [ArrowBack](naive-ui-arrowback.md), [Empty](naive-ui-src-internal-icons-empty-empty.md), [MinimizeIcon](naive-ui-minimizeicon.md) |
| 0.06 | 9 | [Add](naive-ui-add.md), [Backward](naive-ui-backward.md), [ChevronDownFilled](naive-ui-chevrondownfilled.md), [ChevronLeft](naive-ui-chevronleft.md), [ChevronRight](naive-ui-chevronright.md), [Forward](naive-ui-forward.md) and 3 more |
| 0.07 | 1 | [Arrow](../radix-ui-primitives/radix-ui-react-arrow-arrow.md) |
| 0.07 | 1 | [EyeOff](naive-ui-eyeoff.md) |
| 0.09 | 1 | [Logo](../huntabyte-bits-ui/docs-docs-src-lib-components-icons-logo-logo.md) |
| 0.10 | 2 | [Claude](../huntabyte-bits-ui/docs-claude.md), [Github](../huntabyte-bits-ui/docs-docs-src-lib-components-icons-github-github.md) |
| 0.11 | 1 | [XCom](../huntabyte-bits-ui/docs-xcom.md) |
| 0.14 | 1 | [StopLoadingIcon](../ant-design-x/ant-design-x-stoploadingicon.md) |
| 0.14 | 1 | [Simple](../ant-design-ant-design/antd-simple.md) |
| 0.15 | 5 | [ChangeStatus](../huntabyte-bits-ui/docs-changestatus.md), [Contact](../huntabyte-bits-ui/docs-contact.md), [Copy](../huntabyte-bits-ui/docs-copy.md), [Plus](../huntabyte-bits-ui/docs-plus.md), [Youtube](../huntabyte-bits-ui/docs-youtube.md) |
| 0.15 | 5 | [AssignTo](../huntabyte-bits-ui/docs-assignto.md), [Avatar](../huntabyte-bits-ui/docs-avatar.md), [Badge](../huntabyte-bits-ui/docs-docs-src-lib-components-examples-command-framer-icons-badge-badge.md), [Button](../huntabyte-bits-ui/docs-docs-src-lib-components-examples-command-framer-icons-button-button.md), [ChangeLabels](../huntabyte-bits-ui/docs-changelabels.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 9. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/_internal/icons/FastBackward.tsx`
- Read on 2026-12-02
- Fingerprint `aedc4625fd2b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
