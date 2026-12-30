---
name: TypedSegmented
repository: react-component/segmented
source: es/index.js
framework: React
written or installed: installed
owner: none
score: 76.92
findings:
  - component description
  - composed content
  - few inputs
  - few runtime dependencies
  - form field name
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# TypedSegmented

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TypedSegmented
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TypedSegmented"]{0.8571, 1.0000, 0.8333, 0.0000, 0.5952, 0.9250, 1.0000, 1.0000, 0.5625, 0.8000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: options, defaultValue, value, onChange, disabled, prefixCls, direction, motionName, vertical, name, classNames, styles, itemRender, ref, className, style. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 7 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 67.1 KB of code from outside its repository, mostly from @rc-component/motion, @rc-component/util, react-is. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 16 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

#### Code Quality

- **Complexity.** One function has 16 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `index.js:1`: '\_extends' is a function.

### Impact

```mermaid
flowchart LR
  p0["InternalSegmentedOption"] --> c["TypedSegmented"]
  p1["MotionThumb"] --> c
```

## Similarity

```mermaid
quadrantChart
    title TypedSegmented
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TypedSegmented: [0.93, 0.50] radius: 8, color: #1a7f37
    Rating: [0.40, 0.49]
    WaRadioGroup: [0.37, 0.46]
    RadioGroup: [0.37, 0.58]
    BodyRadio: [0.33, 0.24]
    Radio: [0.33, 0.37]
    RadioButton: [0.33, 0.39]
    NzSegmented: [0.33, 0.47]
    RadioGroupItem: [0.30, 0.39]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Rating](../rhodist-pilot-spark-web/spark-ui-components-rating.md) | @spark-ui/components | React | 76.6 | Both are radio groups. Both have a radio button that can respond to keys, change a value and be on or off, and have a radio group that can carry a label. | Only this one has a radio group that can take focus and run in a set direction, and has a radio button that can react to focus. Only Rating has a radio group that can react to hover and be marked invalid, and has a radio button that can react to hover. |
| [WaRadioGroup](../rhodist-pilot-webawesome/awesome-me-webawesome-waradiogroup.md) | @awesome.me/webawesome | Lit | 74.4 | Both are radio groups. Both can respond to keys, have a radio group that can run in a set direction and carry a label, and have text that can be pressed. | Only this one has a radio group that can take focus, and has a radio button that can respond to keys and react to focus. Only WaRadioGroup has a radio group that can be pressed, respond to keys and carry a description. |
| [RadioGroup](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiogroup.md) | @radix-ui/react-radio-group | React | 81.8 | Both are radio groups. Both can react to focus, be disabled and take focus, and have a radio group that can run in a set direction. | Only this one has a radio button that can respond to keys and work in a form, and has a radio group that can carry a label. Only RadioGroup has a radio group that can be disabled and be required. |
| [BodyRadio](../rhodist-pilot-naive-ui/naive-ui-bodyradio.md) | naive-ui | Vue | 61.4 | Both have a radio button that can react to focus, work in a form, be disabled and change a value. | This one is a radio group and BodyRadio is a radio button. Only this one has a radio group that can take focus and run in a set direction, and has a radio button that can respond to keys. Only BodyRadio can appear only sometimes, has a radio button that can hold a value, and has text. |
| [Radio](../rhodist-pilot-naive-ui/naive-ui-radio.md) | naive-ui | Vue | 69.1 | Both have a radio button that can react to focus, work in a form, be disabled and change a value. | This one is a radio group and Radio is a radio button. Only this one has a radio group that can take focus and run in a set direction, and has a radio button that can respond to keys. Only Radio can appear only sometimes, has a radio button that can hold a value, and has text. |
| [RadioButton](../rhodist-pilot-naive-ui/naive-ui-radiobutton.md) | naive-ui | Vue | 70.2 | Both have a radio button that can react to focus, work in a form, be disabled and change a value. | This one is a radio group and RadioButton is a radio button. Only this one has a radio group that can take focus and run in a set direction, and has a radio button that can respond to keys. Only RadioButton can appear only sometimes, has a radio button that can hold a value, and has text. |
| [NzSegmented](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzsegmented.md) | ng-zorro-antd | Angular | 75.1 | Both are radio groups. Both can show content, and have a radio group that can take focus and carry a label. | Only this one has a radio group that can run in a set direction, and has a radio button that can respond to keys and react to focus. Only NzSegmented can appear only sometimes. |
| [RadioGroupItem](../rhodist-pilot-bits-ui/bits-ui-radiogroupitem.md) | bits-ui | Svelte | 70.1 | Both have a radio button that can respond to keys, react to focus, be disabled and change a value. | This one is a radio group and RadioGroupItem is a radio button. Only this one has a radio group that can run in a set direction and carry a label, and has a radio button that can work in a form. Only RadioGroupItem can appear only sometimes, has a radio button that can be pressed, and has room for content in a radio button. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
