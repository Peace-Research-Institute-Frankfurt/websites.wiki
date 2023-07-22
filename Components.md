You can embed a variety of interactive components in your markdown content to make things more interesting. Note that not all components are available on all products.

| Component                       | eLearning | New Work | PRIF Review | CNTR Monitor |
| ------------------------------- | --------- | -------- | ------------|------------- |
| [Lecture Video](#lecture-video) | Yes       | No       | n/a         |n/a           |
| [Details](#details)             | Yes       | No       | n/a         |n/a           |
| [Flip Cards]()                  | Yes       | No       | n/a         |n/a           |
| [Term](#term)                   | Yes       | No       | n/a         |n/a           |
| [Figure](#figure)               | Yes       | Yes      | n/a         |n/a           |
| [Related](#related)             | Yes       | No       | n/a         |n/a           |
| [Treaty](#treaty)               | Yes       | No       | n/a         |n/a           |
| [Resolution](#resolution)       | Yes       | No       | n/a         |n/a           |
| [Institution](#institution)     | Yes       | No       | n/a         |n/a           |

## General Markdown Content

Our system supports [basic Markdown syntax](https://www.markdownguide.org/cheat-sheet/), plus tables and footnotes. For images and quotes use the [Figure](#figure) and [Quote](#quote) components instead of the built-in Markdown syntax.

## Lecture Video

```jsx
<LectureVideo smil="lu19/lu19_vl4-2.smil" poster="https://nonproliferation-elearning.eu/learningunits/cyber/vid/lu19_vl4-2.jpg" subtitles="https://nonproliferation-elearning.eu/learningunits/cyber/vid/lu19_vl4-2.vtt" provider="video-stream">
  This is the video's transcript. It can contain **bold**, _italics_, [links](#1), and most of the components listed below.
</LectureVideo>
```

### Props

- `smil` **(Required)** - Path to a `smil` file on our existing server
- `subtitles` **(Required)** - Path to a `.vtt` file containing subtitles for the video
- `provider` **(Required)** - Defaults to `video-stream`.
- `poster` - URL to a background image for the video

## Flip Cards

Display a set of flippable cards containing arbitrary Markdown content.

```jsx
<FlipCards>
  <Card front="This the front of the card.">This is the back of the card.</Card>
  <Card front="This is another card">... and here's the back of that one.</Card>
</FlipCards>
```

#### Props

- `front` **(Required)**: Text to show on the front of the card. Shouldn't be longer than ~25 words to avoid overflow.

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

### Props

- `size` **(Required):** How big should the image appear in the layout? Possible values are `tiny`, `medium`, `large`, `huge`, `leftMargin`, and `rightMargin`.
- `src` **(Required)**: The name of an image in the learning unit’s `assets` folder
- `alt` **(Required)**: Short, visual description of the image. If you're new to writing alt text, [this article](https://www.maxkohler.com/posts/everything-i-know-about-alt-text/) is a good reference.
- `caption`: Optional image caption
- `credit`: Optional image credit
- `license`: Must be a `license_id` defined in `/content/data/licenses.json`

## Embed

Display external content in an `<iframe/>`.

```jsx
<Embed src="/treaty/index.html" size="large" />
```

## Term

Show an inline definition of a pre-defined term. To change the definition or to add a new term, edit `/content/data/terms.json`.

```md
Agreements such as the <Term t="BWC">Biological Weapons Convention</Term> are designed to eliminate biological weapons.
```

### Props

- `t` **(Required):** Term to be defined. Must be a `term_id` defined in `/content/data/terms.json`

## Quote

Display a quotation.

```jsx
<Quote type="document" fullDocument="https://en.wikisource.org/wiki/The_Chance_for_Peace" cite='Dwight D. Eisenhower, "Chance for Peace", speech to American Society of Newspaper Editors.'>
  [...] Every gun that is made, every warship launched, every rocket fired signifies, in the final sense, a theft from those who hunger and are not fed, those who are cold and are not clothed. This world in arms is not spending money alone.
</Quote>
```

### Props

- `type`: Possible values are `document` and `default`. Defaults to `default`.
- `audio` (Optional): Path to a valid `.mp3` file in the unit's `/asstes` folder
- `fullDocument` (Optional): URL to the quote's source document.
- `cite` (Optional)

## Timeline/Event

Display a simple timeline of chronological events. Each event is represented by an `<Event>`-element containing arbitrary Markdown content.

```jsx
<Timeline>
  <Event date="1675" title="Strasbourg Agreement">
    Signed between France and the Holy Roman Empire following the Siege of Groningen (1672), this treaty was the first international agreement banning the use of chemical weapons, specifically poisoned bullets.
  </Event>
  <Event date="1863" title="Lieber Code">
    The Lieber Code (named after its author, the legal scholar Franz Lieber) was a set of instructions issued by Abraham Lincoln to Union soldiers in the American Civil War.
  </Event>
</Timeline>
```

### Event Props

- `date` (Optional): When did the event take place? Currently, this is just String that’s not processed in any special way, but that might change in the future.
- `title` (Optional): Title for the event.
- `collapsed` (Optional): Minimize the event description on page load. Defaults to `false`.

## Details

Display a collapsible section of arbitrary markdown content.

```jsx
<Details summary="Biological weapons and materials" open>
  - 1925 Protocol for the Prohibition of Asphyxiating, Poisonous or Other Gases, and of Bacteriological Methods of Warfare - 1972 Convention on the prohibition of the development, production and stockpiling of bacteriological (biological) and toxin
  weapons and on their destruction (BWC)
</Details>
```

### Props

- `summary` **(Required)**: Text to show when the section is collapsed
- `open` (Optional). If this attribute is set, the details block will be expanded by default.

Wrap multiple `<Details>` components in a `<DetailsGroup>` component to display them as a coherent unit:

```jsx
<DetailsGroup>
  <Details summary="...">...</Details>
  <Details summary="...">...</Details>
</DetailsGroup>
```

## Tabs

Display an interactive tabs component.

```jsx
<Tabs>
  <Tab title="Biological weapons and materials">Tab content A</Tab>
  <Tab title="Chemical weapons and materials">Tab content B</Tab>
  <Tab title="Nuclear and other radioactive material">Tab content C</Tab>
</Tabs>
```

### Props

- `title` **(Required)**

## Callout

Render arbitrary markdown content in a collapsible box.

```jsx
<Callout title="This is the title">This is the content of the callout. It can contain **bold**, _italics_, and other rich text and components.</Callout>
```

### Props

- `title` (Optional)

## Resolution

Displays reusable information about a UN Resolution. See [Data](Data) for information about data sources.

```jsx
<Resolution name="S/RES/1540" />
```

### Props

- `name` **(Required)**: Name of the resolution to show. Must correspond to an entry in `/content/data/resolutions.json`

## Treaty

Displays reusable information about a treaty or other legal instrument. We currently treat all UN states, Niue, and the Cook Islands as potential members in all treaties. See [Data](Data) for information about data sources.

```jsx
<Treaty name="cwc" />
```

### Props

- `name` **(Required)**: Name of the treaty to show. Must correspond to an entry in `/content/data/treaties.json`

## Institution

Displays reusable information about an institution. See [Data](Data) for information about data sources.

```jsx
<Institution name="opcw" />
```

### Props

- `name` **(Required)**: Name of the institution to show. Must correspond to an entry in `/content/data/institutions.json`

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

### Props

- `type` **(Required):** Possible values are `MultipleChoice` and `Radio`.
- `question` **(Required):** The question text. Should end with a question mark.
- `correct`
- `hint`

## Related

Display a link to a related learning unit or chapter.

```jsx
<Related unit="lu-02" chapter="2" />
```

### Props

- `unit` **(Required)**: Relative directory of the related learning unit.
- `chapter`: Index of the related chapter.

To link to a unit as a whole, omit the `chapter` parameter.
