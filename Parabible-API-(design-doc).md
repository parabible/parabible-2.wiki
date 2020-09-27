# Disclaimer

This is a WIP draft, I am hoping that this will become meaningful as time goes on and I see the way things ought to be implemented.

# Resources

The idea is to follow RESTful principles so that the API is sensible and easy to reason about. With that in mind, I think this document should begin with the resources that can be queried.

| Resource | Content |
| --- | --- |
| `word` | The data that drives <https://parabible.com> is morphologically tagged Greek and Hebrew words. |
| `text` | Text is versioned and aligned to parallels. Where it contains strings of words, it includes word IDs. It should be treated as sanitized HTML (even text without word IDs can have italics etc.). It will not include verse numbers. It may include **Expansion Symbols\***. |
| `verse` | Because nodes use arbitrary integer IDs (and are collections of word IDs), verses are familiar units that have more meaningful names. |
| `query` | Search queries are sufficiently complex that we need to consider them a type of resource. |

Obviously, apart from `Read`, the usual CRUD operations don't make sense with most of these resources because they're static. So we'll move quickly over the first three and spend a bit more time on queries.

## Words

### `/word`

If there is no id set, the API will return an error (TODO: really?):

```json
{
    "error": "001",
    "message": "Resource id not set. Expected `/word/:id`"
}
```

### `/word/:id`

This query will return word data in an array of key/value pairs:

```json
{
    "wid": 2002762,
    "result": [
        { "key": "pos",    "value": "verb" },
        { "key": "lexeme", "value": "οἶδα" },
        { "key": "gloss",  "value": "I know, remember" },
        { "key": "person", "value": "3" },
        { "key": "tense",  "value": "perf" },
        { "key": "voice",  "value": "act" },
        { "key": "mood",   "value": "ind" },
        { "key": "number", "value": "sg" }
    ]
}
```

## Texts

### `/text`

For an unset id, see `/word` above...

### `/text/:id?versions=v1,v2,v3`

The `id` of a text node is a reference to a parallel node. That is, the primary key is an `id`-`version` composite and to request multiple versions of the same verse an id and each `version` requested is required. Parallel data is limited in some respects which sometimes makes verse to verse equivalencies suboptimal. But it's also good enough that we're using it for the foreseeable future (until I have even more time to do some awesome analysis and generate better parallelisation) so: **a text node always contains a single full verse**. As above, then, it should be treated as sanitized HTML (even text without word IDs can have italics etc.).

Note: IDs are not necessarily ordered and so to request the next verse, you cannot simply increment them. That is why the next and previous IDs are supplied.

If there is no `version` set, the API will return an error (TODO: really? this seems like something that could have a sensible default):

```json
{
    "error": "002",
    "message": "Text versions not set for {id}. Expected `/text/:id?versions=v1,v2,v3`"
}
```

Assuming `versions` is set, however (`versions=sblgnt,net`):

```json
{
    "text_id": 104582,
    "versions": ["sblgnt", "net"],
    "result": [{
        "version": "sblgnt",
        "verse_id": 39002001,
        "text": "<word id=123>Greek</word> <word id=124>words</word> <word id=125>everywhere</word>."
    }, {
        "version": "net",
        "verse_id": 39002001,
        "text": "The NET is just a bunch of strings with <i>occassional</i> formatting."
    }],
    "previous_id": 104581,
    "next_id": 104583
}
```

## Verses

### `/verse`

For an unset id, see `/word` above...

### `/verse/:reference_string?versions=v1,v2,v3`

Instead of requesting a parallel text node, a verse can be requested by using a reference string. Reference strings will be best-guess parsed (like "1 Joh 3", "ezek 20", "ex23.12", etc.).

 - If the verse number/range is omitted, the default is the whole chapter.
 - If the chapter number is omitted, the default is 1.

Note that because verse references can differ depending on the version, it's important to include the `versions` variable. The first version listed will be treated as the primary text (even if, for example, the versification is non-standard). If a verse is not present in the primary version, it will be omitted from the result set (e.g., if a full chapter is requested). If the `versions` variable is omitted, TODO?


## Queries

Considering queries as resources is one of the most significant divergences from parabible-1. It's also not definite and probably the key element that I'm interested in thinking through in this draft.

Here are the problems we're trying to solve:

 - Queries are not well captured by RESTful urls: one would expect them to be GET requests but they require so much detail that the parameter would be `?q=json_garbage`. JSON garbage is bad.
 - Queries are also not shareable as a result of the fact that we use POST to send them (we use POST to avoid the JSON garbage).

The idea to RESTify the queries is to use CRUD operations to read and create them. They would be deleted after a fixed period (e.g. 24 hours) in order to avoid running the risk of being spammed. I would consider lengthening that for a small subscription fee (perhaps - this may have commercial/non-commercial implications which has significance given the data).

### `/query`

For an unset id, see /word above...

### `/query/new`

Creates a new query, expects a payload with the necessary parameters to run the query ... TODO:

| incomplete | incomplete |
| --- | --- |
| | |

### `/query/:id`



# \* Expansion Symbols

Expansion symbols may be numbered footnotes or they may be other symbols (asterisk, dagger, etc.) that provide access to additional content that has specific to a location within a particular version of the text. Examples of these are NET Notes and critical apparatus (e.g. in the SBL GNT). Expansion symbols have the following format:

```html
<symbol id=4029482 type="note" word_ids[]="123,124,125">*</symbol>
```

TODO: Think about the properties here. I like `type` because it could indicate how to handle it in the client (note|popup) but it might be unnecessary. I like `word_ids` because it allows me to associate a text-critical note with a series of actual words in the text (but maybe it should be something else that is more dom-id related so that I'm not dependent on these having word ids [like in the NET]). `id` is necessary so that we can look up the content on the backend. I like html-ifying it so that we can optionally hide them. But we need another endpoint to look up the content for these... `/note/:id`?

TODO: "Expansion Symbol" is a dumb name. It could be a footnote in the ESV. It could be a text-critical symbol in the SBLGNT. It could be an extensive note from the NET. (expansion|information|extra-content|more|note)-(symbol|indicator|marker)...

---
# END
---

```js
/*
# DELETE (IGNORE BELOW - IT WAS ONCE AN IDEA BUT I'M ABANDONING IT)

Nodes were going to be considered resources:

| Resource | Content |
| --- | --- |
| `node` |The aforementioned words are grouped into nodes which could be phrases, clauses, sentences, or verses. |

### `/node/:id`

Because nodes are tied to versions, we don't need to know any more information about which version (translation) to return. The key with nodes is that they are essentially just a collection of word ids. Critically, though, they fall within verses (sometimes more than one). For this reason, node requests return a series of properties:

| key | value |
|---|---|
|`word_ids`| An array of word ids that make up the node. |
|`verse_ids`| An array of verse references in integer form that can be easily converted to human readable references. This is an array because sometimes nodes can span multiple verses (sentences nodes). |
|`verses`| An array of verse objects from the correct `version` set. |


` ` `json
{
    "nid": 104582,
    "result": {
        "word_ids": [1005765, 1005766, 1005767, 1005768, 1005769, 1005770, 1005771, 1005772, 1005773],
        "verse_ids": [39002001],
        "verses": [{
            "verse_id": 39002001,
            "version": "rahlfsa"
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
        }]
    }
}
` ` `
*/
```