---
name: NzMenuItem
repository: rhodist-pilot/ng-zorro-antd
source: components/menu/menu-item.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 64.12
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - keyboard operability
  - loading state handling
  - null tolerance
  - semantic elements
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NzMenuItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzMenuItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzMenuItem"]{0.3333, 1.0000, 0.6333, 0.0000, 0.5692, 0.5952, 0.9167, 1.0000, 0.4167, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzPaddingLeft, nzDisabled, nzSelected, nzDanger, nzMatchRouterExact, nzMatchRouter. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: nzDisabled, nzSelected, nzDanger, nzMatchRouterExact, nzMatchRouter. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzMenuItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzMenuItem: [0.93, 0.50] radius: 8, color: #1a7f37
    Banner: [0.41, 0.48]
    ButtonNestedSlottable · repo/ssr-testing: [0.41, 0.34]
    ButtonNestedSlottable · repo/ssr-testing: [0.41, 0.34]
    FieldLabel: [0.41, 0.79]
    FormLabel: [0.41, 0.63]
    Label: [0.41, 0.71]
    TooltipDemoControlledTriggerId: [0.41, 0.47]
    AlertDialogTest: [0.39, 0.70]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Banner](../rhodist-pilot-known-components/acmebanner-banner.md) | AcmeBanner | SwiftUI | 63.1 | Both can be pressed, and have text that can show content. | Only this one has room for content in text. Not found in either: what it is for. |
| [ButtonNestedSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-buttonnestedslottable.md) | @repo/ssr-testing | React | 54.3 | Both can be pressed, and have text that can show content. | Only this one has room for content in text. Not found in this one: what it is for. |
| [ButtonNestedSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-buttonnestedslottable.md) | @repo/ssr-testing | React | 54.3 | Both can be pressed, and have text that can show content. | Only this one has room for content in text. Not found in this one: what it is for. |
| [FieldLabel](../mui-base-ui/base-ui-react-fieldlabel.md) | @base-ui/react | React | 81.8 | Both can be pressed, and have text that can show content. | Only this one has room for content in text. Not found in this one: what it is for. |
| [FormLabel](../rhodist-pilot-primitives/radix-ui-react-form-formlabel.md) | @radix-ui/react-form | React | 72.0 | Both can be pressed, and have text that can show content. | Only this one has room for content in text. Not found in this one: what it is for. |
| [Label](../rhodist-pilot-primitives/radix-ui-react-label-label.md) | @radix-ui/react-label | React | 76.9 | Both can be pressed, and have text that can show content. | Only this one has room for content in text. Not found in this one: what it is for. |
| [TooltipDemoControlledTriggerId](../rhodist-pilot-bits-ui/docs-tooltipdemocontrolledtriggerid.md) | docs | Svelte | 62.2 | Both can be pressed, and have text that can show content. | Only this one has room for content in text. Not found in either: what it is for. |
| [AlertDialogTest](../rhodist-pilot-bits-ui/tests-alertdialogtest.md) | tests | Svelte | 76.0 | Both can be pressed, and have text that can show content. | Only this one has room for content in text. Only AlertDialogTest has a button in a main. Not found in this one: what it is for. |
