---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/Dropdown.kt:MultiChoiceDropdown
name: MultiChoiceDropdown
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 70.9
dimensions:
  accessibility: 0.6667
  api-design: 0.725
  code-quality: 0.8339
  composition: 1
  dependencies: 1
  documentation: 0.7847
  i18n: null
  performance: 0.3334
  resilience: 0.5
  security: 1
  testing: 0.8923
  token-compliance: 0.2743
  versioning: null
findings: 15
failing:
  - controlled-uncontrolled-support
  - error-containment
  - few-inputs
  - few-runtime-dependencies
  - focus-management
  - form-field-name
  - input-defaults
  - input-naming
  - loading-state-handling
  - small-files
  - spacing-tokens
  - theme-compatibility
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/Dropdown.kt:SingleChoiceDropdown
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/Dropdown.kt:Dropdown
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/Dropdown.kt:SelectTextField
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/TextField.kt:TextField
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/SparkTextField.kt:SparkTextField
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 4bf4e6298c1f
---

# MultiChoiceDropdown

[← all components](../../README.md) · 70.9 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title MultiChoiceDropdown
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["MultiChoiceDropdown"]{0.667, 0.274, 0.725, 0.785, 0.892, 0.333, 0.834, 1.000, 0.500, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 6 · 1 could not be checked | 67%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 3 | 27%, below threshold |
| API Design | 0.10 | 70% | 3 of 7 | 73% |
| Documentation | 0.10 | 70% | 5 of 7 | 78% |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 · 2 could not be checked | 83% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 4 of 4 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Focus management | Accessibility | 0% | A component that shows and hides content moves focus into it when it opens, keeps focus inside while it is open, and returns focus when it closes. | Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 898 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Input count | API Design | 20% | The component takes few enough inputs to be understood at a glance. | The component takes 18 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input naming | API Design | 60% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: leadingContent (slot), dropdownContent (slot). |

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

7 elements, nested 4 deep: 2 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Column                                   1 styles, 1 hardcoded
├─ ExposedDropdownMenuBox
│  ├─ TextField                          disabled="(dynamic)"
│  │  └─ SparkSelectTrailingIcon
│  └─ MultipleChoiceExposedDropdownMenu  1 styles, 1 hardcoded
└─ AnimatedVisibility
   └─ FlowRow
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Column** — 1 hardcoded style value that could come from design tokens.
- (!) **ExposedDropdownMenuBox** — Interactive, with no accessible name.
- (!) **ExposedDropdownMenuBox** — Responds to pointer input but not to the keyboard.
- (!) **TextField** — Interactive, with no accessible name.
- (!) **TextField** — Responds to pointer input but not to the keyboard.
- (~) **MultipleChoiceExposedDropdownMenu** — 1 hardcoded style value that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| AnimatedVisibility | — | _not audited_ |
| MultipleChoiceExposedDropdownMenu | — | _not audited_ |
| [SparkSelectTrailingIcon](spark-sparkselecttrailingicon.md) | — | 78.4 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [MultiSelectDropdown](spark-catalog-examples-samples-textfields-dropdownexamples-26e1661a-multiselectdropdown.md) | 58.4 |

## How it compares

```mermaid
quadrantChart
    title MultiChoiceDropdown
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    MultiChoiceDropdown: [0.93, 0.50] radius: 8, color: #1a7f37
    SingleChoiceDropdown: [0.82, 0.51]
    Dropdown · spark: [0.75, 0.51]
    SelectTextField: [0.58, 0.73]
    TextField: [0.21, 0.84]
    SparkTextField: [0.19, 0.61]
    MultiChoiceComboBox +1 tied: [0.15, 0.90]
    MultilineTextField: [0.09, 0.81]
    Dropdown · spark: [0.08, 0.57]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.30 | 1 | [SingleChoiceDropdown](spark-singlechoicedropdown.md) |
| 0.31 | 1 | [Dropdown · spark](spark-com-adevinta-spark-components-textfields-dropdown-355f2820-dropdown.md) |
| 0.36 | 1 | [SelectTextField](spark-selecttextfield.md) |
| 0.46 | 1 | [TextField](spark-textfield.md) |
| 0.46 | 1 | [SparkTextField](spark-sparktextfield.md) |
| 0.47 | 2 | [MultiChoiceComboBox](spark-multichoicecombobox.md), [SingleChoiceComboBox](spark-singlechoicecombobox.md) |
| 0.49 | 1 | [MultilineTextField](spark-multilinetextfield.md) |
| 0.49 | 1 | [Dropdown · spark](spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-dropdown.md) |
| 0.51 | 1 | [SparkSlider](spark-sparkslider.md) |
| 0.52 | 1 | [SparkDropdownMenuItem](spark-sparkdropdownmenuitem.md) |
| 0.52 | 1 | [SparkRangeSlider](spark-sparkrangeslider.md) |
| 0.53 | 1 | [SparkToggleLabelledContainer](spark-sparktogglelabelledcontainer.md) |
| 0.53 | 1 | [SnackBarContent](spark-snackbarcontent.md) |
| 0.53 | 1 | [SparkTextFieldLayout](spark-sparktextfieldlayout.md) |
| 0.53 | 1 | [SegmentWrapper](spark-segmentwrapper.md) |
| 0.54 | 1 | [CounterControls](spark-catalog-countercontrols.md) |
| 0.54 | 1 | [IconToggleButton](spark-icontogglebutton.md) |
| 0.54 | 1 | [SparkSegmentedGauge](spark-sparksegmentedgauge.md) |
| 0.54 | 1 | [Card](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-card.md) |
| 0.54 | 1 | [CustomStepper](spark-catalog-customstepper.md) |
| 0.55 | 1 | [SelectionCardContainer](spark-selectioncardcontainer.md) |
| 0.55 | 1 | [OutlinedIconToggleButton](spark-outlinedicontogglebutton.md) |
| 0.55 | 2 | [FilledIconToggleButton](spark-filledicontogglebutton.md), [FilledTonalIconToggleButton](spark-filledtonalicontogglebutton.md) |
| 0.55 | 1 | [TopAppBarLayout](spark-topappbarlayout.md) |
| 0.55 | 1 | [SparkIconToggleButton](spark-sparkicontogglebutton.md) |
| 0.55 | 1 | [InfiniteScroll](../ankeetmaini-react-infinite-scroll-component/react-infinite-scroll-component-infinitescroll.md) |
| 0.55 | 5 | [IconToggleButtonContrast](spark-icontogglebuttoncontrast.md), [IconToggleButtonFilled](spark-icontogglebuttonfilled.md), [IconToggleButtonGhost](spark-icontogglebuttonghost.md), [IconToggleButtonOutlined](spark-icontogglebuttonoutlined.md), [IconToggleButtonTinted](spark-icontogglebuttontinted.md) |
| 0.56 | 2 | [InputForm](spark-inputform.md), [NudgerForm](spark-nudgerform.md) |
| 0.56 | 1 | [SparkTab](spark-sparktab.md) |
| 0.56 | 1 | [SparkNudger](spark-sparknudger.md) |
| 0.56 | 1 | [Autofill](spark-core-autofill.md) |
| 0.56 | 1 | [DropdownMenu](spark-dropdownmenu.md) |
| 0.56 | 1 | [SwitchLabelled](spark-switchlabelled.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/textfields/Dropdown.kt`
- Read on 2026-12-02
- Fingerprint `4bf4e6298c1f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
