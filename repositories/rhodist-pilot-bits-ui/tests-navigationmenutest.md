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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: noViewport, noSubViewport, contentForceMount, viewportForceMount, indicatorForceMount, groupItemProps, subGroupItemProps, subGroupItem1Props, subGroupItem2Props, delayDuration, skipDelayDuration. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 11 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: noViewport, noSubViewport, contentForceMount, viewportForceMount, indicatorForceMount, groupItemProps, subGroupItemProps, subGroupItem1Props, subGroupItem2Props, delayDuration, skipDelayDuration. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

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
