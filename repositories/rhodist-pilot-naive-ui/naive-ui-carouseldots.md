---
name: CarouselDots
repository: rhodist-pilot/naive-ui
source: src/carousel/src/CarouselDots.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 65.36
findings:
  - button name
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - semantic elements
  - simple functions
  - ssr compatibility
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# CarouselDots

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CarouselDots
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["CarouselDots"]{0.6818, 1.0000, 0.8400, 0.2143, 0.0000, 0.5000, 0.8250, 1.0000, 1.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: total, currentIndex, dotType, trigger, keyboard. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 0.7 KB of code from outside its repository, mostly from seemly. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 24 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: dotType, trigger. Add a type to each one. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["CarouselDots"] --> u0["Carousel"]
```

**Components built on CarouselDots**

- [Carousel](naive-ui-carousel.md)

## Similarity

```mermaid
quadrantChart
    title CarouselDots
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CarouselDots: [0.93, 0.50] radius: 8, color: #1a7f37
    Carousel: [0.60, 0.40]
    TabNavList: [0.36, 0.55]
    ComboboxChipRemove: [0.29, 0.86]
    TabsList: [0.28, 0.74]
    BaseSelect: [0.25, 0.47]
    Cascader: [0.25, 0.58]
    GenericTreeSelect: [0.25, 0.55]
    SelectInput: [0.25, 0.65]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Carousel](naive-ui-carousel.md) | naive-ui | Vue | 59.2 | Both have a button that can be selected, react to hover, respond to keys and take focus. | This one is a tab list and Carousel is a list box. Only Carousel can appear only sometimes, has an icon that can draw a picture, and has an icon in a button. |
| [TabNavList](../react-component-tabs/rc-component-tabs-tabnavlist.md) | @rc-component/tabs | React | 68.5 | Both are tab lists. Both can respond to keys, have a button that can be pressed, and have a button in a tab list and a tab list. | Only this one has a button that can be selected, react to hover and respond to keys. Only TabNavList has a tab list that can respond to keys and run in a set direction, and has a button that can carry a label. |
| [ComboboxChipRemove](../mui-base-ui/base-ui-react-comboboxchipremove.md) | @base-ui/react | React | 87.2 | Both have a button that can respond to keys, take focus and be pressed. | This one is a tab list and ComboboxChipRemove is a button. Only this one has a button that can be selected and react to hover, and has a button in a tab list. Only ComboboxChipRemove has a button that can show content. |
| [TabsList](../rhodist-pilot-primitives/radix-ui-react-tabs-tabslist.md) | @radix-ui/react-tabs | React | 79.6 | Both are tab lists. Both can take focus and be pressed, and have a tab list. | Only this one has a button that can be selected, react to hover and respond to keys. Only TabsList can react to focus, and has a tab list that can run in a set direction and show content. |
| [BaseSelect](../react-component-select/rc-component-select-baseselect.md) | @rc-component/select | React | 63.6 | Both have a button that can respond to keys, take focus and be pressed. | Only this one has a button that can be selected and react to hover. Only BaseSelect can appear only sometimes, and has a button that can carry a label and show content. Not found in BaseSelect: what it is for. |
| [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) | @rc-component/cascader | React | 70.3 | Both have a button that can respond to keys, take focus and be pressed. | Only this one has a button that can be selected and react to hover. Only Cascader can appear only sometimes, and has a button that can carry a label and show content. Not found in Cascader: what it is for. |
| [GenericTreeSelect](../react-component-tree-select/rc-component-tree-select-generictreeselect.md) | @rc-component/tree-select | React | 68.5 | Both have a button that can respond to keys, take focus and be pressed. | Only this one has a button that can be selected and react to hover. Only GenericTreeSelect can appear only sometimes, and has a button that can carry a label and show content. Not found in GenericTreeSelect: what it is for. |
| [SelectInput](../react-component-select/rc-component-select-selectinput.md) | @rc-component/select | React | 74.3 | Both have a button that can respond to keys, take focus and be pressed. | Only this one has a button that can be selected and react to hover. Only SelectInput can appear only sometimes, and has a button that can carry a label and show content. Not found in SelectInput: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
