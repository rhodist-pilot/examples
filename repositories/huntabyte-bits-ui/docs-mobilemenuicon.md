---
component: huntabyte/bits-ui#docs/src/lib/components/navigation/mobile-menu-icon.svelte:MobileMenuIcon
name: MobileMenuIcon
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 64.83
dimensions:
  accessibility: null
  api-design: 0.75
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 1
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - input-documentation
  - state-coverage
  - style-overrides
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/vercel/icons/projects.svelte:Projects
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/vercel/icons/teams.svelte:Teams
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/linear/icons/assign-to-me.svelte:AssignToMe
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/linear/icons/change-priority.svelte:ChangePriority
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/vercel/icons/docs.svelte:Docs
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: d74e53b98d40
---

# MobileMenuIcon

[← all components](../../README.md) · 64.8 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title MobileMenuIcon
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["MobileMenuIcon"]{1.000, 0.750, 0.000, 0.000, 1.000, 1.000, 1.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 3 | 75% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 1 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

4 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: open. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## What it renders

5 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
svg
├─ line
├─ line
├─ line
└─ line
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **line** — Rhodist could not tell what kind of element \<line> is.
- (~) **line** — Rhodist could not tell what kind of element \<line> is.
- (~) **line** — Rhodist could not tell what kind of element \<line> is.
- (~) **line** — Rhodist could not tell what kind of element \<line> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title MobileMenuIcon
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    MobileMenuIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    Projects +1 tied: [0.82, 0.10]
    AssignToMe +3 tied: [0.80, 0.10]
    ChangeStatus +4 tied: [0.74, 0.10]
    AssignTo +21 tied: [0.65, 0.10]
    Slack: [0.55, 0.10]
    Vercel: [0.43, 0.64]
    Simple: [0.20, 0.78]
    Empty: [0.08, 0.78]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.04 | 2 | [Projects](docs-components-examples-command-vercel-icons-projects-da4b53fe-projects.md), [Teams](docs-teams.md) |
| 0.04 | 4 | [AssignToMe](docs-assigntome.md), [ChangePriority](docs-changepriority.md), [Docs](docs-docs.md), [Figma](docs-figma.md) |
| 0.05 | 5 | [ChangeStatus](docs-changestatus.md), [Contact](docs-contact.md), [Copy](docs-copy.md), [Plus](docs-plus.md), [Youtube](docs-youtube.md) |
| 0.05 | 22 | [AssignTo](docs-assignto.md), [Avatar](docs-avatar.md), [Badge](docs-docs-src-lib-components-examples-command-framer-icons-badge-badge.md), [Button](docs-docs-src-lib-components-examples-command-framer-icons-button-button.md), [ChangeLabels](docs-changelabels.md), [Container](docs-container.md) and 16 more |
| 0.06 | 1 | [Slack](docs-slack.md) |
| 0.07 | 1 | [Vercel](docs-vercel.md) |
| 0.09 | 1 | [Simple](../ant-design-ant-design/antd-simple.md) |
| 0.09 | 1 | [Empty](../ant-design-ant-design/antd-components-empty-empty-empty.md) |
| 0.12 | 3 | [AccountFill](../leboncoin-spark-web/spark-ui-icons-accountfill.md), [AccountOutline](../leboncoin-spark-web/spark-ui-icons-accountoutline.md), [Activity](../leboncoin-spark-web/spark-ui-icons-activity.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 22. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/navigation/mobile-menu-icon.svelte`
- Read on 2026-12-02
- Fingerprint `d74e53b98d40`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
