---
name: NavigationMenuTest
repository: rhodist-pilot/bits-ui
source: tests/src/tests/navigation-menu/navigation-menu-test.svelte
framework: Svelte
written or installed: written
owner: none
score: 71.09
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - few inputs
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - translatable text
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NavigationMenuTest

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NavigationMenuTest
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["NavigationMenuTest"]{1.0000, 1.0000, 0.2709, 0.0000, 0.7692, 1.0000, 1.0000, 1.0000, 0.0000, 0.4545, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: noViewport, noSubViewport, contentForceMount, viewportForceMount, indicatorForceMount, groupItemProps, subGroupItemProps, subGroupItem1Props, subGroupItem2Props, delayDuration, skipDelayDuration. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 11 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: noViewport, noSubViewport, contentForceMount, viewportForceMount, indicatorForceMount, groupItemProps, subGroupItemProps, subGroupItem1Props, subGroupItem2Props, delayDuration, skipDelayDuration. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NavigationMenu.Content"] --> c["NavigationMenuTest"]
  p1["NavigationMenu.Indicator"] --> c
  p2["NavigationMenu.Item"] --> c
  p3["NavigationMenu.Link"] --> c
  p4["NavigationMenu.List"] --> c
  p5["NavigationMenu.Root"] --> c
  p6["NavigationMenu.Sub"] --> c
  p7["NavigationMenu.Trigger"] --> c
  p8["NavigationMenu.Viewport"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NavigationMenuTest
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NavigationMenuTest: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectChildTriggerTest: [0.50, 0.58]
    TabsTest: [0.49, 0.49]
    DialogShadowFieldTest: [0.46, 0.55]
    DialogShadowRootTest: [0.46, 0.59]
    RadioGroupTest: [0.43, 0.50]
    NavigationMenuForceMountTest: [0.35, 0.47]
    CalendarTest: [0.34, 0.51]
    DateFieldTest: [0.34, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SelectChildTriggerTest](tests-selectchildtriggertest.md) | tests | Svelte | 76.0 | Both are mains. Both can take focus, and have a button in a main and a main. | Only this one can appear only sometimes. |
| [TabsTest](tests-tabstest.md) | tests | Svelte | 70.3 | Both are mains. Both can appear only sometimes, have a button that can take focus, and have a button in a main and a main. | Only TabsTest has a button that can show content and be pressed, and has text that can show content. |
| [DialogShadowFieldTest](tests-dialogshadowfieldtest.md) | tests | Svelte | 74.1 | Both have a button that can take focus. | Only this one can appear only sometimes, and has a button in a main and a main. Only DialogShadowFieldTest has a button. Not found in DialogShadowFieldTest: what it is for. |
| [DialogShadowRootTest](tests-dialogshadowroottest.md) | tests | Svelte | 76.5 | Both have a button that can take focus. | Only this one can appear only sometimes, and has a button in a main and a main. Only DialogShadowRootTest has a button. Not found in DialogShadowRootTest: what it is for. |
| [RadioGroupTest](tests-radiogrouptest.md) | tests | Svelte | 71.1 | Both are mains. Both can appear only sometimes, have a button that can take focus, and have a button in a main and a main. | Only RadioGroupTest has a button that can carry a label, show content and be pressed. |
| [NavigationMenuForceMountTest](tests-navigationmenuforcemounttest.md) | tests | Svelte | 69.2 | Both are mains. Both can appear only sometimes, and have a button in a main and a main. | Only this one has a button that can take focus. Only NavigationMenuForceMountTest has a button that can show content. |
| [CalendarTest](tests-calendartest.md) | tests | Svelte | 71.6 | Both are mains. Both can appear only sometimes, and have a button in a main and a main. | Only this one has a button that can take focus. Only CalendarTest can show content, and has a button that can be pressed. |
| [DateFieldTest](tests-datefieldtest.md) | tests | Svelte | 70.1 | Both are mains. Both can appear only sometimes, and have a button in a main and a main. | Only this one has a button that can take focus. Only DateFieldTest can show content, and has a button that can be pressed. |
