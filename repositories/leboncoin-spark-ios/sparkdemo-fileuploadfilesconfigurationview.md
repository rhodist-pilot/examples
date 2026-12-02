---
component: leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Components/FileUpload/Common/Configuration/FileUploadFilesConfigurationView.swift:FileUploadFilesConfigurationView
name: FileUploadFilesConfigurationView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 80.51
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.2857
  i18n: 0
  performance: 1
  resilience: null
  security: 1
  testing: 0.92
  token-compliance: 1
  versioning: 1
findings: 7
failing:
  - component-description
  - composed-content
  - input-documentation
  - input-naming
  - style-overrides
  - translatable-text
  - usage-examples
similar:
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Components/TextField/Common/Configuration/TextFieldCommonConfigurationView.swift:TextFieldCommonConfigurationView
  - leboncoin/spark-web#packages/components/src/drawer/DrawerFooter.tsx:Drawer.Footer
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/ColorSchemeConfigurationItemView.swift:ColorSchemeConfigurationItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/ColorTokensConfigurationItemView.swift:ColorTokensConfigurationItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/EnumConfigurationItemView.swift:OptionalEnumConfigurationItemView
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 8d6bd648f7a4
---

# FileUploadFilesConfigurationView

[← all components](../../README.md) · 80.5 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title FileUploadFilesConfigurationView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["FileUploadFilesConfigurationView"]{1.000, 0.800, 0.286, 0.920, 1.000, 1.000, 1.000, 0.000, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 3 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 4 of 4 | 92% |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: configuration. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: configuration (ref). |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 2 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Section                          "Photos"
├─ EnumConfigurationItemView
├─ EnumConfigurationItemView
└─ StepperConfigurationItemView
Section                          "Files"
├─ EnumConfigurationItemView
└─ ToggleConfigurationItemView
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Section** — Text written directly into the component, not through translation.
- (i) **Section** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [EnumConfigurationItemView](sparkdemo-enumconfigurationitemview.md) | — | 75.9 |
| [StepperConfigurationItemView](sparkdemo-stepperconfigurationitemview.md) | — | 76.1 |
| [ToggleConfigurationItemView](sparkdemo-toggleconfigurationitemview.md) | — | 78.8 |

## How it compares

```mermaid
quadrantChart
    title FileUploadFilesConfigurationView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FileUploadFilesConfigurationView: [0.93, 0.50] radius: 8, color: #1a7f37
    TextFieldCommonConfigurationView: [0.82, 0.58]
    Drawer.Footer: [0.67, 0.45]
    ColorSchemeConfigurationItemView: [0.63, 0.56]
    ColorTokensConfigurationItemView: [0.34, 0.36]
    OptionalEnumConfigurationItemView: [0.26, 0.41]
    EnumConfigurationItemView: [0.25, 0.43]
    AccordionContent: [0.21, 0.45]
    A11yChip: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [TextFieldCommonConfigurationView](sparkdemo-textfieldcommonconfigurationview.md) |
| 0.24 | 1 | [Drawer.Footer](../leboncoin-spark-web/spark-ui-components-drawer-footer.md) |
| 0.24 | 1 | [ColorSchemeConfigurationItemView](sparkdemo-colorschemeconfigurationitemview.md) |
| 0.27 | 1 | [ColorTokensConfigurationItemView](sparkdemo-colortokensconfigurationitemview.md) |
| 0.28 | 1 | [OptionalEnumConfigurationItemView](sparkdemo-optionalenumconfigurationitemview.md) |
| 0.28 | 1 | [EnumConfigurationItemView](sparkdemo-enumconfigurationitemview.md) |
| 0.28 | 1 | [AccordionContent](../radix-ui-primitives/radix-ui-react-accordion-accordioncontent.md) |
| 0.30 | 1 | [A11yChip](../leboncoin-spark-web/spark-a11ychip.md) |
| 0.30 | 1 | [A11yDivider](../leboncoin-spark-web/spark-a11ydivider.md) |
| 0.30 | 4 | [AlertDialog.Description](../leboncoin-spark-web/spark-ui-components-alertdialog-description.md), [CheckboxIndicator](../leboncoin-spark-web/spark-ui-components-checkboxindicator.md), [Dialog.Description](../leboncoin-spark-web/spark-ui-components-dialog-description.md), [Drawer.Description](../leboncoin-spark-web/spark-ui-components-drawer-description.md) |
| 0.30 | 1 | [A11yToast](../leboncoin-spark-web/spark-a11ytoast.md) |
| 0.30 | 1 | [TextareaGroup.ClearButton](../leboncoin-spark-web/spark-ui-components-textareagroup-clearbutton.md) |
| 0.31 | 1 | [ThemeConfigurationItemView](sparkdemo-themeconfigurationitemview.md) |
| 0.31 | 5 | [AlertDialog.Footer](../leboncoin-spark-web/spark-ui-components-alertdialog-footer.md), [AlertDialog.Header](../leboncoin-spark-web/spark-ui-components-alertdialog-header.md), [Dialog.Footer](../leboncoin-spark-web/spark-ui-components-dialog-footer.md), [Dialog.Header](../leboncoin-spark-web/spark-ui-components-dialog-header.md), [Drawer.Header](../leboncoin-spark-web/spark-ui-components-drawer-header.md) |
| 0.32 | 1 | [InputAddon](../leboncoin-spark-web/spark-ui-components-inputaddon.md) |
| 0.32 | 1 | [ScrollAreaScrollbar](../huntabyte-bits-ui/bits-ui-scrollareascrollbar.md) |
| 0.32 | 15 | [AlertDialog.Overlay](../leboncoin-spark-web/spark-ui-components-alertdialog-overlay.md), [AlertDialog.Title](../leboncoin-spark-web/spark-ui-components-alertdialog-title.md), [Chip.LeadingIcon](../leboncoin-spark-web/spark-ui-components-chip-leadingicon.md), [Chip.TrailingIcon](../leboncoin-spark-web/spark-ui-components-chip-trailingicon.md), [Dialog.Overlay](../leboncoin-spark-web/spark-ui-components-dialog-overlay.md), [Dialog.Title](../leboncoin-spark-web/spark-ui-components-dialog-title.md) and 9 more |
| 0.32 | 1 | [MenuSection](../tailwindlabs-headlessui/headlessui-react-menusection.md) |
| 0.32 | 1 | [CheckboxDemoCustom](../huntabyte-bits-ui/docs-checkboxdemocustom.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 15. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Demo/Sources/Core/Scene/Components/Components/FileUpload/Common/Configuration/FileUploadFilesConfigurationView.swift`
- Read on 2026-12-02
- Fingerprint `8d6bd648f7a4`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
