---
component: ant-design/ant-design#components/empty/empty.tsx:Empty
name: Empty
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 67.2
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.2
  i18n: 0
  performance: 0.5
  resilience: null
  security: 1
  testing: 0.54
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - style-overrides
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/empty/simple.tsx:Simple
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/vercel/icons/docs.svelte:Docs
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/icons/figma.svelte:Figma
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/vercel/icons/projects.svelte:Projects
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/vercel/icons/teams.svelte:Teams
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 1ee2e08ffa21
---

# Empty

[← all components](../../README.md) · 67.2 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Empty
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Empty"]{1.000, 0.500, 0.200, 0.540, 0.500, 1.000, 1.000, 0.000, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 1 of 5 | 20%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 54%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

12 elements, nested 4 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
svg
├─ title          text from computed
└─ g
   ├─ g
   │  ├─ ellipse
   │  ├─ path
   │  ├─ path
   │  └─ path
   ├─ path
   └─ g
      ├─ circle
      └─ path
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **title** — Rhodist could not tell what kind of element \<title> is.
- (~) **g** — Rhodist could not tell what kind of element \<g> is.
- (~) **g** — Rhodist could not tell what kind of element \<g> is.
- (~) **ellipse** — Rhodist could not tell what kind of element \<ellipse> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **g** — Rhodist could not tell what kind of element \<g> is.
- (~) **circle** — Rhodist could not tell what kind of element \<circle> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Empty
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Empty: [0.93, 0.50] radius: 8, color: #1a7f37
    Simple: [0.82, 0.50]
    Docs +1 tied: [0.22, 0.10]
    Projects +1 tied: [0.21, 0.10]
    AssignToMe +1 tied: [0.18, 0.10]
    Slack: [0.16, 0.10]
    ChangeStatus +4 tied: [0.14, 0.10]
    MobileMenuIcon: [0.09, 0.33]
    AssignTo +21 tied: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.03 | 1 | [Simple](antd-simple.md) |
| 0.08 | 2 | [Docs](../huntabyte-bits-ui/docs-docs.md), [Figma](../huntabyte-bits-ui/docs-figma.md) |
| 0.08 | 2 | [Projects](../huntabyte-bits-ui/docs-components-examples-command-vercel-icons-projects-da4b53fe-projects.md), [Teams](../huntabyte-bits-ui/docs-teams.md) |
| 0.09 | 2 | [AssignToMe](../huntabyte-bits-ui/docs-assigntome.md), [ChangePriority](../huntabyte-bits-ui/docs-changepriority.md) |
| 0.09 | 1 | [Slack](../huntabyte-bits-ui/docs-slack.md) |
| 0.09 | 5 | [ChangeStatus](../huntabyte-bits-ui/docs-changestatus.md), [Contact](../huntabyte-bits-ui/docs-contact.md), [Copy](../huntabyte-bits-ui/docs-copy.md), [Plus](../huntabyte-bits-ui/docs-plus.md), [Youtube](../huntabyte-bits-ui/docs-youtube.md) |
| 0.09 | 1 | [MobileMenuIcon](../huntabyte-bits-ui/docs-mobilemenuicon.md) |
| 0.09 | 22 | [AssignTo](../huntabyte-bits-ui/docs-assignto.md), [Avatar](../huntabyte-bits-ui/docs-avatar.md), [Badge](../huntabyte-bits-ui/docs-docs-src-lib-components-examples-command-framer-icons-badge-badge.md), [Button](../huntabyte-bits-ui/docs-docs-src-lib-components-examples-command-framer-icons-button-button.md), [ChangeLabels](../huntabyte-bits-ui/docs-changelabels.md), [Container](../huntabyte-bits-ui/docs-container.md) and 16 more |
| 0.10 | 1 | [Vercel](../huntabyte-bits-ui/docs-vercel.md) |
| 0.11 | 1 | [StopLoadingIcon](../ant-design-x/ant-design-x-stoploadingicon.md) |
| 0.12 | 1 | [Logo](../huntabyte-bits-ui/docs-docs-src-lib-components-icons-logo-logo.md) |
| 0.14 | 1 | [SvgConsistent](../huntabyte-bits-ui/docs-svgconsistent.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 22. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/empty/empty.tsx`
- Read on 2026-12-02
- Fingerprint `1ee2e08ffa21`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
