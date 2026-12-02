---
component: wobsoriano/svelte-sonner#dist/Icon.svelte:Icon
name: Icon
repository: wobsoriano/svelte-sonner
origin: installed
owner: sorianorobertc@gmail.com
ownerSource: manifest
version: 1.2.3
score: 71.44
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.9875
  composition: 0.375
  dependencies: 1
  documentation: 0.3125
  i18n: null
  performance: 1
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - input-documentation
  - style-overrides
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/linear/icons/assign-to-me.svelte:AssignToMe
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/linear/icons/change-priority.svelte:ChangePriority
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/vercel/icons/projects.svelte:Projects
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/vercel/icons/teams.svelte:Teams
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/linear/icons/change-status.svelte:ChangeStatus
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 05d6f2beb721
---

# Icon

[← all components](../../README.md) · 71.4 · svelte · wobsoriano/svelte-sonner

**Author:** <sorianorobertc@gmail.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Icon
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Icon"]{1.000, 0.800, 0.313, 0.000, 1.000, 0.988, 1.000, 1.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 2 of 7 | 31%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 5 of 5 | 100% |
| Code Quality | 0.08 | 70% | 7 of 7 | 99% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: type. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).

## What it renders

9 elements, nested 2 deep: 0 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
svg      when type is 'success'
└─ path
svg      when type is not 'success' and type is 'error'
└─ path
svg      when type is not 'success' and type is not 'error' and type is 'info'
└─ path
svg      when type is not 'success' and type is not 'error' and type is not 'info' and type is 'warning'
├─ path
└─ path
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Icon
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Icon: [0.93, 0.50] radius: 8, color: #1a7f37
    AssignToMe +1 tied: [0.82, 0.10]
    Projects +1 tied: [0.80, 0.10]
    ChangeStatus +4 tied: [0.77, 0.10]
    Docs +1 tied: [0.72, 0.10]
    AssignTo +21 tied: [0.65, 0.10]
    MobileMenuIcon: [0.39, 0.23]
    Vercel: [0.13, 0.28]
    Slack: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.18 | 2 | [AssignToMe](../huntabyte-bits-ui/docs-assigntome.md), [ChangePriority](../huntabyte-bits-ui/docs-changepriority.md) |
| 0.18 | 2 | [Projects](../huntabyte-bits-ui/docs-components-examples-command-vercel-icons-projects-da4b53fe-projects.md), [Teams](../huntabyte-bits-ui/docs-teams.md) |
| 0.18 | 5 | [ChangeStatus](../huntabyte-bits-ui/docs-changestatus.md), [Contact](../huntabyte-bits-ui/docs-contact.md), [Copy](../huntabyte-bits-ui/docs-copy.md), [Plus](../huntabyte-bits-ui/docs-plus.md), [Youtube](../huntabyte-bits-ui/docs-youtube.md) |
| 0.18 | 2 | [Docs](../huntabyte-bits-ui/docs-docs.md), [Figma](../huntabyte-bits-ui/docs-figma.md) |
| 0.18 | 22 | [AssignTo](../huntabyte-bits-ui/docs-assignto.md), [Avatar](../huntabyte-bits-ui/docs-avatar.md), [Badge](../huntabyte-bits-ui/docs-docs-src-lib-components-examples-command-framer-icons-badge-badge.md), [Button](../huntabyte-bits-ui/docs-docs-src-lib-components-examples-command-framer-icons-button-button.md), [ChangeLabels](../huntabyte-bits-ui/docs-changelabels.md), [Container](../huntabyte-bits-ui/docs-container.md) and 16 more |
| 0.18 | 1 | [MobileMenuIcon](../huntabyte-bits-ui/docs-mobilemenuicon.md) |
| 0.19 | 1 | [Vercel](../huntabyte-bits-ui/docs-vercel.md) |
| 0.19 | 1 | [Slack](../huntabyte-bits-ui/docs-slack.md) |
| 0.19 | 1 | [Simple](../ant-design-ant-design/antd-simple.md) |
| 0.19 | 1 | [Empty](../ant-design-ant-design/antd-components-empty-empty-empty.md) |
| 0.21 | 2 | [AccountFill](../leboncoin-spark-web/spark-ui-icons-accountfill.md), [AccountOutline](../leboncoin-spark-web/spark-ui-icons-accountoutline.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 22. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `dist/Icon.svelte`
- Read on 2026-12-02
- Fingerprint `05d6f2beb721`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
