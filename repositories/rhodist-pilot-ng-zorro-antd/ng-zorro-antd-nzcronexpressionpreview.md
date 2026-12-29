---
name: NzCronExpressionPreview
repository: rhodist-pilot/ng-zorro-antd
source: components/cron-expression/cron-expression-preview.component.ts
framework: Angular
written or installed: written
owner: "@OriginRing"
score: 67.25
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input documentation
  - interaction tests
  - keyboard operability
  - pluralization
  - semantic elements
  - state coverage
  - translatable text
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzCronExpressionPreview

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzCronExpressionPreview
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzCronExpressionPreview"]{0.5555, 1.0000, 1.0000, 0.0000, 0.3077, 0.5952, 0.9167, 1.0000, 0.6667, 0.5000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: TimeList, visible, locale, nzSemantic, onLoadMorePreview. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 33.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["NzCronExpressionPreview"] --> u0["NzCronExpression"]
```

**Components built on NzCronExpressionPreview**

- [NzCronExpression](ng-zorro-antd-nzcronexpression.md)

## Similarity

```mermaid
quadrantChart
    title NzCronExpressionPreview
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzCronExpressionPreview: [0.93, 0.50] radius: 8, color: #1a7f37
    NzListItemActions: [0.45, 0.53]
    List.Item: [0.44, 0.60]
    FixedWidgets: [0.40, 0.59]
    NavigationMenuItem · bits-ui: [0.36, 0.52]
    Breadcrumb.Item: [0.30, 0.65]
    Li · docs: [0.30, 0.30]
    Li · naive-ui: [0.30, 0.59]
    NavigationMenuItem · base-ui/react: [0.30, 0.74]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzListItemActions](ng-zorro-antd-nzlistitemactions.md) | ng-zorro-antd | Angular | 68.8 | Both can appear only sometimes, have a list item that can show content, and have a list item in a list and a list. | Only this one can be pressed. Not found in this one: what it is for. |
| [List.Item](../rhodist-pilot-ant-design/antd-list-item.md) | antd | React | 73.0 | Both can appear only sometimes, have a list item that can show content, and have a list item in a list and a list. | Only this one can be pressed. Only List.Item has room for content. Not found in either: what it is for. |
| [FixedWidgets](ng-zorro-antd-fixedwidgets.md) | ng-zorro-antd | Angular | 72.7 | Both can be pressed, have a list item that can show content, and have a list item in a list and a list. | Only this one can appear only sometimes. Only FixedWidgets has an icon that can draw a picture, and has an icon in an image and an image. Not found in either: what it is for. |
| [NavigationMenuItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenuitem.md) | bits-ui | Svelte | 68.7 | Both can appear only sometimes, and have a list item that can show content. | Only this one can be pressed, and has a list item in a list and a list. Only NavigationMenuItem · bits-ui has a list item and room for content. Not found in this one: what it is for. |
| [Breadcrumb.Item](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-item.md) | @spark-ui/components | React | 76.3 | Both have a list item that can show content. | Only this one can be pressed and appear only sometimes, and has a list item in a list. Only Breadcrumb.Item has a list item. Not found in this one: what it is for. |
| [Li · docs](../rhodist-pilot-bits-ui/docs-li.md) | docs | Svelte | 55.4 | Both have a list item that can show content. | Only this one can be pressed and appear only sometimes, and has a list item in a list. Only Li · docs has a list item. Not found in this one: what it is for. |
| [Li · naive-ui](../rhodist-pilot-naive-ui/naive-ui-li.md) | naive-ui | Vue | 72.4 | Both have a list item that can show content. | Only this one can be pressed and appear only sometimes, and has a list item in a list. Only Li · naive-ui has a list item. Not found in this one: what it is for. |
| [NavigationMenuItem · @base-ui/react](../mui-base-ui/base-ui-react-navigationmenuitem.md) | @base-ui/react | React | 81.4 | Both have a list item that can show content. | Only this one can be pressed and appear only sometimes, and has a list item in a list. Only NavigationMenuItem · @base-ui/react has a list item. Not found in this one: what it is for. |
