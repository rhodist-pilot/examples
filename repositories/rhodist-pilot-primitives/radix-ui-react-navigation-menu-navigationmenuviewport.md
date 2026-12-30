---
name: NavigationMenuViewport
repository: rhodist-pilot/primitives
source: packages/react/navigation-menu/src/navigation-menu.tsx
framework: React
written or installed: written
owner: none
score: 73.07
findings:
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.4.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NavigationMenuViewport

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NavigationMenuViewport
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["NavigationMenuViewport"]{1.0000, 1.0000, 0.8000, 0.2143, 0.7000, 0.5000, 0.6333, 1.0000, 0.8000, 0.2500, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeNavigationMenu. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 34.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Code Quality

- **File size.** The component is 1118 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 26 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `navigation-menu.tsx:771`: Calling setState synchronously within an effect can trigger cascading renders
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DismissableLayer"] --> c["NavigationMenuViewport"]
  p1["FocusGroup"] --> c
  p2["NavigationMenuContentImpl"] --> c
  p3["NavigationMenuViewportImpl"] --> c
  p4["NavigationMenuViewportItem"] --> c
  p5["Presence"] --> c
  p6["Primitive.div"] --> c
  p7["Slottable"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NavigationMenuViewport
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NavigationMenuViewport: [0.93, 0.50] radius: 8, color: #1a7f37
    Dropdown: [0.35, 0.41]
    AlertDialogPortal: [0.30, 0.46]
    CursorHandle: [0.30, 0.53]
    DialogPortal: [0.30, 0.47]
    Follower: [0.30, 0.42]
    ListboxOptions: [0.30, 0.58]
    MenuItems: [0.30, 0.56]
    NavigationMenuContent: [0.30, 0.52]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Dropdown](../rhodist-pilot-naive-ui/naive-ui-dropdown.md) | naive-ui | Vue | 67.9 | Both can react to hover, appear elsewhere on the page, appear only sometimes and show content. | Not found in either: what it is for. |
| [AlertDialogPortal](radix-ui-react-alert-dialog-alertdialogportal.md) | @radix-ui/react-alert-dialog | React | 70.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one can react to hover. Not found in this one: what it is for. Not found in AlertDialogPortal: what it is for and what it is made of. |
| [CursorHandle](../compose-foundation/foundation-cursorhandle.md) | foundation | Jetpack Compose | 74.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one can react to hover. Not found in this one: what it is for. Not found in CursorHandle: what it is for and what it is made of. |
| [DialogPortal](radix-ui-react-dialog-dialogportal.md) | @radix-ui/react-dialog | React | 71.0 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one can react to hover. Not found in this one: what it is for. Not found in DialogPortal: what it is for and what it is made of. |
| [Follower](../vueuc/vueuc-follower.md) | vueuc | Vue | 68.2 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one can react to hover. Not found in this one: what it is for. Not found in Follower: what it is for and what it is made of. |
| [ListboxOptions](../rhodist-pilot-headlessui/headlessui-react-listboxoptions.md) | @headlessui/react | React | 77.7 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one can react to hover. Not found in this one: what it is for. Not found in ListboxOptions: what it is for and what it is made of. |
| [MenuItems](../rhodist-pilot-headlessui/headlessui-react-menuitems.md) | @headlessui/react | React | 76.8 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one can react to hover. Not found in this one: what it is for. Not found in MenuItems: what it is for and what it is made of. |
| [NavigationMenuContent](radix-ui-react-navigation-menu-navigationmenucontent.md) | @radix-ui/react-navigation-menu | React | 74.2 | Both can appear elsewhere on the page, appear only sometimes and show content. | Only this one can react to hover. Not found in this one: what it is for. Not found in NavigationMenuContent: what it is for and what it is made of. |
