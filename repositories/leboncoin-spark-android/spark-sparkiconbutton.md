---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/IconButton.kt:SparkIconButton
name: SparkIconButton
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 72.43
dimensions:
  accessibility: 0.5625
  api-design: 0.95
  code-quality: 0.8042
  composition: 0.6
  dependencies: 1
  documentation: 0.6875
  i18n: 0
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 0.6364
  versioning: null
findings: 14
failing:
  - color-tokens
  - component-description
  - composed-content
  - few-runtime-dependencies
  - focus-management
  - form-field-name
  - form-integration
  - required-annotations
  - semantic-elements
  - small-files
  - state-coverage
  - text-overflow-handling
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/toggle/IconToggleButton.kt:SparkIconToggleButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/fileupload/PreviewFile.kt:PreviewFile
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/stepper/internal/IconButton.kt:IconButton
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/buttons/ButtonsConfigurator.kt:ConfiguredButton
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/buttons/IconButtonsConfigurator.kt:ConfiguredIconButton
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: ed423f4afa54
---

# SparkIconButton

[← all components](../../README.md) · 72.4 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title SparkIconButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SparkIconButton"]{0.563, 0.636, 0.950, 0.688, 0.892, 0.333, 0.804, 1.000, 0.000, 1.000, 0.600, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 8 · 1 could not be checked | 56%, below threshold |
| Design Token Compliance | 0.12 | 60% | 4 of 5 | 64% |
| API Design | 0.10 | 70% | 6 of 6 | 95% |
| Documentation | 0.10 | 70% | 4 of 7 | 69%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 · 2 could not be checked | 80% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 60% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Focus management | Accessibility | 0% | A component that shows and hides content moves focus into it when it opens, keeps focus inside while it is open, and returns focus when it closes. | Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Required annotations | Accessibility | 0% | Every element whose role or grouping requires something alongside it declares it. | Declare what each role requires alongside it, and give an element that groups its children a label of its own in place of theirs. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 2537 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Semantic elements | Accessibility | 50% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 50% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: loading. |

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

8 elements, nested 6 deep: 2 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Box
└─ TooltipBox
   ├─ Surface                clickable  ·  disabled="(dynamic)"  ·  role="Button"  ·  3 styles
   │  └─ Box                 2 styles, 1 hardcoded
   │     └─ AnimatedContent
   │        └─ Spinner       when isLoading is true  ·  clearAndSetSemantics="true"
   └─ PlainTooltip
      └─ Text                text from computed
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **Surface** — Interactive, with no accessible name.
- (~) **Box** — 1 hardcoded style value that could come from design tokens.
- (!) **Spinner** — Interactive, with no accessible name.
- (!) **Spinner** — Responds to pointer input but not to the keyboard.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| AnimatedContent | — | _not audited_ |
| [TooltipBox](spark-tooltipbox.md) | — | 82.8 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [RouteToRebrandedIconButton](spark-routetorebrandediconbutton.md) | 83.4 |
| [IconButtonFilled](spark-iconbuttonfilled.md) | 91.5 |
| [IconButtonOutlined](spark-iconbuttonoutlined.md) | 91.5 |
| [IconButtonTinted](spark-iconbuttontinted.md) | 91.5 |
| [IconButtonContrast](spark-iconbuttoncontrast.md) | 92.2 |
| [IconButtonGhost](spark-iconbuttonghost.md) | 92.2 |

## How it compares

```mermaid
quadrantChart
    title SparkIconButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkIconButton: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkIconToggleButton: [0.82, 0.62]
    PreviewFile: [0.74, 0.82]
    IconButton · spark: [0.63, 0.51]
    ConfiguredButton: [0.63, 0.14]
    ConfiguredIconButton: [0.62, 0.14]
    Button · spark: [0.52, 0.90]
    SparkChip: [0.44, 0.90]
    TextFieldIconButton: [0.08, 0.72]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.40 | 1 | [SparkIconToggleButton](spark-sparkicontogglebutton.md) |
| 0.40 | 1 | [PreviewFile](spark-previewfile.md) |
| 0.41 | 1 | [IconButton · spark](spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) |
| 0.41 | 1 | [ConfiguredButton](spark-catalog-configuredbutton.md) |
| 0.41 | 1 | [ConfiguredIconButton](spark-catalog-configurediconbutton.md) |
| 0.42 | 1 | [Button · spark](spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-button.md) |
| 0.43 | 1 | [SparkChip](spark-sparkchip.md) |
| 0.45 | 1 | [TextFieldIconButton](spark-textfieldiconbutton.md) |
| 0.45 | 1 | [DismissIcon](spark-dismissicon.md) |
| 0.45 | 1 | [SparkChipSelectable](spark-sparkchipselectable.md) |
| 0.46 | 1 | [SparkButton](spark-sparkbutton.md) |
| 0.46 | 1 | [BaseSparkButton](spark-basesparkbutton.md) |
| 0.46 | 1 | [PreviewFileClearButton](spark-previewfileclearbutton.md) |
| 0.47 | 1 | [InputStepperButton](spark-inputstepperbutton.md) |
| 0.47 | 1 | [ButtonToggle](spark-catalog-buttontoggle.md) |
| 0.47 | 1 | [ConfigedCheckbox](spark-catalog-configedcheckbox.md) |
| 0.47 | 1 | [IconButton · spark](spark-adevinta-spark-components-image-avataraddonscope-d2f8bf03-iconbutton.md) |
| 0.48 | 1 | [RouteToRebrandedIconButton](spark-routetorebrandediconbutton.md) |
| 0.48 | 1 | [CheckboxLabelled](spark-checkboxlabelled.md) |
| 0.48 | 1 | [ConfiguredSwitch](spark-catalog-configuredswitch.md) |
| 0.48 | 2 | [Checkbox](spark-checkbox.md), [Standalone](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.48 | 2 | [IconButtonContrast](spark-iconbuttoncontrast.md), [IconButtonGhost](spark-iconbuttonghost.md) |
| 0.48 | 1 | [LargeFloatingActionButton](spark-largefloatingactionbutton.md) |
| 0.48 | 1 | [SparkButtonDanger](spark-sparkbuttondanger.md) |
| 0.49 | 3 | [IconButtonFilled](spark-iconbuttonfilled.md), [IconButtonOutlined](spark-iconbuttonoutlined.md), [IconButtonTinted](spark-iconbuttontinted.md) |
| 0.49 | 1 | [SparkNavigationRailItem](spark-sparknavigationrailitem.md) |
| 0.49 | 1 | [PreviewFileTexts](spark-previewfiletexts.md) |
| 0.49 | 2 | [SparkButtonPrimary](spark-sparkbuttonprimary.md), [SparkButtonSecondary](spark-sparkbuttonsecondary.md) |
| 0.49 | 1 | [SparkButtonAi](spark-sparkbuttonai.md) |
| 0.49 | 1 | [SparkTab](spark-sparktab.md) |
| 0.49 | 1 | [PreviewFileIcon](spark-previewfileicon.md) |
| 0.49 | 1 | [CheckboxStates](spark-checkboxstates.md) |
| 0.49 | 1 | [ConfiguredRebrandedIconButton](spark-catalog-configuredrebrandediconbutton.md) |
| 0.49 | 1 | [Button · @acme/react](../acme-design-system/acme-react-button.md) |
| 0.49 | 1 | [SnackbarAction](spark-snackbaraction.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/IconButton.kt`
- Read on 2026-12-02
- Fingerprint `ed423f4afa54`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
