---
name: FocusScope
repository: rhodist-pilot/primitives
source: packages/react/focus-scope/src/focus-scope.tsx
framework: React
written or installed: written
owner: none
score: 72.2
findings:
  - component description
  - composed content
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
rhodist version: source-42e1f44fabbe
---

# FocusScope

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FocusScope
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["FocusScope"]{1.0000, 0.9524, 0.3571, 0.7692, 1.0000, 0.7500, 1.0000, 0.0000, 0.2000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 40. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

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
    Command: [0.27, 0.52]
    SliderThumb: [0.27, 0.41]
    Menu: [0.24, 0.52]
    ComboboxChipRemove: [0.21, 0.72]
    AlertDialogContent: [0.20, 0.60]
    DialogContent: [0.20, 0.60]
    PopoverContent: [0.20, 0.59]
    CdkTree: [0.18, 0.76]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Command](../rhodist-pilot-bits-ui/bits-ui-command.md) | bits-ui | Svelte | 73.1 | Both can respond to keys, take focus and show content. | Only Command can appear only sometimes, and has room for content in an application and text in an application. Not found in this one: what it is for. |
| [SliderThumb](../rhodist-pilot-bits-ui/bits-ui-sliderthumb.md) | bits-ui | Svelte | 66.6 | Both can respond to keys, take focus and show content. | Only SliderThumb can appear only sometimes, and has room for content in text. Not found in either: what it is for. |
| [Menu](../react-component-menu/rc-component-menu-menu.md) | @rc-component/menu | React | 73.2 | Both can respond to keys, take focus and show content. | Only Menu can be hidden. Not found in this one: what it is for. |
| [ComboboxChipRemove](../mui-base-ui/base-ui-react-comboboxchipremove.md) | @base-ui/react | React | 85.7 | Both can respond to keys, take focus and show content. | Only ComboboxChipRemove has a button that can be pressed. Not found in this one: what it is for. |
| [AlertDialogContent](radix-ui-react-alert-dialog-alertdialogcontent.md) | @radix-ui/react-alert-dialog | React | 78.4 | Both can respond to keys, take focus and show content. | Only AlertDialogContent can appear only sometimes. Not found in this one: what it is for. |
| [DialogContent](radix-ui-react-dialog-dialogcontent.md) | @radix-ui/react-dialog | React | 77.9 | Both can respond to keys, take focus and show content. | Only DialogContent can appear only sometimes. Not found in either: what it is for. |
| [PopoverContent](radix-ui-react-popover-popovercontent.md) | @radix-ui/react-popover | React | 77.3 | Both can respond to keys, take focus and show content. | Only PopoverContent can appear only sometimes. Not found in either: what it is for. |
| [CdkTree](../angular-components/angular-cdk-cdktree.md) | @angular/cdk | Angular | 88.0 | Both can respond to keys and show content. | Only this one can take focus. Not found in this one: what it is for. |
