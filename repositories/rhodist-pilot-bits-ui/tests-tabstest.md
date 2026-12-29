---
name: TabsTest
repository: rhodist-pilot/bits-ui
source: tests/src/tests/tabs/tabs-test.svelte
framework: Svelte
written or installed: written
owner: none
score: 70.34
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - state coverage
  - translatable text
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# TabsTest

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabsTest
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["TabsTest"]{1.0000, 1.0000, 0.3000, 0.0000, 0.7692, 1.0000, 1.0000, 1.0000, 0.0000, 0.2500, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: value, items, contentTabindex, contentLayout. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: value, items, contentTabindex, contentLayout. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Tabs.Content"] --> c["TabsTest"]
  p1["Tabs.List"] --> c
  p2["Tabs.Root"] --> c
  p3["Tabs.Trigger"] --> c
```

## Similarity

```mermaid
quadrantChart
    title TabsTest
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabsTest: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioGroupTest: [0.74, 0.51]
    SelectValueLabelPersistTest: [0.67, 0.52]
    ComboboxForceMountTest: [0.59, 0.51]
    ComboboxTest: [0.59, 0.51]
    SelectForceMountTest: [0.59, 0.52]
    SelectTest: [0.59, 0.51]
    NzInputWrapper: [0.59, 0.58]
    ContextMenuForceMountTest: [0.58, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RadioGroupTest](tests-radiogrouptest.md) | tests | Svelte | 71.1 | Both are mains. Both have a button that can take focus, show content and be pressed, and have text that can show content. | Only RadioGroupTest has a button that can carry a label. |
| [SelectValueLabelPersistTest](tests-selectvaluelabelpersisttest.md) | tests | Svelte | 71.7 | Both are mains. Both have a button that can show content and be pressed, have text that can show content, and have text in a main. | Only this one has a button that can take focus. |
| [ComboboxForceMountTest](tests-comboboxforcemounttest.md) | tests | Svelte | 70.8 | Both are mains. Both have a button that can show content and be pressed, and have text in a main and a button in a main. | Only this one has a button that can take focus, and has text that can show content. |
| [ComboboxTest](tests-comboboxtest.md) | tests | Svelte | 71.1 | Both are mains. Both have a button that can show content and be pressed, and have text in a main and a button in a main. | Only this one has a button that can take focus, and has text that can show content. |
| [SelectForceMountTest](tests-selectforcemounttest.md) | tests | Svelte | 71.4 | Both are mains. Both have a button that can show content and be pressed, and have text in a main and a button in a main. | Only this one has a button that can take focus, and has text that can show content. |
| [SelectTest](tests-selecttest.md) | tests | Svelte | 71.1 | Both are mains. Both have a button that can show content and be pressed, and have text in a main and a button in a main. | Only this one has a button that can take focus, and has text that can show content. |
| [NzInputWrapper](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzinputwrapper.md) | ng-zorro-antd | Angular | 75.1 | Both have a button that can take focus, show content and be pressed, and have text that can show content. | Only this one has text in a main, a button in a main and a main. Only NzInputWrapper has a button in text and room for content in a button. Not found in NzInputWrapper: what it is for. |
| [ContextMenuForceMountTest](tests-contextmenuforcemounttest.md) | tests | Svelte | 75.6 | Both are mains. Both have a button that can show content and be pressed, have text that can show content, and have text in a main. | Only this one has a button that can take focus. Only ContextMenuForceMountTest has a button that can carry a label. |
