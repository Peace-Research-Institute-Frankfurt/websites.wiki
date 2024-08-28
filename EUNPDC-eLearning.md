## Terms

All terms used for inline definitions live in the [`content/data/terms.json`](https://github.com/Peace-Research-Institute-Frankfurt/websites/blob/main/e-learning/content/data/terms.json) file. Each term has three fields: `term_id`, `title` and `description`:

```json
  {
    "term_id": "cw",
    "title": "Chemical Weapon (CW)",
    "description": "The toxic agent, the delivery system and specially designed equipment to enable the delivery of the toxic agent. The term applies to each category individually or together, according to the Chemical Weapons Convention."
  }
```

Once a term is added to `terms.json`, you can include it in any learning unit chapter usign the `<Term/>` component and its `term_id`, like this:

```mdx
Chemical Warfare is the intentional application of <Term t="cw">Chemical Weapons</Term> for hostile purposes.
```
