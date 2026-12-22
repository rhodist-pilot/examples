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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: defaultIndex, currentIndex, showArrow, dotType, dotPlacement, slidesPerView, spaceBetween, centeredSlides, direction, autoplay, interval, loop, effect, showDots, trigger, transitionStyle, transitionProps, draggable, prevSlideStyle, nextSlideStyle, touchable, mousewheel, keyboard, onUpdate:currentIndex, onUpdateCurrentIndex. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 160.3 KB of code from outside its repository, most of it from lodash-es, @juggle/resize-observer, seemly. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 62259 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 10385 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 138. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 1016 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._
- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

#### API Design

- **Input count.** The component takes 25 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: dotType, dotPlacement, slidesPerView, direction, effect, trigger, transitionStyle, transitionProps, prevSlideStyle, nextSlideStyle, onUpdate:currentIndex, onUpdateCurrentIndex. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: showArrow / showDots. _Effort: large._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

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
    RefOptionList: [0.28, 0.63]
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
| [RefOptionList](../react-component-select/rc-component-select-refoptionlist.md) | @rc-component/select | React | 66.7 | Both are list boxes. Both can be selected, react to hover and be pressed, and have a list box. | Only this one has a button that can respond to keys and take focus, and has an icon that can draw a picture. Only RefOptionList has a list box that can be pressed and show content, and has a group that can carry a label. |
| [SelectContent](../rhodist-pilot-primitives/radix-ui-react-select-selectcontent.md) | @radix-ui/react-select | React | 74.5 | Both are list boxes. Both can respond to keys, take focus and appear only sometimes, and have a list box. | Only this one has a button that can be selected, react to hover and be pressed. Only SelectContent can appear elsewhere on the page, and has a list box that can show content. |
| [ComboboxChipRemove](../mui-base-ui/base-ui-react-comboboxchipremove.md) | @base-ui/react | React | 87.2 | Both have a button that can respond to keys, take focus and be pressed. | This one is a list box and ComboboxChipRemove is a button. Only this one has a button that can be selected and react to hover, and has a button in a tab list. Only ComboboxChipRemove has a button that can show content. |
| [DialogClose](../rhodist-pilot-bits-ui/bits-ui-dialogclose.md) | bits-ui | Svelte | 66.6 | Both can appear only sometimes, and have a button that can respond to keys, take focus and be pressed. | This one is a list box and DialogClose is a button. Only this one has a button that can be selected and react to hover, and has a button in a tab list. Only DialogClose has a button that can be disabled and show content, and has room for content in a button. |
| [ToolbarButton](../rhodist-pilot-bits-ui/bits-ui-toolbarbutton.md) | bits-ui | Svelte | 71.3 | Both can appear only sometimes, and have a button that can respond to keys, take focus and be pressed. | This one is a list box and ToolbarButton is a button. Only this one has a button that can be selected and react to hover, and has a button in a tab list. Only ToolbarButton has a button that can be disabled and show content, and has room for content in a button. |
| [BaseSelect](../react-component-select/rc-component-select-baseselect.md) | @rc-component/select | React | 63.6 | Both can appear only sometimes, and have a button that can respond to keys, take focus and be pressed. | Only this one has a button that can be selected and react to hover, and has an icon that can draw a picture. Only BaseSelect has a button that can carry a label and show content. Not found in BaseSelect: what it is for. |
| [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) | @rc-component/cascader | React | 70.3 | Both can appear only sometimes, and have a button that can respond to keys, take focus and be pressed. | Only this one has a button that can be selected and react to hover, and has an icon that can draw a picture. Only Cascader has a button that can carry a label and show content. Not found in Cascader: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
