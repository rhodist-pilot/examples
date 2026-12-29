---
name: FocusScope
repository: rhodist-pilot/primitives
source: packages/react/focus-scope/src/focus-scope.tsx
framework: React
written or installed: written
owner: none
score: 73.72
findings:
  - component description
  - edge case coverage
  - empty state handling
  - error containment
  - input defaults
  - null tolerance
  - pluralization
  - simple functions
  - ssr compatibility
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.3.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# FocusScope

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FocusScope
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["FocusScope"]{1.0000, 0.9524, 0.3571, 0.7692, 1.0000, 0.7500, 1.0000, 0.0000, 0.2000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 40 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.div"] --> c["FocusScope"]
  c --> u0["DialogContent"]
  c --> u1["MenuContent"]
  c --> u2["MenuSubContent"]
  c --> u3["PopoverContent"]
  c --> u4["SelectContent"]
```

**Components built on FocusScope**

- [DialogContent](radix-ui-react-dialog-dialogcontent.md)
- [MenuContent](radix-ui-react-menu-menucontent.md)
- [MenuSubContent](radix-ui-react-menu-menusubcontent.md)
- [PopoverContent](radix-ui-react-popover-popovercontent.md)
- [SelectContent](radix-ui-react-select-selectcontent.md)

## Similarity

```mermaid
quadrantChart
    title FocusScope
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FocusScope: [0.93, 0.50] radius: 8, color: #1a7f37
    Command: [0.27, 0.49]
    SliderThumb: [0.27, 0.38]
    Menu: [0.24, 0.49]
    ComboboxChipRemove: [0.21, 0.73]
    AlertDialogContent: [0.20, 0.58]
    DialogContent: [0.20, 0.57]
    PopoverContent: [0.20, 0.56]
    CdkTree: [0.18, 0.74]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Command](../rhodist-pilot-bits-ui/bits-ui-command.md) | bits-ui | Svelte | 73.1 | Both can respond to keys, take focus and show content. | Only Command can appear only sometimes, and has room for content in an application and text in an application. Not found in this one: what it is for. |
| [SliderThumb](../rhodist-pilot-bits-ui/bits-ui-sliderthumb.md) | bits-ui | Svelte | 66.6 | Both can respond to keys, take focus and show content. | Only SliderThumb can appear only sometimes, and has room for content in text. Not found in either: what it is for. |
| [Menu](../react-component-menu/rc-component-menu-menu.md) | @rc-component/menu | React | 73.2 | Both can respond to keys, take focus and show content. | Only Menu can be hidden. Not found in this one: what it is for. |
| [ComboboxChipRemove](../mui-base-ui/base-ui-react-comboboxchipremove.md) | @base-ui/react | React | 87.2 | Both can respond to keys, take focus and show content. | Only ComboboxChipRemove has a button that can be pressed. Not found in this one: what it is for. |
| [AlertDialogContent](radix-ui-react-alert-dialog-alertdialogcontent.md) | @radix-ui/react-alert-dialog | React | 78.4 | Both can respond to keys, take focus and show content. | Only AlertDialogContent can appear only sometimes. Not found in this one: what it is for. |
| [DialogContent](radix-ui-react-dialog-dialogcontent.md) | @radix-ui/react-dialog | React | 77.9 | Both can respond to keys, take focus and show content. | Only DialogContent can appear only sometimes. Not found in either: what it is for. |
| [PopoverContent](radix-ui-react-popover-popovercontent.md) | @radix-ui/react-popover | React | 77.3 | Both can respond to keys, take focus and show content. | Only PopoverContent can appear only sometimes. Not found in either: what it is for. |
| [CdkTree](../angular-components/angular-cdk-cdktree.md) | @angular/cdk | Angular | 88.0 | Both can respond to keys and show content. | Only this one can take focus. Not found in this one: what it is for. |
