---
name: ToastViewport
repository: rhodist-pilot/primitives
source: packages/react/toast/src/toast.tsx
framework: React
written or installed: written
owner: none
score: 66.8
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - input defaults
  - input documentation
  - labels from page
  - null tolerance
  - pluralization
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.3.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ToastViewport

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ToastViewport
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ToastViewport"]{0.8000, 1.0000, 0.9333, 0.2619, 0.4000, 0.5000, 0.6245, 1.0000, 0.0000, 0.3334, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeToast. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 12 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 27.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 29 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 797 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `toast.tsx:314`: Expected expression to be used

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DismissableLayer.Branch"] --> c["ToastViewport"]
  p1["FocusProxy"] --> c
  p2["Primitive.ol"] --> c
  p3["VisuallyHidden"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ToastViewport
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ToastViewport: [0.93, 0.50] radius: 8, color: #1a7f37
    NavigationMenuList: [0.35, 0.50]
    PortalDemo: [0.28, 0.41]
    A11ySpinner: [0.27, 0.35]
    A11yRatingDisplay: [0.26, 0.43]
    A11yProgressTracker: [0.26, 0.38]
    A11ySkeleton: [0.26, 0.35]
    Conversations: [0.26, 0.64]
    A11yIcon: [0.26, 0.35]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NavigationMenuList](radix-ui-react-navigation-menu-navigationmenulist.md) | @radix-ui/react-navigation-menu | React | 66.9 | Both can appear elsewhere on the page and appear only sometimes, and have a list that can show content. | Only this one has a list that can take focus, and has text that can show content. Not found in NavigationMenuList: what it is for. |
| [PortalDemo](../rhodist-pilot-bits-ui/docs-portaldemo.md) | docs | Svelte | 61.5 | Both are regions. Both can appear elsewhere on the page and appear only sometimes. | Only this one has a list that can take focus and show content, and has text that can show content. Only PortalDemo has a region. |
| [A11ySpinner](../rhodist-pilot-spark-web/spark-a11yspinner.md) | spark | React | 57.5 | Both are regions. Both can appear only sometimes, and have text that can show content. | Only this one can appear elsewhere on the page, and has a list that can take focus and show content. Only A11ySpinner has a status in a region, text in a status and a region. |
| [A11yRatingDisplay](../rhodist-pilot-spark-web/spark-a11yratingdisplay.md) | spark | React | 62.5 | Both are regions. Both can appear only sometimes, and have text that can show content. | Only this one can appear elsewhere on the page, and has a list that can take focus and show content. Only A11yRatingDisplay has an icon in a region, room for content in a region and text in a region. |
| [A11yProgressTracker](../rhodist-pilot-spark-web/spark-a11yprogresstracker.md) | spark | React | 59.7 | Both are regions. Both can appear only sometimes, have a list that can show content, and have text that can show content. | Only this one can appear elsewhere on the page, and has a list that can take focus. Only A11yProgressTracker has a list item that can mark the current item, has a button that can carry a label, and has text that can be hidden. |
| [A11ySkeleton](../rhodist-pilot-spark-web/spark-a11yskeleton.md) | spark | React | 57.5 | Both are regions. Both can appear only sometimes, and have text that can show content. | Only this one can appear elsewhere on the page, and has a list that can take focus and show content. Only A11ySkeleton can be hidden, and has text in a region and a region. |
| [Conversations](../ant-design-x/ant-design-x-conversations.md) | @ant-design/x | React | 75.3 | Both can appear only sometimes, have a list that can show content, and have text that can show content. | This one is a region and Conversations is a list. Only this one can appear elsewhere on the page, has a list that can take focus, and has text. Only Conversations has a separator in a list and text in a separator. |
| [A11yIcon](../rhodist-pilot-spark-web/spark-a11yicon.md) | spark | React | 57.5 | Both are regions. Both can appear only sometimes, and have text that can show content. | Only this one can appear elsewhere on the page, and has a list that can take focus and show content. Only A11yIcon has an icon in a region, text in a region and a region. |
