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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 10.4 KB of code from outside its repository, most of it from @radix-ui/react-slot, class-variance-authority, @radix-ui/react-primitive. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref, htmlFor, className, children, asChild. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: requiredIndicator (slot). _Effort: large._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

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
