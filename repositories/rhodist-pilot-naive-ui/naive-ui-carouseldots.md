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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: total, currentIndex, dotType, trigger, keyboard. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 0.7 KB of code from outside its repository, most of it from seemly. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 24. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: dotType, trigger. _Effort: medium._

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
