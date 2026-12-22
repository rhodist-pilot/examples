---
name: DatePicker
repository: rhodist-pilot/known-components
source: scoring-date-picker/src/DatePicker/DatePicker.tsx
framework: React
written or installed: written
owner: none
score: 94.6
findings:
  - few hardcoded values
  - few inputs
  - form field name
  - input defaults
  - null tolerance
  - semantic elements
  - simple functions
  - spacing tokens
  - text overflow handling
  - theme compatibility
  - translatable text
very similar components: none
component version: 1.2.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# DatePicker

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DatePicker
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["DatePicker"]{0.8468, 0.9532, 0.9381, 1.0000, 1.0000, 1.0000, 0.9125, 1.0000, 0.7906, 0.9556, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** Wrap the 6 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._
- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 17. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `DatePicker.tsx:131`: Calling setState synchronously within an effect can trigger cascading renders
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Design Token Compliance

- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Hardcoded values.** Reduce the total hardcoded style values (2 found). Each one is a value that cannot respond to a token change. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title DatePicker
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DatePicker: [0.93, 0.50] radius: 8, color: #1a7f37
    Dialog: [0.18, 0.28]
    NDialogEnvironment: [0.18, 0.03]
    NDialogProvider: [0.18, 0.03]
    BodyWrapper: [0.18, 0.05]
    Modal: [0.18, 0.03]
    NModalEnvironment: [0.18, 0.03]
    NModalProvider: [0.18, 0.03]
    WaLightbox: [0.17, 0.13]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Dialog](../rhodist-pilot-acme-design-system/acme-react-dialog.md) | @acme/react | React | 81.1 | Both have a dialog that can respond to keys and carry a label, have a heading that can show content, and have text that can be hidden. | This one is a date field and Dialog is a dialog. Only this one has a date field that can change a value, carry a description and work in a form. Only Dialog has a button that can show that it is busy, and has text in a button and room for content in text. |
| [NDialogEnvironment](../rhodist-pilot-naive-ui/naive-ui-ndialogenvironment.md) | naive-ui | Vue | 59.6 | Both can work in a form, have a dialog that can show content, have a heading that can show content, and have text that can be hidden. | This one is a date field and NDialogEnvironment is a dialog. Only this one has a date field that can change a value and carry a description, and has a grid cell that can respond to keys. Only NDialogEnvironment has a button that can react to focus and respond to keys, and has text that can be disabled. |
| [NDialogProvider](../rhodist-pilot-naive-ui/naive-ui-ndialogprovider.md) | naive-ui | Vue | 63.9 | Both can work in a form, have a dialog that can show content, have a heading that can show content, and have text that can be hidden. | This one is a date field and NDialogProvider is a dialog. Only this one has a date field that can change a value and carry a description, and has a grid cell that can respond to keys. Only NDialogProvider has a button that can react to focus and respond to keys, and has text that can be disabled. |
| [BodyWrapper](../rhodist-pilot-naive-ui/naive-ui-bodywrapper.md) | naive-ui | Vue | 67.5 | Both can work in a form, have a dialog that can show content, have a heading that can show content, and have text that can be hidden. | Only this one has a date field that can change a value and carry a description, and has a grid cell that can respond to keys. Only BodyWrapper has a button that can react to focus and respond to keys, and has text that can be disabled. Not found in BodyWrapper: what it is for. |
| [Modal](../rhodist-pilot-naive-ui/naive-ui-modal.md) | naive-ui | Vue | 64.4 | Both can work in a form, have a dialog that can show content, have a heading that can show content, and have text that can be hidden. | Only this one has a date field that can change a value and carry a description, and has a grid cell that can respond to keys. Only Modal has a button that can react to focus and respond to keys, and has text that can be disabled. Not found in Modal: what it is for. |
| [NModalEnvironment](../rhodist-pilot-naive-ui/naive-ui-nmodalenvironment.md) | naive-ui | Vue | 62.2 | Both can work in a form, have a dialog that can show content, have a heading that can show content, and have text that can be hidden. | Only this one has a date field that can change a value and carry a description, and has a grid cell that can respond to keys. Only NModalEnvironment has a button that can react to focus and respond to keys, and has text that can be disabled. Not found in NModalEnvironment: what it is for. |
| [NModalProvider](../rhodist-pilot-naive-ui/naive-ui-nmodalprovider.md) | naive-ui | Vue | 57.2 | Both can work in a form, have a dialog that can show content, have a heading that can show content, and have text that can be hidden. | Only this one has a date field that can change a value and carry a description, and has a grid cell that can respond to keys. Only NModalProvider has a button that can react to focus and respond to keys, and has text that can be disabled. Not found in NModalProvider: what it is for. |
| [WaLightbox](../rhodist-pilot-webawesome/awesome-me-webawesome-walightbox.md) | @awesome.me/webawesome | Lit | 72.3 | Both can control another part, and have a dialog that can respond to keys, take focus and carry a label. | This one is a date field and WaLightbox is a dialog. Only this one has a date field that can change a value, carry a description and work in a form. Only WaLightbox has a tab list that can be hidden, has a tab that can carry a label, and has a dialog that can be pressed. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
