---
component: radix-ui/primitives#packages/react/arrow/src/arrow.tsx:Arrow
name: Arrow
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 1.1.17
score: 78.04
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.1
  i18n: 0
  performance: 1
  resilience: null
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: null
findings: 8
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - state-coverage
  - translatable-text
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tusen-ai/naive-ui#src/_internal/icons/Add.tsx:Add
  - tusen-ai/naive-ui#src/_internal/icons/Backward.tsx:Backward
  - tusen-ai/naive-ui#src/_internal/icons/ChevronDownFilled.tsx:ChevronDownFilled
  - tusen-ai/naive-ui#src/_internal/icons/ChevronLeft.tsx:ChevronLeft
  - tusen-ai/naive-ui#src/_internal/icons/ChevronRight.tsx:ChevronRight
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 212b970aa060
---

# Arrow

[← all components](../../README.md) · 78.0 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Arrow
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["Arrow"]{1.000, 1.000, 0.100, 0.700, 1.000, 1.000, 1.000, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 1 of 5 | 10%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 5 of 5 | 100% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Primitive.svg  text from computed
└─ polygon     when props.asChild is false
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **polygon** — Rhodist could not tell what kind of element \<polygon> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Primitive.svg | `@radix-ui/react-primitive` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Arrow
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Arrow: [0.93, 0.50] radius: 8, color: #1a7f37
    Add +8 tied: [0.82, 0.23]
    ArrowBack +2 tied: [0.79, 0.25]
    ArrowUp +3 tied: [0.65, 0.24]
    File: [0.63, 0.23]
    Photo: [0.53, 0.23]
    EyeOff: [0.49, 0.23]
    ArrowDown +4 tied: [0.30, 0.23]
    Claude +1 tied: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.03 | 9 | [Add](../tusen-ai-naive-ui/naive-ui-add.md), [Backward](../tusen-ai-naive-ui/naive-ui-backward.md), [ChevronDownFilled](../tusen-ai-naive-ui/naive-ui-chevrondownfilled.md), [ChevronLeft](../tusen-ai-naive-ui/naive-ui-chevronleft.md), [ChevronRight](../tusen-ai-naive-ui/naive-ui-chevronright.md), [Forward](../tusen-ai-naive-ui/naive-ui-forward.md) and 3 more |
| 0.03 | 3 | [ArrowBack](../tusen-ai-naive-ui/naive-ui-arrowback.md), [Empty](../tusen-ai-naive-ui/naive-ui-src-internal-icons-empty-empty.md), [MinimizeIcon](../tusen-ai-naive-ui/naive-ui-minimizeicon.md) |
| 0.04 | 4 | [ArrowUp](../tusen-ai-naive-ui/naive-ui-arrowup.md), [Checkmark](../tusen-ai-naive-ui/naive-ui-checkmark.md), [MaximizeIcon](../tusen-ai-naive-ui/naive-ui-maximizeicon.md), [ResizeSmall](../tusen-ai-naive-ui/naive-ui-resizesmall.md) |
| 0.05 | 1 | [File](../tusen-ai-naive-ui/naive-ui-file.md) |
| 0.05 | 1 | [Photo](../tusen-ai-naive-ui/naive-ui-photo.md) |
| 0.05 | 1 | [EyeOff](../tusen-ai-naive-ui/naive-ui-eyeoff.md) |
| 0.07 | 5 | [ArrowDown](../tusen-ai-naive-ui/naive-ui-arrowdown.md), [FastBackward](../tusen-ai-naive-ui/naive-ui-fastbackward.md), [FastForward](../tusen-ai-naive-ui/naive-ui-fastforward.md), [Filter](../tusen-ai-naive-ui/naive-ui-filter.md), [More](../tusen-ai-naive-ui/naive-ui-more.md) |
| 0.08 | 2 | [Claude](../huntabyte-bits-ui/docs-claude.md), [Github · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-icons-github-github.md) |
| 0.09 | 1 | [XCom](../huntabyte-bits-ui/docs-xcom.md) |
| 0.10 | 1 | [Logo](../huntabyte-bits-ui/docs-docs-src-lib-components-icons-logo-logo.md) |
| 0.14 | 1 | [StopLoadingIcon](../ant-design-x/ant-design-x-stoploadingicon.md) |
| 0.14 | 11 | [AssignTo](../huntabyte-bits-ui/docs-assignto.md), [Avatar](../huntabyte-bits-ui/docs-avatar.md), [Badge](../huntabyte-bits-ui/docs-docs-src-lib-components-examples-command-framer-icons-badge-badge.md), [Button](../huntabyte-bits-ui/docs-docs-src-lib-components-examples-command-framer-icons-button-button.md), [ChangeLabels](../huntabyte-bits-ui/docs-changelabels.md), [Container](../huntabyte-bits-ui/docs-container.md) and 5 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 11. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/arrow/src/arrow.tsx`
- Read on 2026-12-02
- Fingerprint `212b970aa060`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
