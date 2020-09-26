# Disclaimer

This is a WIP draft, I am hoping that this will become meaningful as time goes on and I see the way things ought to be implemented.

# Resources

The idea is to follow RESTful principles so that the API is sensible and easy to reason about. With that in mind, I think this document should begin with the resources that can be queried.

| Resource | Content |
| --- | --- |
| `word` |The data that drives <https://parabible.com> is morphologically tagged Greek and Hebrew words. |
| `node` |The aforementioned words are grouped into nodes which could be phrases, clauses, sentences, or verses. |
| `verse` |Because nodes use arbitrary integer IDs (and are collections of word IDs), verses are familiar units that have more meaningful names. |
| `query` | Search queries are sufficiently complex that we need to consider them a type of resource. |

Obviously, apart from `Read`, the usual CRUD operations don't make sense with most of these resources because they're static. So we'll move quickly over the first three and spend a bit more time on queries.

## /word

### `/word`

I'm not sure what this should return. Probably something like this:

```
{
    "error": "001",
    "message": "Resource id not set. Expected `/word/:id`"
}
```

### `/word/:id`

This query will return word data like:

```json
{
    "wid": 2002762,
    "word": {
        "pos": "verb",
        "lexeme": "οἶδα",
        "gloss": "I know, remember",
        "person": "3",
        "tense": "perf",
        "voice": "act",
        "mood": "ind",
        "number": "sg"
    }
}
```

## /node

For an unset id, see /word above.

### `/node/:id`

Because nodes are tied to versions, we don't need to know any more information about which version (translation) to return.

```json
{
    "nid": 1045352,
    "node": [1005765, 1005766, 1005767, 1005768, 1005769, 1005770, 1005771, 1005772, 1005773],
    "verse": [{
            "wid": 1005765,
            "text": "καὶ",
            "trailer": " "
        },
        {
            "wid": 1005766,
            "text": "νῦν",
            "trailer": " "
        },
        {
            "wid": 1005767,
            "text": "ἡ",
            "trailer": " "
        },
        {
            "wid": 1005768,
            "text": "ἐντολὴ",
            "trailer": " "
        },
        {
            "wid": 1005769,
            "text": "αὕτη",
            "trailer": " "
        },
        {
            "wid": 1005770,
            "text": "πρὸς",
            "trailer": " "
        },
        {
            "wid": 1005771,
            "text": "ὑμᾶς",
            "trailer": " "
        },
        {
            "wid": 1005772,
            "text": "οἱ",
            "trailer": " "
        },
        {
            "wid": 1005773,
            "text": "ἱερεῖς",
            "trailer": " "
        }
    ]
}
```

## /verse


