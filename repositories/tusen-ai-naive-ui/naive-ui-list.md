---
component: tusen-ai/naive-ui#src/list/src/List.tsx:List
name: List
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 69.63
dimensions:
  accessibility: null
  api-design: 0.9333
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.7555
  resilience: 1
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
  - input-documentation
  - semver-compliance
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/typography/src/ol.tsx:Ol
  - tusen-ai/naive-ui#src/typography/src/ul.tsx:Ul
  - vendor/chart-kit#dist/index.js:Legend
  - huntabyte/bits-ui#docs/src/lib/components/markdown/ol.svelte:Ol
  - huntabyte/bits-ui#docs/src/lib/components/markdown/ul.svelte:Ul
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 152c75fbc15c
---

# List

[← all components](../../README.md) · 69.6 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title List
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["List"]{1.000, 0.933, 0.143, 0.000, 0.755, 1.000, 1.000, 1.000, 0.750, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 93% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 1 could not be checked | 76% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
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
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: size, bordered, clickable, hoverable, showDivider. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ul
├─ div  conditionally rendered
└─ div  conditionally rendered
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title List
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    List: [0.93, 0.50] radius: 8, color: #1a7f37
    Ol · naive-ui +1 tied: [0.82, 0.54]
    Legend: [0.35, 0.49]
    Ol · docs +1 tied: [0.21, 0.10]
    Empty: [0.17, 0.39]
    LayoutFooter: [0.15, 0.51]
    TooltipDemoCustom: [0.11, 0.18]
    Separator: [0.10, 0.87]
    Col: [0.08, 0.42]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 2 | [Ol · naive-ui](naive-ui-ol.md), [Ul · naive-ui](naive-ui-ul.md) |
| 0.23 | 1 | [Legend](../vendor-chart-kit/vendor-chart-kit-legend.md) |
| 0.24 | 2 | [Ol · docs](../huntabyte-bits-ui/docs-ol.md), [Ul · docs](../huntabyte-bits-ui/docs-ul.md) |
| 0.24 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |
| 0.24 | 1 | [LayoutFooter](naive-ui-layoutfooter.md) |
| 0.25 | 1 | [TooltipDemoCustom](../huntabyte-bits-ui/docs-tooltipdemocustom.md) |
| 0.25 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.25 | 1 | [Col](naive-ui-col.md) |
| 0.26 | 1 | [Typography.Link](../ant-design-ant-design/antd-typography-link.md) |
| 0.26 | 1 | [NotificationContainer](naive-ui-notificationcontainer.md) |
| 0.26 | 1 | [TabPane](naive-ui-tabpane.md) |
| 0.26 | 1 | [NzTabBody](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabbody.md) |
| 0.26 | 1 | [Divider](naive-ui-divider.md) |
| 0.26 | 1 | [DropdownOption](naive-ui-dropdownoption.md) |
| 0.26 | 1 | [AcmeFormElement](../acme-design-system/fixture-feature-lit-base-class-acmeformelement.md) |
| 0.26 | 1 | [DropdownMenu](naive-ui-dropdownmenu.md) |
| 0.26 | 1 | [Timeline](naive-ui-timeline.md) |
| 0.26 | 1 | [AnchorAdapter](naive-ui-anchoradapter.md) |
| 0.27 | 1 | [RenderFilter](naive-ui-renderfilter.md) |
| 0.27 | 1 | [CollapseTransition](naive-ui-collapsetransition.md) |
| 0.27 | 1 | [Flex](naive-ui-flex.md) |
| 0.27 | 3 | [DimsView](../leboncoin-spark-ios/sparkdemo-dimsview.md), [ElevationView](../leboncoin-spark-ios/sparkdemo-elevationview.md), [LayoutView](../leboncoin-spark-ios/sparkdemo-layoutview.md) |
| 0.27 | 1 | [NzSliderTrack](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidertrack.md) |
| 0.27 | 1 | [DropdownRenderOption](naive-ui-dropdownrenderoption.md) |
| 0.27 | 1 | [NzTreeNodeSwitcher](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodeswitcher.md) |
| 0.27 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.27 | 1 | [MenuDivider](naive-ui-menudivider.md) |
| 0.27 | 1 | [MenubarMenu](../huntabyte-bits-ui/bits-ui-menubarmenu.md) |
| 0.27 | 1 | [NzTreeNodeBuiltinCheckbox](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodebuiltincheckbox.md) |
| 0.27 | 1 | [CollapseItem](naive-ui-collapseitem.md) |
| 0.27 | 1 | [Time](naive-ui-time.md) |
| 0.27 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |
| 0.27 | 3 | [ScrollAreaScrollbarAuto](../huntabyte-bits-ui/bits-ui-scrollareascrollbarauto.md), [ScrollAreaScrollbarHover](../huntabyte-bits-ui/bits-ui-scrollareascrollbarhover.md), [ScrollAreaScrollbarScroll](../huntabyte-bits-ui/bits-ui-scrollareascrollbarscroll.md) |
| 0.27 | 1 | [TransferList](naive-ui-src-legacy-transfer-src-transferlist-transferlist.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/list/src/List.tsx`
- Read on 2026-12-02
- Fingerprint `152c75fbc15c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
