---
component: huntabyte/bits-ui#docs/src/lib/components/icons/claude.svelte:Claude
name: Claude
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 62.11
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.9167
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 1
  resilience: null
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
  - import-hygiene
  - state-coverage
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/icons/github.svelte:Github
  - huntabyte/bits-ui#docs/src/lib/components/icons/x-com.svelte:XCom
  - huntabyte/bits-ui#docs/src/lib/components/icons/logo.svelte:Logo
  - tusen-ai/naive-ui#src/_internal/icons/Add.tsx:Add
  - tusen-ai/naive-ui#src/_internal/icons/Backward.tsx:Backward
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: ca8ecef9e1ea
---

# Claude

[← all components](../../README.md) · 62.1 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Claude
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["Claude"]{1.000, 0.500, 0.000, 0.000, 1.000, 0.917, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 1 | 100% |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 2 | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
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
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
svg
└─ path
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **path** — Rhodist could not tell what kind of element \<path> is.

## What it is built on

This component renders no other component.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [Github](docs-docs-src-lib-components-icons-github-github.md) | identical |

## How it compares

```mermaid
quadrantChart
    title Claude
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Claude +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    XCom: [0.82, 0.61]
    Logo: [0.54, 0.52]
    Add +8 tied: [0.23, 0.57]
    ArrowBack +2 tied: [0.22, 0.60]
    Arrow: [0.18, 0.90]
    ArrowUp +3 tied: [0.15, 0.59]
    File: [0.13, 0.57]
    Photo: [0.08, 0.57]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [Github · docs](docs-docs-src-lib-components-icons-github-github.md) |
| 0.04 | 1 | [XCom](docs-xcom.md) |
| 0.06 | 1 | [Logo](docs-docs-src-lib-components-icons-logo-logo.md) |
| 0.08 | 9 | [Add](../tusen-ai-naive-ui/naive-ui-add.md), [Backward](../tusen-ai-naive-ui/naive-ui-backward.md), [ChevronDownFilled](../tusen-ai-naive-ui/naive-ui-chevrondownfilled.md), [ChevronLeft](../tusen-ai-naive-ui/naive-ui-chevronleft.md), [ChevronRight](../tusen-ai-naive-ui/naive-ui-chevronright.md), [Forward](../tusen-ai-naive-ui/naive-ui-forward.md) and 3 more |
| 0.08 | 3 | [ArrowBack](../tusen-ai-naive-ui/naive-ui-arrowback.md), [Empty](../tusen-ai-naive-ui/naive-ui-src-internal-icons-empty-empty.md), [MinimizeIcon](../tusen-ai-naive-ui/naive-ui-minimizeicon.md) |
| 0.08 | 1 | [Arrow](../radix-ui-primitives/radix-ui-react-arrow-arrow.md) |
| 0.08 | 4 | [ArrowUp](../tusen-ai-naive-ui/naive-ui-arrowup.md), [Checkmark](../tusen-ai-naive-ui/naive-ui-checkmark.md), [MaximizeIcon](../tusen-ai-naive-ui/naive-ui-maximizeicon.md), [ResizeSmall](../tusen-ai-naive-ui/naive-ui-resizesmall.md) |
| 0.09 | 1 | [File](../tusen-ai-naive-ui/naive-ui-file.md) |
| 0.09 | 1 | [Photo](../tusen-ai-naive-ui/naive-ui-photo.md) |
| 0.09 | 1 | [EyeOff](../tusen-ai-naive-ui/naive-ui-eyeoff.md) |
| 0.10 | 5 | [ArrowDown](../tusen-ai-naive-ui/naive-ui-arrowdown.md), [FastBackward](../tusen-ai-naive-ui/naive-ui-fastbackward.md), [FastForward](../tusen-ai-naive-ui/naive-ui-fastforward.md), [Filter](../tusen-ai-naive-ui/naive-ui-filter.md), [More](../tusen-ai-naive-ui/naive-ui-more.md) |
| 0.11 | 1 | [StopLoadingIcon](../ant-design-x/ant-design-x-stoploadingicon.md) |
| 0.11 | 11 | [AssignTo](docs-assignto.md), [Avatar](docs-avatar.md), [Badge](docs-docs-src-lib-components-examples-command-framer-icons-badge-badge.md), [Button](docs-docs-src-lib-components-examples-command-framer-icons-button-button.md), [ChangeLabels](docs-changelabels.md), [Container](docs-container.md) and 5 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 11. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/icons/claude.svelte`
- Read on 2026-12-02
- Fingerprint `ca8ecef9e1ea`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
