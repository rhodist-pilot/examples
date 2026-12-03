---
component: ant-design/x#es/sender/components/LoadingButton/StopLoading.js:StopLoadingIcon
name: StopLoadingIcon
repository: ant-design/x
origin: installed
owner: null
ownerSource: null
version: 2.10.0
score: 56.76
dimensions:
  accessibility: null
  api-design: 0.25
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: 1
  performance: 0.5
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - required-input-defaults
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/icons/linear.svelte:Linear
  - huntabyte/bits-ui#docs/src/lib/components/icons/logo.svelte:Logo
  - ant-design/ant-design#components/empty/simple.tsx:Simple
  - huntabyte/bits-ui#docs/src/lib/components/icons/claude.svelte:Claude
  - huntabyte/bits-ui#docs/src/lib/components/icons/github.svelte:Github
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 984c401386cb
---

# StopLoadingIcon

[← all components](../../README.md) · 56.8 · react · ant-design/x

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title StopLoadingIcon
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["StopLoadingIcon"]{1.000, 0.250, 0.143, 0.000, 0.500, 1.000, 1.000, 1.000, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 3 | 25%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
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
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 13 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'className', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: className. |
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

6 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
svg
├─ title                text from prop
├─ rect
├─ circle
└─ circle
   └─ animateTransform
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **title** — Rhodist could not tell what kind of element \<title> is.
- (~) **rect** — Rhodist could not tell what kind of element \<rect> is.
- (~) **circle** — Rhodist could not tell what kind of element \<circle> is.
- (~) **circle** — Rhodist could not tell what kind of element \<circle> is.
- (~) **animateTransform** — Rhodist could not tell what kind of element \<animateTransform> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title StopLoadingIcon
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    StopLoadingIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    Linear: [0.82, 0.64]
    Logo: [0.23, 0.74]
    Simple: [0.21, 0.90]
    Claude +1 tied: [0.14, 0.70]
    Empty: [0.10, 0.90]
    AssignToMe +1 tied: [0.10, 0.68]
    Projects +1 tied: [0.09, 0.68]
    ChangeStatus +4 tied: [0.08, 0.68]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.08 | 1 | [Linear](../huntabyte-bits-ui/docs-linear.md) |
| 0.11 | 1 | [Logo](../huntabyte-bits-ui/docs-docs-src-lib-components-icons-logo-logo.md) |
| 0.11 | 1 | [Simple](../ant-design-ant-design/antd-simple.md) |
| 0.11 | 2 | [Claude](../huntabyte-bits-ui/docs-claude.md), [Github · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-icons-github-github.md) |
| 0.11 | 1 | [Empty](../ant-design-ant-design/antd-components-empty-empty-empty.md) |
| 0.12 | 2 | [AssignToMe](../huntabyte-bits-ui/docs-assigntome.md), [ChangePriority](../huntabyte-bits-ui/docs-changepriority.md) |
| 0.12 | 2 | [Projects](../huntabyte-bits-ui/docs-components-examples-command-vercel-icons-projects-da4b53fe-projects.md), [Teams](../huntabyte-bits-ui/docs-teams.md) |
| 0.12 | 5 | [ChangeStatus](../huntabyte-bits-ui/docs-changestatus.md), [Contact](../huntabyte-bits-ui/docs-contact.md), [Copy](../huntabyte-bits-ui/docs-copy.md), [Plus](../huntabyte-bits-ui/docs-plus.md), [Youtube](../huntabyte-bits-ui/docs-youtube.md) |
| 0.12 | 2 | [Docs](../huntabyte-bits-ui/docs-docs.md), [Figma](../huntabyte-bits-ui/docs-figma.md) |
| 0.12 | 22 | [AssignTo](../huntabyte-bits-ui/docs-assignto.md), [Avatar](../huntabyte-bits-ui/docs-avatar.md), [Badge](../huntabyte-bits-ui/docs-docs-src-lib-components-examples-command-framer-icons-badge-badge.md), [Button](../huntabyte-bits-ui/docs-docs-src-lib-components-examples-command-framer-icons-button-button.md), [ChangeLabels](../huntabyte-bits-ui/docs-changelabels.md), [Container](../huntabyte-bits-ui/docs-container.md) and 16 more |
| 0.12 | 1 | [XCom](../huntabyte-bits-ui/docs-xcom.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 22. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/sender/components/LoadingButton/StopLoading.js`
- Read on 2026-12-02
- Fingerprint `984c401386cb`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
