---
name: NzUploadBtn
repository: rhodist-pilot/ng-zorro-antd
source: components/upload/upload-btn.component.ts
framework: Angular
written or installed: written
owner: "@cipchk"
score: 69.49
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - form field name
  - form integration
  - import hygiene
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - semantic elements
  - simple functions
  - small files
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NzUploadBtn

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzUploadBtn
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzUploadBtn"]{0.7885, 1.0000, 0.8000, 0.0000, 0.6000, 0.5952, 0.8383, 1.0000, 0.0000, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzId, options. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 3.4 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 7 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 15 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 357 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `upload-btn.component.ts:125`: Prefer String#endsWith over a regex with a dollar sign.
  - `upload-btn.component.ts:205`: 'transformedFile' is always 'undefined' because it's never assigned.

## Similarity

```mermaid
quadrantChart
    title NzUploadBtn
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzUploadBtn: [0.93, 0.50] radius: 8, color: #1a7f37
    FileUpload.Dropzone: [0.41, 0.67]
    ComboboxChipRemove: [0.39, 0.80]
    DialogClose: [0.39, 0.45]
    ToolbarButton: [0.39, 0.53]
    AccordionTrigger: [0.37, 0.46]
    ToggleGroupItem: [0.35, 0.54]
    ToolbarGroupItem: [0.35, 0.54]
    PopoverClose: [0.35, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FileUpload.Dropzone](../rhodist-pilot-spark-web/spark-ui-components-fileupload-dropzone.md) | @spark-ui/components | React | 79.4 | Both are buttons. Both have a button that can take drag and drop, respond to keys, take focus and show content. | Only this one has a file field that can take chosen kinds of file, take several choices and change a value. Only FileUpload.Dropzone has a button that can be marked invalid, be required and carry a description. |
| [ComboboxChipRemove](../mui-base-ui/base-ui-react-comboboxchipremove.md) | @base-ui/react | React | 87.2 | Both are buttons. Both have a button that can respond to keys, take focus, show content and be pressed. | Only this one has a button that can take drag and drop, and has a file field that can take chosen kinds of file and take several choices. |
| [DialogClose](../rhodist-pilot-bits-ui/bits-ui-dialogclose.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can respond to keys, take focus, show content and be pressed. | Only this one has a button that can take drag and drop, and has a file field that can take chosen kinds of file and take several choices. Only DialogClose can appear only sometimes, has a button that can be disabled, and has room for content. |
| [ToolbarButton](../rhodist-pilot-bits-ui/bits-ui-toolbarbutton.md) | bits-ui | Svelte | 71.3 | Both are buttons. Both have a button that can respond to keys, take focus, show content and be pressed. | Only this one has a button that can take drag and drop, and has a file field that can take chosen kinds of file and take several choices. Only ToolbarButton can appear only sometimes, has a button that can be disabled, and has room for content. |
| [AccordionTrigger](../rhodist-pilot-bits-ui/bits-ui-accordiontrigger.md) | bits-ui | Svelte | 67.3 | Both are buttons. Both have a button that can respond to keys, take focus, show content and be pressed. | Only this one has a button that can take drag and drop, and has a file field that can take chosen kinds of file and take several choices. Only AccordionTrigger can appear only sometimes, and has a button that can open and close and be disabled. |
| [ToggleGroupItem](../rhodist-pilot-bits-ui/bits-ui-togglegroupitem.md) | bits-ui | Svelte | 71.7 | Both are buttons. Both have a button that can respond to keys, take focus, show content and be pressed. | Only this one has a button that can take drag and drop, and has a file field that can take chosen kinds of file and take several choices. Only ToggleGroupItem has a button that can be on or off, stay pressed and be disabled. |
| [ToolbarGroupItem](../rhodist-pilot-bits-ui/bits-ui-toolbargroupitem.md) | bits-ui | Svelte | 71.7 | Both are buttons. Both have a button that can respond to keys, take focus, show content and be pressed. | Only this one has a button that can take drag and drop, and has a file field that can take chosen kinds of file and take several choices. Only ToolbarGroupItem has a button that can be on or off, stay pressed and be disabled. |
| [PopoverClose](../rhodist-pilot-bits-ui/bits-ui-popoverclose.md) | bits-ui | Svelte | 65.6 | Both are buttons. Both have a button that can respond to keys, show content and be pressed, and have room for content in a button. | Only this one has a button that can take drag and drop, and has a file field that can take chosen kinds of file and take several choices. Only PopoverClose can appear only sometimes, and has room for content. |
