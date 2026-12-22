---
name: Calendar
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/calendar/components/calendar.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 69.03
findings:
  - component description
  - edge case coverage
  - element access
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Calendar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Calendar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Calendar"]{1.0000, 0.6700, 0.2882, 0.0000, 0.7857, 0.9167, 1.0000, 0.6897, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: child, children, id, ref, value, onValueChange, type. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input count.** The component takes 29 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 9 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 52705 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 83.7 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 8612 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["Calendar"] --> u0["SsrIdsTest"]
```

**Components built on Calendar**

- [SsrIdsTest](bits-ui-ssridstest.md)

## Similarity

```mermaid
quadrantChart
    title Calendar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Calendar: [0.93, 0.50] radius: 8, color: #1a7f37
    NavigationMenuList: [0.30, 0.69]
    TableBodyCellRenderer: [0.30, 0.40]
    RangeCalendar: [0.28, 0.51]
    PopoverClose: [0.27, 0.44]
    SliderThumb: [0.24, 0.46]
    CdkTree: [0.23, 0.82]
    ScrollingList.Items: [0.23, 0.67]
    Accordion: [0.23, 0.55]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NavigationMenuList](../mui-base-ui/base-ui-react-navigationmenulist.md) | @base-ui/react | React | 80.5 | Both can respond to keys, appear only sometimes and show content. | Only this one has room for content. Not found in either: what it is for. |
| [TableBodyCellRenderer](../rhodist-pilot-spark-web/spark-ui-components-tablebodycellrenderer.md) | @spark-ui/components | React | 63.1 | Both can respond to keys, appear only sometimes and show content. | Only this one has room for content. Only TableBodyCellRenderer has text in a cell. Not found in this one: what it is for. |
| [RangeCalendar](bits-ui-rangecalendar.md) | bits-ui | Svelte | 69.5 | Both can respond to keys, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [PopoverClose](bits-ui-popoverclose.md) | bits-ui | Svelte | 65.6 | Both can respond to keys, appear only sometimes and show content, and have room for content. | Only PopoverClose has a button that can be pressed. Not found in this one: what it is for. |
| [SliderThumb](bits-ui-sliderthumb.md) | bits-ui | Svelte | 66.6 | Both can respond to keys, appear only sometimes and show content, and have room for content. | Only SliderThumb has text that can take focus. Not found in either: what it is for. |
| [CdkTree](../angular-components/angular-cdk-cdktree.md) | @angular/cdk | Angular | 88.0 | Both can respond to keys and show content. | Only this one can appear only sometimes, and has room for content. Not found in this one: what it is for. |
| [ScrollingList.Items](../rhodist-pilot-spark-web/spark-ui-components-scrollinglist-items.md) | @spark-ui/components | React | 79.3 | Both can respond to keys and show content. | Only this one can appear only sometimes, and has room for content. Not found in this one: what it is for. |
| [Accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordion.md) | @radix-ui/react-accordion | React | 72.0 | Both can respond to keys, appear only sometimes and show content. | Not found in either: what it is for. |
