---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/fileupload/PreviewFile.kt:PreviewFileClearButton
name: PreviewFileClearButton
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 78.2
dimensions:
  accessibility: 0.8125
  api-design: 0.8
  code-quality: 0.9536
  composition: 0.375
  dependencies: 1
  documentation: 0.375
  i18n: null
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0.8923
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - component-description
  - composed-content
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - semantic-elements
  - style-overrides
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/fileupload/PreviewFile.kt:PreviewFileIcon
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/image/AvatarAddonScope.kt:IconButton
  - leboncoin/spark-android#spark/src/samples/kotlin/com/adevinta/spark/components/fileupload/FileUploadSamples.kt:FileUploadMultipleSamples
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/stepper/internal/IconButton.kt:IconButton
  - leboncoin/spark-android#spark/src/samples/kotlin/com/adevinta/spark/components/fileupload/FileUploadSamples.kt:FileUploadWrapperSamples
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: a4fe0709cbb4
---

# PreviewFileClearButton

[← all components](../../README.md) · 78.2 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title PreviewFileClearButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["PreviewFileClearButton"]{0.813, 1.000, 0.800, 0.375, 0.892, 0.333, 0.954, 1.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 5 · 1 could not be checked | 81% |
| Design Token Compliance | 0.12 | 60% | 4 of 4 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 95% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onClear, enabled, contentDescription, clearIcon. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Box      clickable  ·  disabled="(dynamic)"  ·  3 styles, 2 hardcoded
└─ Icon  1 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **Box** — Interactive, with no accessible name.
- (~) **Box** — 2 hardcoded style values that could come from design tokens.
- (~) **Icon** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [PreviewFile](spark-previewfile.md) | 80.6 |

## How it compares

```mermaid
quadrantChart
    title PreviewFileClearButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PreviewFileClearButton: [0.93, 0.50] radius: 8, color: #1a7f37
    PreviewFileIcon: [0.82, 0.45]
    IconButton · spark: [0.60, 0.62]
    FileUploadMultipleSamples: [0.39, 0.51]
    IconButton · spark: [0.37, 0.37]
    FileUploadWrapperSamples: [0.34, 0.43]
    CloseIconButton: [0.15, 0.47]
    MultipleFilesConcatenatedExample +1 tied: [0.12, 0.10]
    RouteToRebrandedIconButton: [0.08, 0.63]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 1 | [PreviewFileIcon](spark-previewfileicon.md) |
| 0.34 | 1 | [IconButton · spark](spark-adevinta-spark-components-image-avataraddonscope-d2f8bf03-iconbutton.md) |
| 0.35 | 1 | [FileUploadMultipleSamples](spark-fileuploadmultiplesamples.md) |
| 0.35 | 1 | [IconButton · spark](spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) |
| 0.35 | 1 | [FileUploadWrapperSamples](spark-fileuploadwrappersamples.md) |
| 0.37 | 1 | [CloseIconButton](spark-kotlin-com-adevinta-spark-components-chips-chip-46e1f63c-closeiconbutton.md) |
| 0.37 | 2 | [MultipleFilesConcatenatedExample](spark-catalog-multiplefilesconcatenatedexample.md), [MultipleFilesReplacedExample](spark-catalog-multiplefilesreplacedexample.md) |
| 0.38 | 1 | [RouteToRebrandedIconButton](spark-routetorebrandediconbutton.md) |
| 0.38 | 2 | [Checkbox](spark-checkbox.md), [Standalone](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.39 | 1 | [SegmentWrapper](spark-segmentwrapper.md) |
| 0.39 | 1 | [CompanyAvatarPlaceholder](spark-companyavatarplaceholder.md) |
| 0.39 | 1 | [TextFieldWithIconButton](spark-catalog-textfieldwithiconbutton.md) |
| 0.39 | 1 | [OnlineIndicator](spark-onlineindicator.md) |
| 0.39 | 1 | [IconButtonBellShakeScenario](spark-catalog-iconbuttonbellshakescenario.md) |
| 0.39 | 1 | [CustomColorItem](spark-catalog-customcoloritem.md) |
| 0.39 | 1 | [SegmentedGaugeSegmentUIView](../leboncoin-spark-ios/spark-segmentedgaugesegmentuiview.md) |
| 0.39 | 2 | [FileUploadCustomButtonSamples](spark-fileuploadcustombuttonsamples.md), [FileUploadSamples](spark-fileuploadsamples.md) |
| 0.39 | 1 | [ButtonStaticScenario](spark-catalog-buttonstaticscenario.md) |
| 0.40 | 1 | [TextArea](../ant-design-x/ant-design-x-textarea.md) |
| 0.40 | 1 | [ShapeSample](spark-catalog-shapesample.md) |
| 0.40 | 1 | [TextFieldWithIcon](spark-catalog-textfieldwithicon.md) |
| 0.40 | 1 | [Colors](spark-core-colors.md) |
| 0.40 | 1 | [ButtonToggle](spark-catalog-buttontoggle.md) |
| 0.40 | 3 | [TextFieldMandatoryWithHelper](spark-catalog-textfieldmandatorywithhelper.md), [TextFieldWithCounter](spark-catalog-textfieldwithcounter.md), [TextFieldWithState](spark-catalog-textfieldwithstate.md) |
| 0.40 | 1 | [TextFieldWithPrefixSuffixButton](spark-catalog-textfieldwithprefixsuffixbutton.md) |
| 0.40 | 1 | [SingleContent](../react-component-select/rc-component-select-singlecontent.md) |
| 0.40 | 1 | [ColorTokenItem](spark-catalog-colortokenitem.md) |
| 0.40 | 1 | [PanelPicker](../ant-design-ant-design/antd-panelpicker.md) |
| 0.40 | 1 | [FilePreviewStatesSamples](spark-filepreviewstatessamples.md) |
| 0.40 | 1 | [FilePreviewStatesExample](spark-catalog-filepreviewstatesexample.md) |
| 0.41 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md) |
| 0.41 | 1 | [CheckboxStates](spark-checkboxstates.md) |
| 0.41 | 1 | [TextFieldWithButton](spark-catalog-textfieldwithbutton.md) |
| 0.41 | 1 | [NzSelectClear](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzselectclear.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/fileupload/PreviewFile.kt`
- Read on 2026-12-02
- Fingerprint `a4fe0709cbb4`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
