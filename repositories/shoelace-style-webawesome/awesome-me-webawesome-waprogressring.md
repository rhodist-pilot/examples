---
component: shoelace-style/webawesome#packages/webawesome/src/components/progress-ring/progress-ring.ts:WaProgressRing
name: WaProgressRing
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 73.75
dimensions:
  accessibility: 0.6667
  api-design: 0.8
  code-quality: 0.9167
  composition: 1
  dependencies: 0.5
  documentation: 0.2857
  i18n: null
  performance: 0.1667
  resilience: 1
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - labels-from-page
  - no-known-vulnerabilities
  - semantic-elements
  - state-coverage
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/progress-bar/progress-bar.ts:WaProgressBar
  - shoelace-style/webawesome#packages/webawesome/src/components/spinner/spinner.ts:WaSpinner
  - NG-ZORRO/ng-zorro-antd#components/alert/alert-marquee.component.ts:NzAlertMarquee
  - shoelace-style/webawesome#packages/webawesome/src/components/tab-panel/tab-panel.ts:WaTabPanel
  - vendor/ui-kit#src/Spinner.tsx:Spinner
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 4c9ad3766b6b
---

# WaProgressRing

[← all components](../../README.md) · 73.8 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaProgressRing
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaProgressRing"]{0.667, 1.000, 0.800, 0.286, 0.700, 0.167, 0.917, 0.500, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 4 of 6 | 67%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put what the page passes — its attributes on the web, the modifier in Jetpack Compose — on the element that carries the component's role, or accept a label and a description as inputs and set them there. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Typed inputs | API Design | 50% | Every input declares its type. | Add types to every public input. Untyped: label. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div           role="progressbar"  ·  aria-label="(dynamic)"  ·  aria-describedby="label"  ·  aria-valuemin="0"  ·  aria-valuemax="100"  ·  aria-valuenow="(dynamic)"
├─ svg
│  ├─ circle
│  └─ circle
└─ slot       slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **circle** — Rhodist could not tell what kind of element \<circle> is.
- (~) **circle** — Rhodist could not tell what kind of element \<circle> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaProgressRing
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaProgressRing: [0.93, 0.50] radius: 8, color: #1a7f37
    WaProgressBar: [0.82, 0.53]
    WaSpinner: [0.48, 0.33]
    NzAlertMarquee: [0.21, 0.90]
    WaTabPanel: [0.19, 0.58]
    Spinner: [0.17, 0.37]
    Progress: [0.08, 0.64]
    ProgressIcon: [0.08, 0.70]
    Loading: [0.08, 0.33]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.18 | 1 | [WaProgressBar](awesome-me-webawesome-waprogressbar.md) |
| 0.24 | 1 | [WaSpinner](awesome-me-webawesome-waspinner.md) |
| 0.28 | 1 | [NzAlertMarquee](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzalertmarquee.md) |
| 0.29 | 1 | [WaTabPanel](awesome-me-webawesome-watabpanel.md) |
| 0.29 | 1 | [Spinner](../vendor-ui-kit/vendor-ui-kit-spinner.md) |
| 0.30 | 1 | [Progress](../radix-ui-primitives/radix-ui-react-progress-progress.md) |
| 0.30 | 1 | [ProgressIcon](../ant-design-ant-design/antd-progressicon.md) |
| 0.30 | 1 | [Loading](../tusen-ai-naive-ui/naive-ui-loading.md) |
| 0.31 | 1 | [XCom](../huntabyte-bits-ui/docs-xcom.md) |
| 0.31 | 1 | [Typography.Paragraph](../ant-design-ant-design/antd-typography-paragraph.md) |
| 0.31 | 1 | [Typography.Link](../ant-design-ant-design/antd-typography-link.md) |
| 0.31 | 1 | [UploadFileList](../tusen-ai-naive-ui/naive-ui-uploadfilelist.md) |
| 0.32 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.32 | 2 | [File](../tusen-ai-naive-ui/naive-ui-file.md), [Photo](../tusen-ai-naive-ui/naive-ui-photo.md) |
| 0.32 | 4 | [ArrowUp](../tusen-ai-naive-ui/naive-ui-arrowup.md), [Checkmark](../tusen-ai-naive-ui/naive-ui-checkmark.md), [MaximizeIcon](../tusen-ai-naive-ui/naive-ui-maximizeicon.md), [ResizeSmall](../tusen-ai-naive-ui/naive-ui-resizesmall.md) |
| 0.32 | 5 | [ArrowDown](../tusen-ai-naive-ui/naive-ui-arrowdown.md), [FastBackward](../tusen-ai-naive-ui/naive-ui-fastbackward.md), [FastForward](../tusen-ai-naive-ui/naive-ui-fastforward.md), [Filter](../tusen-ai-naive-ui/naive-ui-filter.md), [More](../tusen-ai-naive-ui/naive-ui-more.md) |
| 0.32 | 3 | [ArrowBack](../tusen-ai-naive-ui/naive-ui-arrowback.md), [Empty](../tusen-ai-naive-ui/naive-ui-src-internal-icons-empty-empty.md), [MinimizeIcon](../tusen-ai-naive-ui/naive-ui-minimizeicon.md) |
| 0.32 | 9 | [Add](../tusen-ai-naive-ui/naive-ui-add.md), [Backward](../tusen-ai-naive-ui/naive-ui-backward.md), [ChevronDownFilled](../tusen-ai-naive-ui/naive-ui-chevrondownfilled.md), [ChevronLeft](../tusen-ai-naive-ui/naive-ui-chevronleft.md), [ChevronRight](../tusen-ai-naive-ui/naive-ui-chevronright.md), [Forward](../tusen-ai-naive-ui/naive-ui-forward.md) and 3 more |
| 0.32 | 1 | [MultipleCircle](../tusen-ai-naive-ui/naive-ui-multiplecircle.md) |
| 0.32 | 1 | [EyeOff](../tusen-ai-naive-ui/naive-ui-eyeoff.md) |
| 0.32 | 1 | [Arrow](../radix-ui-primitives/radix-ui-react-arrow-arrow.md) |
| 0.32 | 1 | [CascaderSubmenu](../tusen-ai-naive-ui/naive-ui-cascadersubmenu.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 9. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/webawesome/src/components/progress-ring/progress-ring.ts`
- Read on 2026-12-02
- Fingerprint `4c9ad3766b6b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
