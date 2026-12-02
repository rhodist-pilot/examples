---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/AddonScope.kt:Dropdown
name: Dropdown
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 73.74
dimensions:
  accessibility: 0.4
  api-design: 0.8571
  code-quality: 0.8333
  composition: 1
  dependencies: 1
  documentation: 0.6875
  i18n: null
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0.8923
  token-compliance: 0.7
  versioning: null
findings: 11
failing:
  - controlled-uncontrolled-support
  - few-runtime-dependencies
  - focus-management
  - form-field-name
  - input-documentation
  - input-naming
  - semantic-elements
  - small-files
  - spacing-tokens
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/Dropdown.kt:Dropdown
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/Dropdown.kt:SingleChoiceDropdown
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/SparkToggleLabelledContainer.kt:SparkToggleLabelledContainer
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/segmentedcontrol/SegmentedControl.kt:SegmentWrapper
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/Dropdown.kt:SelectTextField
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: fe5af7619eaa
---

# Dropdown

[← all components](../../README.md) · 73.7 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title Dropdown
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["Dropdown"]{0.400, 0.700, 0.857, 0.688, 0.892, 0.333, 0.833, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 5 · 1 could not be checked | 40%, below threshold |
| Design Token Compliance | 0.12 | 60% | 4 of 5 | 70% |
| API Design | 0.10 | 70% | 4 of 6 | 86% |
| Documentation | 0.10 | 70% | 5 of 7 | 69%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 · 2 could not be checked | 83% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 4 of 4 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Focus management | Accessibility | 0% | A component that shows and hides content moves focus into it when it opens, keeps focus inside while it is open, and returns focus when it closes. | Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: expanded, onExpandedChange, onDismissRequest, dropdownLabel, modifier, popupDropdownContent. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1374 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Input naming | API Design | 50% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: dropdownLabel (slot), popupDropdownContent (slot). |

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

4 elements, nested 3 deep: 2 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ExposedDropdownMenuBox
├─ Surface              clickable  ·  1 styles
│  └─ Row               2 styles, 1 hardcoded
└─ DropdownMenu
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **ExposedDropdownMenuBox** — Interactive, with no accessible name.
- (!) **ExposedDropdownMenuBox** — Responds to pointer input but not to the keyboard.
- (!) **Surface** — Interactive, with no accessible name.
- (~) **Row** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Dropdown
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Dropdown · spark: [0.93, 0.50] radius: 8, color: #1a7f37
    Dropdown · spark: [0.82, 0.41]
    SingleChoiceDropdown: [0.70, 0.42]
    SparkToggleLabelledContainer: [0.33, 0.72]
    SegmentWrapper: [0.28, 0.33]
    SelectTextField: [0.25, 0.73]
    MultiChoiceDropdown: [0.11, 0.40]
    DropdownMenu: [0.09, 0.67]
    Tabs: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.42 | 1 | [Dropdown · spark](spark-com-adevinta-spark-components-textfields-dropdown-355f2820-dropdown.md) |
| 0.44 | 1 | [SingleChoiceDropdown](spark-singlechoicedropdown.md) |
| 0.47 | 1 | [SparkToggleLabelledContainer](spark-sparktogglelabelledcontainer.md) |
| 0.48 | 1 | [SegmentWrapper](spark-segmentwrapper.md) |
| 0.48 | 1 | [SelectTextField](spark-selecttextfield.md) |
| 0.49 | 1 | [MultiChoiceDropdown](spark-multichoicedropdown.md) |
| 0.49 | 1 | [DropdownMenu](spark-dropdownmenu.md) |
| 0.49 | 1 | [Tabs](../acme-design-system/acme-react-tabs.md) |
| 0.50 | 1 | [SnackBarContent](spark-snackbarcontent.md) |
| 0.50 | 1 | [TabList](../acme-design-system/acme-react-tablist.md) |
| 0.50 | 1 | [SparkButtonGhost](spark-sparkbuttonghost.md) |
| 0.50 | 2 | [FilledIconToggleButton](spark-filledicontogglebutton.md), [FilledTonalIconToggleButton](spark-filledtonalicontogglebutton.md) |
| 0.50 | 1 | [SparkBadge](spark-sparkbadge.md) |
| 0.51 | 1 | [SparkDropdownMenuItem](spark-sparkdropdownmenuitem.md) |
| 0.51 | 1 | [OutlinedIconToggleButton](spark-outlinedicontogglebutton.md) |
| 0.51 | 2 | [HighlightElevated](spark-highlightelevated.md), [HighlightFlat](spark-highlightflat.md) |
| 0.51 | 1 | [CatalogTabBar](spark-catalog-catalogtabbar.md) |
| 0.51 | 1 | [FloatButtonGroup](../ant-design-ant-design/antd-floatbuttongroup.md) |
| 0.51 | 1 | [TabPanel](../acme-design-system/acme-react-tabpanel.md) |
| 0.51 | 1 | [BaseSparkTag](spark-basesparktag.md) |
| 0.51 | 2 | [Elevated](spark-elevated.md), [Flat](spark-flat.md) |
| 0.51 | 1 | [Popover](spark-popover.md) |
| 0.51 | 1 | [CounterControls](spark-catalog-countercontrols.md) |
| 0.51 | 1 | [SparkBadgedBox](spark-sparkbadgedbox.md) |
| 0.52 | 1 | [Card](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-card.md) |
| 0.52 | 1 | [SelectionCardContainer](spark-selectioncardcontainer.md) |
| 0.52 | 1 | [SwitchLabelled](spark-switchlabelled.md) |
| 0.52 | 1 | [AlertDialog](spark-alertdialog.md) |
| 0.52 | 1 | [HighlightOutlined](spark-highlightoutlined.md) |
| 0.52 | 1 | [IconToggleButton](spark-icontogglebutton.md) |
| 0.52 | 1 | [TabLayout](spark-tablayout.md) |
| 0.52 | 2 | [SparkButtonText](spark-sparkbuttontext.md), [SparkButtonUnderlined](spark-sparkbuttonunderlined.md) |
| 0.52 | 1 | [SparkChip](spark-sparkchip.md) |
| 0.52 | 2 | [MultiChoiceComboBox](spark-multichoicecombobox.md), [SingleChoiceComboBox](spark-singlechoicecombobox.md) |
| 0.52 | 1 | [NavigationDrawerItem](spark-navigationdraweritem.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/textfields/AddonScope.kt`
- Read on 2026-12-02
- Fingerprint `fe5af7619eaa`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
