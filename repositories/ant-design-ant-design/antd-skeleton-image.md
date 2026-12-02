---
component: ant-design/ant-design#components/skeleton/Image.tsx:Skeleton.Image
name: Skeleton.Image
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 75.2
dimensions:
  accessibility: 1
  api-design: 0.5
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.2
  i18n: 0
  performance: 0.5
  resilience: null
  security: 1
  testing: 0.88
  token-compliance: 1
  versioning: 1
findings: 10
failing:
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
  - wobsoriano/svelte-sonner#dist/icons/CloseIcon.svelte:CloseIcon
  - wobsoriano/svelte-sonner#dist/icons/WarningIcon.svelte:WarningIcon
  - wobsoriano/svelte-sonner#dist/icons/ErrorIcon.svelte:ErrorIcon
  - wobsoriano/svelte-sonner#dist/icons/InfoIcon.svelte:InfoIcon
  - wobsoriano/svelte-sonner#dist/icons/SuccessIcon.svelte:SuccessIcon
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 573c04b83b43
---

# Skeleton.Image

[← all components](../../README.md) · 75.2 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Skeleton.Image
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Skeleton.Image"]{1.000, 1.000, 0.500, 0.200, 0.880, 0.500, 1.000, 1.000, 0.000, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 2 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 1 of 5 | 20%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 88% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 1 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SkeletonNode
└─ svg        aria-hidden="true"
   ├─ title   name "Image placeholder"
   └─ path
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **title** — Rhodist could not tell what kind of element \<title> is.
- (i) **title** — Text written directly into the component, not through translation.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| SkeletonNode | `./Node` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Skeleton.Image
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Skeleton.Image: [0.93, 0.50] radius: 8, color: #1a7f37
    CloseIcon +1 tied: [0.82, 0.16]
    ErrorIcon +2 tied: [0.80, 0.24]
    PanelArrow: [0.25, 0.90]
    MenuFilterGroup +1 tied: [0.22, 0.24]
    ArchiveIcon +31 tied: [0.08, 0.30]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 2 | [CloseIcon](../wobsoriano-svelte-sonner/svelte-sonner-closeicon.md), [WarningIcon](../wobsoriano-svelte-sonner/svelte-sonner-warningicon.md) |
| 0.17 | 3 | [ErrorIcon](../wobsoriano-svelte-sonner/svelte-sonner-erroricon.md), [InfoIcon](../wobsoriano-svelte-sonner/svelte-sonner-infoicon.md), [SuccessIcon](../wobsoriano-svelte-sonner/svelte-sonner-successicon.md) |
| 0.18 | 1 | [PanelArrow](antd-panelarrow.md) |
| 0.18 | 2 | [MenuFilterGroup](../mui-base-ui/base-ui-react-menufiltergroup.md), [MenuFilterRadioGroup](../mui-base-ui/base-ui-react-menufilterradiogroup.md) |
| 0.18 | 32 | [ArchiveIcon](../tailwindlabs-heroicons/heroicons-react-solid-esm-archiveicon-archiveicon.md), [BriefcaseIcon](../tailwindlabs-heroicons/heroicons-react-solid-esm-briefcaseicon-briefcaseicon.md), [CameraIcon](../tailwindlabs-heroicons/heroicons-react-outline-esm-cameraicon-cameraicon.md), [ChartPieIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-outline-esm-chartpieicon-chartpieicon.md), [ChartPieIcon · @heroicons/react](../tailwindlabs-heroicons/heroicons-react-solid-esm-chartpieicon-chartpieicon.md), [ChatAlt2Icon](../tailwindlabs-heroicons/heroicons-react-solid-esm-chatalt2icon-chatalt2icon.md) and 26 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 32. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/skeleton/Image.tsx`
- Read on 2026-12-02
- Fingerprint `573c04b83b43`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
