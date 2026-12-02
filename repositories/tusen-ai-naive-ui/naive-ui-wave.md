---
component: tusen-ai/naive-ui#src/_internal/wave/src/Wave.tsx:Wave
name: Wave
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 69.56
dimensions:
  accessibility: 1
  api-design: 1
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.8182
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 12
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-documentation
  - semver-compliance
  - ssr-compatibility
  - state-coverage
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/dropdown/src/DropdownDivider.tsx:DropdownDivider
  - tusen-ai/naive-ui#src/dropdown/src/DropdownRenderOption.tsx:DropdownRenderOption
  - tusen-ai/naive-ui#src/menu/src/MenuDivider.tsx:MenuDivider
  - tailwindlabs/headlessui#playgrounds/vue/src/KeyCaster.vue:KeyCaster
  - radix-ui/primitives#packages/react/separator/src/separator.tsx:Separator
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: fba3b3656ca2
---

# Wave

[← all components](../../README.md) · 69.6 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Wave
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Wave"]{1.000, 1.000, 1.000, 0.000, 0.000, 0.818, 1.000, 1.000, 0.375, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 2 · 1 could not be checked | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 3 | 100% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 1 could not be checked | 82% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: clsPrefix. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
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

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div  aria-hidden="true"
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Switch](../ant-design-ant-design/antd-switch.md) | 69.4 |
| [Checkbox](../ant-design-ant-design/antd-checkbox.md) | 72.0 |
| [Tag](../ant-design-ant-design/antd-tag.md) | 74.0 |
| [Radio](../ant-design-ant-design/antd-radio.md) | 77.8 |

## How it compares

```mermaid
quadrantChart
    title Wave
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Wave: [0.93, 0.50] radius: 8, color: #1a7f37
    DropdownDivider: [0.82, 0.49]
    DropdownRenderOption: [0.57, 0.23]
    MenuDivider: [0.54, 0.50]
    KeyCaster: [0.49, 0.45]
    Separator: [0.35, 0.90]
    InputOTP.Separator: [0.14, 0.78]
    Col: [0.10, 0.41]
    A +3 tied: [0.08, 0.52]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.08 | 1 | [DropdownDivider](naive-ui-dropdowndivider.md) |
| 0.10 | 1 | [DropdownRenderOption](naive-ui-dropdownrenderoption.md) |
| 0.10 | 1 | [MenuDivider](naive-ui-menudivider.md) |
| 0.10 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |
| 0.11 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.13 | 1 | [InputOTP.Separator](../leboncoin-spark-web/spark-ui-components-inputotp-separator.md) |
| 0.13 | 1 | [Col](naive-ui-col.md) |
| 0.14 | 4 | [A](naive-ui-a.md), [InputGroup](naive-ui-inputgroup.md), [LayoutHeader](naive-ui-layoutheader.md), [UploadDragger](naive-ui-uploaddragger.md) |
| 0.14 | 1 | [InputGroupLabel](naive-ui-inputgrouplabel.md) |
| 0.15 | 1 | [Row](naive-ui-row.md) |
| 0.15 | 1 | [NotificationContainer](naive-ui-notificationcontainer.md) |
| 0.15 | 1 | [InputOTP.Group](../leboncoin-spark-web/spark-ui-components-inputotp-group.md) |
| 0.15 | 1 | [NzListItemMetaDescription](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.15 | 1 | [DismissableLayerBranch](../radix-ui-primitives/radix-ui-react-dismissable-layer-dismissablelayerbranch.md) |
| 0.16 | 1 | [NzDropdownMenu](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) |
| 0.16 | 1 | [ToggleBar](naive-ui-togglebar.md) |
| 0.16 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |
| 0.16 | 1 | [MainTable](naive-ui-maintable.md) |
| 0.16 | 1 | [ColorPickerSwatches](naive-ui-colorpickerswatches.md) |
| 0.16 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.16 | 2 | [MenuLabel](../radix-ui-primitives/radix-ui-react-menu-menulabel.md), [ProgressIndicator](../radix-ui-primitives/radix-ui-react-progress-progressindicator.md) |
| 0.16 | 1 | [WaSkeleton](../shoelace-style-webawesome/awesome-me-webawesome-waskeleton.md) |
| 0.16 | 1 | [CascaderSubmenu](naive-ui-cascadersubmenu.md) |
| 0.16 | 1 | [LayoutFooter](naive-ui-layoutfooter.md) |
| 0.17 | 3 | [BorderIllustrationView](../leboncoin-spark-ios/sparkdemo-borderillustrationview.md), [BorderRadiusIllustrationView](../leboncoin-spark-ios/sparkdemo-borderradiusillustrationview.md), [CornerRadiusIllustrationView](../leboncoin-spark-ios/sparkdemo-cornerradiusillustrationview.md) |
| 0.17 | 1 | [Steps](../huntabyte-bits-ui/docs-steps.md) |
| 0.17 | 1 | [LabeledSwitchGroupExample](../leboncoin-spark-android/spark-catalog-labeledswitchgroupexample.md) |
| 0.17 | 1 | [UploadFileList](naive-ui-uploadfilelist.md) |
| 0.17 | 1 | [Message](naive-ui-message.md) |
| 0.17 | 1 | [Card.Grid](../ant-design-ant-design/antd-card-grid.md) |
| 0.17 | 1 | [ColorItemShape](../leboncoin-spark-ios/sparkdemo-coloritemshape.md) |
| 0.17 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.17 | 2 | [CheckboxDemo](../huntabyte-bits-ui/docs-checkboxdemo.md), [LabelDemo](../huntabyte-bits-ui/docs-labeldemo.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/_internal/wave/src/Wave.tsx`
- Read on 2026-12-02
- Fingerprint `fba3b3656ca2`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
