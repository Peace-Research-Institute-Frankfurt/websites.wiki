You can embed a variety of interactive components in your markdown content to make things more interesting. Note that not all components are available on all products.

| Component     | eLearning | New Work |
| ------------- | --------- | -------- |
| Lecture Video | [x]       | [ ]      |
| Details       | [x]       |
| Flip Cards    | [x]       |
| Figure        | [x]       | [x]      |
| [Related](#related)       | [x]       | [x]      |

## Lecture Video

TBD

### Parameters

- `summary` (Required). Text to show when the section is collapsed.
- `open` (Optional). If this prop is set, the details block will be expanded by default.

## Flip Cards

Display a set of flippable cards containing arbitrary Markdown content.

```jsx
<FlipCards>
  <Card front="This the front of the card.">This is the back of the card.</Card>
  <Card front="This is another card">... and here's the back of that one.</Card>
</FlipCards>
```

#### Parameters

- `front` (Required). Text to show on the front of the card. Shouldn't be longer than ~25 words to avoid overflow.

## Figure

Display an image.

```jsx
<Figure
  size="large"
  src="ban-is-coming.jpg"
  caption="Campaigners dressed as nuclear bombs express confidence that a treaty banning nuclear weapons is on its way."
  credit="International Campaign to Abolish Nuclear Weapons / Tim Wright"
  license="cc-by-2"
  alt=""
></Figure>
```

### Parameters

- `size` **(Required):** How big should the image appear in the layout? Possible values are `tiny`, `medium`, `large`, and `huge`.
- `src` **(Required)**: The name of an image in the learning unit’s `assets` folder
- `alt` **(Required)**: Short, visual description of the image. If you're new to writing alt text, [this article](https://www.maxkohler.com/posts/everything-i-know-about-alt-text/) is a good reference.
- `caption` (Optional)
- `credit` (Optional)
- `license` (Optional): Must be a `license_id` defined in `/content/data/licenses.json`

## Term

Show an inline definition of a pre-defined term. To change the definition or to add a new term, edit `/content/data/terms.json`.

```md
This is achieved through a broad spectrum of unilateral, bilateral, and multilateral measures and agreements such as the <Term t="BWC">Biological Weapons Convention</Term>, which is designed to eliminate biological weapons.
```

### Parameters

- `t` **(Required):** Term to be defined. Must be a `term_id` defined in `/content/data/terms.json`

## Quote

Display a quotation.

```md
<Quote type="document" fullDocument="https://en.wikisource.org/wiki/The_Chance_for_Peace" cite='Dwight D. Eisenhower, "Chance for Peace", speech to American Society of Newspaper Editors.'>
    
[...] **Every gun that is made, every warship launched, every rocket fired signifies, in the final sense, a theft from those who hunger and are not fed, those who are cold and are not clothed.**

This world in arms is not spending money alone. **It is spending the sweat of its laborers, the genius of its scientists, the hopes of its children.**

</Quote>
```

### Parameters

- `type` (Optional)**.** Possible values are `document` and `default`.
- `audio` (Optional): Must be a valid `.mp3` file.
- `fullDocument` (Optional)
- `cite` (Optional)

## Timeline/Event

Display a simple timeline of chronological events. Each event is represented by an `<Event>`-element containing arbitrary Markdown content.

```jsx
<Timeline>
  <Event date="1675" title="Strasbourg Agreement">
    Signed between France and the Holy Roman Empire following the Siege of Groningen (1672), this treaty was the first international agreement banning the use of chemical weapons, specifically poisoned bullets.
  </Event>
  <Event date="1863" title="Lieber Code">
    The Lieber Code (named after its author, the legal scholar Franz Lieber) was a set of instructions issued by Abraham Lincoln to Union soldiers in the American Civil War. Among other provisions, it prohibited the use of poison on the battlefield:
  </Event>
</Timeline>
```

### Event Parameters

- `date` (Optional): When did the event take place? Currently, this is just String that’s not processed in any special way, but that might change in the future.
- `title` (Optional): Title for the event.
- `collapsed` (Optional): Minimize the event description by default. Default: `false`.

## Details

Display a collapsible section of arbitrary markdown content.

```md
<Details summary="Biological weapons and materials" open>

- 1925 Protocol for the Prohibition of Asphyxiating, Poisonous or Other Gases, and of Bacteriological Methods of Warfare
- 1972 Convention on the prohibition of the development, production and stockpiling of bacteriological (biological) and toxin weapons and on their destruction (BWC)

</Details>
```

### Parameters

- `summary` **(Required)**: Text to appear when the section is collapsed
- `open` (Optional). If this prop is set, the details block will be expanded by default.

Wrap multiple `<Details>` components in a `<DetailsGroup>` component to display them as a coherent unit:

```md
<DetailsGroup>
  <Details summary="...">...</Details>
  <Details summary="...">...</Details>
</DetailsGroup>
```

## Tabs

Display an interactive tabs component.

```md
<Tabs>
  <Tab title="Biological weapons and materials">Tab content A</Tab>
  <Tab title="Chemical weapons and materials">Tab B</Tab>
  <Tab title="Nuclear and other radioactive material">Tab C</Tab>
</Tabs>
```

### Parameters

- `title` **(Required)**: Text to appear on the tab controller

## Quiz

Display an interactive quiz.

```jsx
<Quiz>
  <Question type="MultipleChoice" question="What is the goal of arms control?" hint="Select all that apply.">
    <Choice correct="true" value="World peace" />
    <Choice value="Protection of civilians" />
    <Choice correct="true" value="Limiting the number of weapons" />
    <Choice value="Eliminating all weapons" />
  </Question>
  <Question type="Radio" question="Which instrument is considered the first attempt at arms control in modern history?">
    <RadioChoice correct="true" value="The Strasbourg Agreement" />
    <RadioChoice value="The Geneva Protocol" />
    <RadioChoice correct="true" value="The Lieber Code" />
    <RadioChoice value="The Hague Conference" />
  </Question>
</Quiz>
```

### Question Parameters

- `type` **(Required):** Possible values are `MultipleChoice` and `Radio`. More might be added in the future.
- `question` **(Required):** Text of the question to be displayed. Should end with a question mark.
- `hint` (Optional)

## Related

Display a link to a related learning unit or chapter.

```jsx
<Related unit="lu-02" chapter="2" />
```

### Parameters

- `unit` **(Required)**: Relative directory of the related learning unit.
- `chapter` (Optional): Index of the related chapter.

To link to a unit as a whole, omit the `chapter` parameter.