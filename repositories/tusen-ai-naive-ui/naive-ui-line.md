---
component: tusen-ai/naive-ui#src/progress/src/Line.tsx:Line
name: Line
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 65.79
dimensions:
  accessibility: 0.8
  api-design: 0.7455
  code-quality: 0.9684
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.8137
  resilience: 0.2963
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 14
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - required-input-defaults
  - semantic-elements
  - semver-compliance
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/progress/src/MultipleCircle.tsx:MultipleCircle
  - tusen-ai/naive-ui#src/progress/src/Circle.tsx:Circle
  - tusen-ai/naive-ui#src/drawer/src/DrawerContent.tsx:DrawerContent
  - tusen-ai/naive-ui#src/menu/src/MenuOptionContent.tsx:MenuOptionContent
  - tusen-ai/naive-ui#src/progress/src/Progress.tsx:Progress
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 283b29eac2b2
---

# Line

[← all components](../../README.md) · 65.8 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Line
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Line"]{0.800, 1.000, 0.746, 0.143, 0.000, 0.814, 0.968, 1.000, 0.296, 1.000, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 4 of 5 · 1 could not be checked | 80% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 75% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 1 could not be checked | 81% |
| Code Quality | 0.08 | 70% | 8 of 8 | 97% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 30%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: clsPrefix, percentage, railColor, railStyle, fillColor, status, indicatorPlacement, indicatorTextColor, unit, processing, showIndicator, height, railBorderRadius, fillBorderRadius. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'status', 'indicatorPlacement', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: slot 'default' was added shipped as a patch bump; ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input defaults | API Design | 44% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 44% | Every optional input can be left out without breaking the component. | Add defensive access for the 5 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Input count | API Design | 60% | The component takes few enough inputs to be understood at a glance. | The component takes 14 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

11 elements, nested 6 deep: 0 interactive, 5 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div                 role="none"
├─ div              aria-hidden="true"
│  └─ div
│     └─ div
│        └─ div
│           └─ div  conditionally rendered
└─ div              conditionally rendered
   ├─ div           conditionally rendered  ·  role="none"
   ├─ div           conditionally rendered  ·  role="none"
   └─ div           conditionally rendered  ·  aria-hidden="true"
      └─ NBaseIcon
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| NBaseIcon | `../../_internal` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Progress](naive-ui-progress.md) | 62.6 |

## How it compares

```mermaid
quadrantChart
    title Line
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Line: [0.93, 0.50] radius: 8, color: #1a7f37
    MultipleCircle: [0.82, 0.57]
    Circle: [0.76, 0.53]
    DrawerContent: [0.46, 0.48]
    MenuOptionContent: [0.42, 0.48]
    Progress: [0.19, 0.43]
    Space: [0.13, 0.50]
    WaTabPanel: [0.09, 0.88]
    TabPanel: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [MultipleCircle](naive-ui-multiplecircle.md) |
| 0.23 | 1 | [Circle](naive-ui-circle.md) |
| 0.29 | 1 | [DrawerContent](naive-ui-drawercontent.md) |
| 0.30 | 1 | [MenuOptionContent](naive-ui-menuoptioncontent.md) |
| 0.34 | 1 | [Progress](naive-ui-progress.md) |
| 0.35 | 1 | [Space](naive-ui-space.md) |
| 0.36 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.36 | 1 | [TabPanel](../tailwindlabs-headlessui/headlessui-vue-tabpanel.md) |
| 0.36 | 1 | [NzTreeNodeTitle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodetitle.md) |
| 0.36 | 1 | [DropdownMenu](naive-ui-dropdownmenu.md) |
| 0.36 | 1 | [NzAlertMarquee](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzalertmarquee.md) |
| 0.36 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.37 | 1 | [Label.RequiredIndicator](../leboncoin-spark-web/spark-ui-components-label-requiredindicator.md) |
| 0.37 | 1 | [NzFormControl](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformcontrol.md) |
| 0.37 | 1 | [Flex](naive-ui-flex.md) |
| 0.37 | 1 | [Carousel](../ant-design-ant-design/antd-carousel.md) |
| 0.37 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |
| 0.38 | 1 | [TransferListItem · naive-ui](naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) |
| 0.38 | 1 | [CollapseItem](naive-ui-collapseitem.md) |
| 0.38 | 1 | [Result](naive-ui-result.md) |
| 0.38 | 1 | [Loading](naive-ui-loading.md) |
| 0.38 | 1 | [Thing](naive-ui-thing.md) |
| 0.38 | 1 | [NotificationProvider](naive-ui-notificationprovider.md) |
| 0.38 | 1 | [NzCardMeta](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcardmeta.md) |
| 0.38 | 1 | [TransferListItem · naive-ui](naive-ui-src-legacy-transfer-src-transferlistitem-transferlistitem.md) |
| 0.39 | 1 | [TimelineItem](naive-ui-timelineitem.md) |
| 0.39 | 1 | [QrCode](naive-ui-qrcode.md) |
| 0.39 | 1 | [Watermark](naive-ui-watermark.md) |
| 0.39 | 1 | [WaTab](../shoelace-style-webawesome/awesome-me-webawesome-watab.md) |
| 0.39 | 1 | [WaProgressBar](../shoelace-style-webawesome/awesome-me-webawesome-waprogressbar.md) |
| 0.39 | 1 | [MessageProvider](naive-ui-messageprovider.md) |
| 0.39 | 1 | [NzFloatButtonContent](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzfloatbuttoncontent.md) |
| 0.39 | 1 | [PopoverOverlay](../tailwindlabs-headlessui/headlessui-vue-popoveroverlay.md) |
| 0.39 | 1 | [Spin](naive-ui-spin.md) |
| 0.39 | 1 | [NzSliderHandle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsliderhandle.md) |
| 0.40 | 1 | [BreadcrumbItem](naive-ui-breadcrumbitem.md) |
| 0.40 | 1 | [Image](naive-ui-image.md) |
| 0.40 | 1 | [Time](naive-ui-time.md) |
| 0.40 | 1 | [NzImageView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzimageview.md) |
| 0.40 | 1 | [PageHeader](naive-ui-pageheader.md) |

## Where these numbers came from

- Source: `src/progress/src/Line.tsx`
- Read on 2026-12-02
- Fingerprint `283b29eac2b2`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
