---
name: Carousel
repository: rhodist-pilot/naive-ui
source: src/carousel/src/Carousel.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 59.18
findings:
  - boolean input hygiene
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - focus management
  - form field name
  - form integration
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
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

# Carousel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Carousel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Carousel"]{0.6000, 1.0000, 0.6606, 0.2143, 0.0000, 0.5000, 0.5833, 1.0000, 0.8800, 0.3000, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: defaultIndex, currentIndex, showArrow, dotType, dotPlacement, slidesPerView, spaceBetween, centeredSlides, direction, autoplay, interval, loop, effect, showDots, trigger, transitionStyle, transitionProps, draggable, prevSlideStyle, nextSlideStyle, touchable, mousewheel, keyboard, onUpdate:currentIndex, onUpdateCurrentIndex. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 160.3 KB of code from outside its repository, mostly from lodash-es, @juggle/resize-observer, seemly. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 62.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 10.4 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 138 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 1016 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._
- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

#### API Design

- **Input count.** The component takes 25 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: dotType, dotPlacement, slidesPerView, direction, effect, trigger, transitionStyle, transitionProps, prevSlideStyle, nextSlideStyle, onUpdate:currentIndex, onUpdateCurrentIndex. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **On/off inputs.** Some on/off inputs look like one choice split into several: showArrow / showDots. Combine them into a single input that lists the options. _Effort: large._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NCarouselArrow"] --> c["Carousel"]
  p1["NCarouselDots"] --> c
  p2["VResizeObserver"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Carousel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Carousel: [0.93, 0.50] radius: 8, color: #1a7f37
    CarouselDots: [0.60, 0.60]
    RefOptionList: [0.28, 0.67]
    SelectContent: [0.27, 0.76]
    ComboboxChipRemove: [0.26, 0.97]
    DialogClose: [0.24, 0.62]
    ToolbarButton: [0.24, 0.70]
    BaseSelect: [0.24, 0.57]
    Cascader: [0.24, 0.69]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CarouselDots](naive-ui-carouseldots.md) | naive-ui | Vue | 65.4 | Both have a button that can be selected, react to hover, respond to keys and take focus. | This one is a list box and CarouselDots is a tab list. Only this one can appear only sometimes, has an icon that can draw a picture, and has an icon in a button. |
| [RefOptionList](../react-component-select/rc-component-select-refoptionlist.md) | @rc-component/select | React | 69.6 | Both are list boxes. Both can be selected, react to hover and be pressed, and have a list box. | Only this one has a button that can respond to keys and take focus, and has an icon that can draw a picture. Only RefOptionList has a list box that can be pressed and show content, and has a group that can carry a label. |
| [SelectContent](../rhodist-pilot-primitives/radix-ui-react-select-selectcontent.md) | @radix-ui/react-select | React | 74.5 | Both are list boxes. Both can respond to keys, take focus and appear only sometimes, and have a list box. | Only this one has a button that can be selected, react to hover and be pressed. Only SelectContent can appear elsewhere on the page, and has a list box that can show content. |
| [ComboboxChipRemove](../mui-base-ui/base-ui-react-comboboxchipremove.md) | @base-ui/react | React | 87.2 | Both have a button that can respond to keys, take focus and be pressed. | This one is a list box and ComboboxChipRemove is a button. Only this one has a button that can be selected and react to hover, and has a button in a tab list. Only ComboboxChipRemove has a button that can show content. |
| [DialogClose](../rhodist-pilot-bits-ui/bits-ui-dialogclose.md) | bits-ui | Svelte | 66.6 | Both can appear only sometimes, and have a button that can respond to keys, take focus and be pressed. | This one is a list box and DialogClose is a button. Only this one has a button that can be selected and react to hover, and has a button in a tab list. Only DialogClose has a button that can be disabled and show content, and has room for content in a button. |
| [ToolbarButton](../rhodist-pilot-bits-ui/bits-ui-toolbarbutton.md) | bits-ui | Svelte | 71.3 | Both can appear only sometimes, and have a button that can respond to keys, take focus and be pressed. | This one is a list box and ToolbarButton is a button. Only this one has a button that can be selected and react to hover, and has a button in a tab list. Only ToolbarButton has a button that can be disabled and show content, and has room for content in a button. |
| [BaseSelect](../react-component-select/rc-component-select-baseselect.md) | @rc-component/select | React | 63.6 | Both can appear only sometimes, and have a button that can respond to keys, take focus and be pressed. | Only this one has a button that can be selected and react to hover, and has an icon that can draw a picture. Only BaseSelect has a button that can carry a label and show content. Not found in BaseSelect: what it is for. |
| [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) | @rc-component/cascader | React | 70.3 | Both can appear only sometimes, and have a button that can respond to keys, take focus and be pressed. | Only this one has a button that can be selected and react to hover, and has an icon that can draw a picture. Only Cascader has a button that can carry a label and show content. Not found in Cascader: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
