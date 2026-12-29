---
name: FormField.Label
repository: rhodist-pilot/spark-web
source: packages/components/src/form-field/FormFieldLabel.tsx
framework: React
written or installed: written
owner: none
score: 79.19
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# FormField.Label

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FormField.Label
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["FormField.Label"]{1.0000, 0.7778, 0.6042, 0.7000, 0.1667, 1.0000, 0.8819, 1.0000, 0.3333, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 10.4 KB of code from outside its repository, mostly from @radix-ui/react-slot, class-variance-authority, @radix-ui/react-primitive. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ref, htmlFor, className, children, asChild. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: requiredIndicator (slot). Rename them to match. _Effort: large._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Label"] --> c["FormField.Label"]
  p1["Slottable"] --> c
  c --> u0["A11yDialog"]
  c --> u1["A11yFormField"]
  c --> u2["A11yInputOTP"]
  c --> u3["A11yRadioGroup"]
  c --> u4["ComboboxWithinDialog"]
  c --> u5["DropdownField"]
  c --> u6["DropdownMultipleField"]
  c --> u7["DropdownWithAdjacentButtons"]
  c --> u8["DropdownWithinDialog"]
  c --> u9["InputField"]
```

**Components built on FormField.Label**

- [A11yDialog](spark-a11ydialog.md)
- [A11yFormField](spark-a11yformfield.md)
- [A11yInputOTP](spark-a11yinputotp.md)
- [A11yRadioGroup](spark-a11yradiogroup.md)
- [ComboboxWithinDialog](spark-comboboxwithindialog.md)
- [DropdownField](spark-dropdownfield.md)
- [DropdownMultipleField](spark-dropdownmultiplefield.md)
- [DropdownWithAdjacentButtons](spark-dropdownwithadjacentbuttons.md)
- [DropdownWithinDialog](spark-dropdownwithindialog.md)
- [InputField](spark-inputfield.md)

## Similarity

```mermaid
quadrantChart
    title FormField.Label
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FormField.Label: [0.93, 0.50] radius: 8, color: #1a7f37
    A: [0.14, 0.39]
    Affix: [0.14, 0.27]
    Ai: [0.14, 0.63]
    AlertDescription: [0.14, 0.10]
    AlertDialog: [0.14, 0.36]
    AlertDialog.Body: [0.14, 0.49]
    AlertDialogProvider: [0.14, 0.58]
    AnimatedButtons: [0.14, 0.22]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [Affix](../rhodist-pilot-naive-ui/naive-ui-affix.md) | naive-ui | Vue | 65.7 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [Ai](../rhodist-pilot-spark-android/spark-ai.md) | spark | Jetpack Compose | 87.0 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDescription](../rhodist-pilot-bits-ui/docs-alertdescription.md) | docs | Svelte | 55.4 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialog.md) | @radix-ui/react-alert-dialog | React | 70.8 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog.Body](spark-ui-components-alertdialog-body.md) | @spark-ui/components | React | 78.6 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogProvider](spark-ui-components-alertdialogprovider.md) | @spark-ui/components | React | 83.8 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AnimatedButtons](spark-animatedbuttons.md) | spark | React | 62.4 | Both can show content, and have room for content. | Not found in either: what it is for. |
