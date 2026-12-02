---
component: tusen-ai/naive-ui#src/carousel/src/CarouselArrow.tsx:CarouselArrow
name: CarouselArrow
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 64.78
dimensions:
  accessibility: 0.4737
  api-design: 1
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.2
  i18n: null
  performance: 0.8182
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 12
failing:
  - button-name
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - keyboard-operability
  - semantic-elements
  - semver-compliance
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Components/MicroAnimation/Integration/MicroAnimationComponentUIView.swift:MicroAnimationContentUIView
  - tailwindlabs/headlessui#playgrounds/vue/src/components/focus-trap/focus-trap.vue:FocusTrap
  - tailwindlabs/headlessui#playgrounds/react/page-examples/transitions/react-hot-toast.tsx:App
  - huntabyte/bits-ui#docs/src/lib/components/api-ref/prop-copy.svelte:PropCopy
  - ant-design/ant-design#components/color-picker/components/PanelPicker/index.tsx:PanelPicker
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 8328dadafcff
---

# CarouselArrow

[← all components](../../README.md) · 64.8 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title CarouselArrow
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["CarouselArrow"]{0.474, 1.000, 1.000, 0.200, 0.000, 0.818, 1.000, 1.000, 0.750, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 6 · 1 could not be checked | 47%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 1 of 5 | 20%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 1 could not be checked | 82% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Button names | Accessibility | 0% | Every button has a name assistive technology can announce. | Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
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

3 elements, nested 2 deep: 2 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ div  role="button"
└─ div  role="button"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **div** — Interactive, with no accessible name.
- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **div** — Interactive, with no accessible name.
- (!) **div** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title CarouselArrow
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CarouselArrow: [0.93, 0.50] radius: 8, color: #1a7f37
    MicroAnimationContentUIView: [0.82, 0.90]
    FocusTrap: [0.73, 0.60]
    App · playground-react: [0.37, 0.35]
    PropCopy: [0.23, 0.51]
    PanelPicker: [0.22, 0.27]
    SingleContent: [0.19, 0.25]
    DialogShadowFieldTest: [0.13, 0.77]
    Example: [0.08, 0.35]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [MicroAnimationContentUIView](../leboncoin-spark-ios/spark-microanimationcontentuiview.md) |
| 0.18 | 1 | [FocusTrap](../tailwindlabs-headlessui/playground-vue-focustrap.md) |
| 0.21 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) |
| 0.22 | 1 | [PropCopy](../huntabyte-bits-ui/docs-propcopy.md) |
| 0.22 | 1 | [PanelPicker](../ant-design-ant-design/antd-panelpicker.md) |
| 0.22 | 1 | [SingleContent](../react-component-select/rc-component-select-singlecontent.md) |
| 0.23 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.23 | 1 | [Example](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-both-apis-example.md) |
| 0.23 | 5 | [DateHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-dateheader.md), [DecadeHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-decadeheader.md), [MonthHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-monthheader.md), [QuarterHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-quarterheader.md), [YearHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-yearheader.md) |
| 0.26 | 1 | [MenuDivider](naive-ui-menudivider.md) |
| 0.26 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md) |
| 0.26 | 1 | [DropdownRenderOption](naive-ui-dropdownrenderoption.md) |
| 0.26 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |
| 0.26 | 1 | [Wave](naive-ui-wave.md) |
| 0.26 | 1 | [DropdownDivider](naive-ui-dropdowndivider.md) |
| 0.26 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.26 | 1 | [Button · playground-vue](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.26 | 1 | [InputOTP.Separator](../leboncoin-spark-web/spark-ui-components-inputotp-separator.md) |
| 0.27 | 1 | [TooltipScrollContainerTest](../sveltejs-kit/tests-tooltipscrollcontainertest.md) |
| 0.27 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) |
| 0.27 | 1 | [CollapsibleReplacementTest](../sveltejs-kit/tests-collapsiblereplacementtest.md) |
| 0.27 | 1 | [Col](naive-ui-col.md) |
| 0.27 | 1 | [NotificationContainer](naive-ui-notificationcontainer.md) |
| 0.27 | 4 | [A](naive-ui-a.md), [InputGroup](naive-ui-inputgroup.md), [LayoutHeader](naive-ui-layoutheader.md), [UploadDragger](naive-ui-uploaddragger.md) |
| 0.27 | 1 | [AccordionMultiTestControlled](../sveltejs-kit/tests-accordionmultitestcontrolled.md) |
| 0.27 | 1 | [InputGroupLabel](naive-ui-inputgrouplabel.md) |
| 0.27 | 1 | [MainTable](naive-ui-maintable.md) |
| 0.27 | 1 | [Message](naive-ui-message.md) |
| 0.27 | 1 | [Button · playground-react](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.27 | 1 | [InputOTP.Group](../leboncoin-spark-web/spark-ui-components-inputotp-group.md) |
| 0.27 | 2 | [MeterTest](../sveltejs-kit/tests-metertest.md), [ProgressTest](../sveltejs-kit/tests-progresstest.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/carousel/src/CarouselArrow.tsx`
- Read on 2026-12-02
- Fingerprint `8328dadafcff`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
