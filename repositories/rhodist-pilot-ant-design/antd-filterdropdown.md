---
name: FilterDropdown
repository: rhodist-pilot/ant-design
source: components/table/hooks/useFilter/FilterDropdown.tsx
framework: React
written or installed: written
owner: none
score: 52.49
findings:
  - component description
  - edge case coverage
  - element access
  - few hardcoded values
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - keyboard operability
  - null tolerance
  - semantic elements
  - simple functions
  - small files
  - spacing tokens
  - style overrides
  - test existence
  - theme compatibility
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# FilterDropdown

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FilterDropdown
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["FilterDropdown"]{0.6250, 0.2629, 0.6048, 0.2143, 0.0000, 0.5000, 0.6011, 1.0000, 1.0000, 0.6667, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: tablePrefixCls, prefixCls, dropdownPrefixCls, column, filterState, filterOnClose, filterMultiple, filterMode, filterSearch, columnKey, children, triggerFilter, locale, getPopupContainer, filterResetToDefaultFilteredValue, rootClassName. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (2 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 420618 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 56740 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 765.1 KB of code from outside its repository, most of it from @rc-component/tree, @rc-component/form, @rc-component/trigger. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 55. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 536 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `FilterDropdown.tsx:247`: React Hook useEffect has a missing dependency: 'onSelectKeys'
  - `FilterDropdown.tsx:271`: Calling setState synchronously within an effect can trigger cascading renders
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 16 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: triggerFilter (event). _Effort: large._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Dropdown"] --> c["FilterDropdown"]
```

## Similarity

```mermaid
quadrantChart
    title FilterDropdown
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FilterDropdown: [0.93, 0.50] radius: 8, color: #1a7f37
    NzInputWrapper: [0.49, 0.88]
    TabsTest: [0.44, 0.80]
    NzPageHeader: [0.43, 0.78]
    NzAlert: [0.39, 0.97]
    ComboboxClear: [0.39, 0.97]
    CopyBtn: [0.38, 0.76]
    BaseInput: [0.36, 0.89]
    Combobox.ClearButton: [0.34, 0.97]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzInputWrapper](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzinputwrapper.md) | ng-zorro-antd | Angular | 75.1 | Both can appear only sometimes, have a button that can take focus and show content, and have text that can show content. | Only this one has a button. Only NzInputWrapper has a button that can be pressed, and has a button in text and room for content in a button. Not found in either: what it is for. |
| [TabsTest](../rhodist-pilot-bits-ui/tests-tabstest.md) | tests | Svelte | 70.3 | Both can appear only sometimes, have a button that can take focus and show content, and have text that can show content. | Only this one has room for content in text, a button and text. Only TabsTest has a button that can be pressed, and has text in a main and a button in a main. Not found in this one: what it is for. |
| [NzPageHeader](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzpageheader.md) | ng-zorro-antd | Angular | 69.5 | Both can appear only sometimes, have a button that can take focus, and have text that can show content. | Only this one has a button that can show content, and has room for content in text. Only NzPageHeader can be pressed. Not found in either: what it is for. |
| [NzAlert](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzalert.md) | ng-zorro-antd | Angular | 82.3 | Both can appear only sometimes, have a button that can take focus, and have text that can show content. | Only this one has a button that can show content, and has room for content in text and room for content. Only NzAlert has a button that can be pressed, and has text in a button. Not found in either: what it is for. |
| [ComboboxClear](../mui-base-ui/base-ui-react-comboboxclear.md) | @base-ui/react | React | 87.9 | Both can appear only sometimes, and have a button that can take focus and show content. | Only this one has text that can show content, and has room for content in text. Only ComboboxClear has a button that can be pressed. Not found in this one: what it is for. |
| [CopyBtn](antd-copybtn.md) | antd | React | 68.1 | Both can appear only sometimes, have a button that can take focus, have text that can show content, and have room for content in text. | Only this one has a button that can show content. Only CopyBtn has a button that can carry a label and be pressed. Not found in this one: what it is for. |
| [BaseInput](../react-component-input/rc-component-input-baseinput.md) | @rc-component/input | React | 76.1 | Both can appear only sometimes, have a button that can take focus and show content, and have text that can show content. | Only BaseInput has a button that can carry a label and be pressed, and has a button in text. Not found in either: what it is for. |
| [Combobox.ClearButton](../rhodist-pilot-spark-web/spark-ui-components-combobox-clearbutton.md) | @spark-ui/components | React | 81.4 | Both can appear only sometimes, have a button that can take focus, and have text that can show content. | Only this one has a button that can show content, and has room for content in text and text. Only Combobox.ClearButton has a button that can be pressed, and has an icon in a button and text in a button. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
