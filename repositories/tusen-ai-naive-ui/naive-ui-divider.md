---
component: tusen-ai/naive-ui#src/divider/src/Divider.tsx:Divider
name: Divider
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 69.57
dimensions:
  accessibility: 0.6667
  api-design: 0.8889
  code-quality: 0.9684
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.7933
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 11
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - input-documentation
  - semantic-elements
  - semver-compliance
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/typography/src/hr.tsx:Hr
  - shoelace-style/webawesome#packages/webawesome/src/components/divider/divider.ts:WaDivider
  - huntabyte/bits-ui#docs/src/lib/components/markdown/hr.svelte:Hr
  - tusen-ai/naive-ui#src/layout/src/LayoutFooter.tsx:LayoutFooter
  - radix-ui/primitives#packages/react/menu/src/menu.tsx:MenuSeparator
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3edac443829c
---

# Divider

[← all components](../../README.md) · 69.6 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Divider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Divider"]{0.667, 1.000, 0.889, 0.143, 0.000, 0.793, 0.968, 1.000, 1.000, 1.000, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 3 · 1 could not be checked | 67%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 89% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 1 could not be checked | 79% |
| Code Quality | 0.08 | 70% | 8 of 8 | 97% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: titlePlacement, dashed, vertical. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: slot 'default' was added shipped as a patch bump; ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Typed inputs | API Design | 67% | Every input declares its type. | Add types to every public input. Untyped: titlePlacement. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `src/divider/src/Divider.tsx:5` | `no-unused-vars` | error | Identifier 'Fragment' is imported but never used. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div     role="separator"
├─ div  conditionally rendered
├─ div
└─ div
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Divider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Divider: [0.93, 0.50] radius: 8, color: #1a7f37
    Hr · naive-ui: [0.82, 0.50]
    WaDivider: [0.59, 0.89]
    Hr · docs: [0.48, 0.10]
    LayoutFooter: [0.29, 0.51]
    MenuSeparator: [0.28, 0.34]
    WaTabPanel: [0.13, 0.79]
    InputGroupLabel: [0.12, 0.34]
    TabPane: [0.08, 0.33]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.18 | 1 | [Hr · naive-ui](naive-ui-hr.md) |
| 0.20 | 1 | [WaDivider](../shoelace-style-webawesome/awesome-me-webawesome-wadivider.md) |
| 0.21 | 1 | [Hr · docs](../huntabyte-bits-ui/docs-hr.md) |
| 0.22 | 1 | [LayoutFooter](naive-ui-layoutfooter.md) |
| 0.22 | 1 | [MenuSeparator](../radix-ui-primitives/radix-ui-react-menu-menuseparator.md) |
| 0.23 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.23 | 1 | [InputGroupLabel](naive-ui-inputgrouplabel.md) |
| 0.24 | 1 | [TabPane](naive-ui-tabpane.md) |
| 0.24 | 1 | [TooltipDemoCustom](../huntabyte-bits-ui/docs-tooltipdemocustom.md) |
| 0.24 | 1 | [Timeline](naive-ui-timeline.md) |
| 0.24 | 4 | [A](naive-ui-a.md), [InputGroup](naive-ui-inputgroup.md), [LayoutHeader](naive-ui-layoutheader.md), [UploadDragger](naive-ui-uploaddragger.md) |
| 0.25 | 1 | [NzListItemMetaDescription](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.25 | 1 | [NzCardTab](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcardtab.md) |
| 0.25 | 1 | [NzDropdownMenu](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) |
| 0.25 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.25 | 1 | [UploadFileList](naive-ui-uploadfilelist.md) |
| 0.25 | 1 | [Col](naive-ui-col.md) |
| 0.25 | 1 | [Typography.Link](../ant-design-ant-design/antd-typography-link.md) |
| 0.25 | 1 | [CollapseItemContent](naive-ui-collapseitemcontent.md) |
| 0.25 | 1 | [NzImageGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzimagegroup.md) |
| 0.25 | 1 | [Loading](naive-ui-loading.md) |
| 0.26 | 1 | [NzAlertMarquee](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzalertmarquee.md) |
| 0.26 | 1 | [Steps](../huntabyte-bits-ui/docs-steps.md) |
| 0.26 | 1 | [NotificationContainer](naive-ui-notificationcontainer.md) |
| 0.26 | 1 | [DropdownRenderOption](naive-ui-dropdownrenderoption.md) |
| 0.26 | 1 | [MenuDivider](naive-ui-menudivider.md) |
| 0.26 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |
| 0.26 | 1 | [LoadingBarProvider](naive-ui-loadingbarprovider.md) |
| 0.26 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |
| 0.26 | 1 | [WaCarouselItem](../shoelace-style-webawesome/awesome-me-webawesome-wacarouselitem.md) |
| 0.26 | 1 | [Row](naive-ui-row.md) |
| 0.26 | 1 | [SparkUIProgressBarIndeterminate](../leboncoin-spark-ios/spark-sparkuiprogressbarindeterminate.md) |
| 0.26 | 1 | [Typography.Paragraph](../ant-design-ant-design/antd-typography-paragraph.md) |
| 0.26 | 1 | [LightSwitch](../huntabyte-bits-ui/docs-lightswitch.md) |
| 0.26 | 1 | [List](naive-ui-list.md) |
| 0.26 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.26 | 1 | [MenubarMenu](../huntabyte-bits-ui/bits-ui-menubarmenu.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/divider/src/Divider.tsx`
- Read on 2026-12-02
- Fingerprint `3edac443829c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
