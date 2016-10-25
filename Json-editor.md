### Children working schema

* [jeremydorn.com/json-editor](http://jeremydorn.com/json-editor/?schema=N4IgJATgpgZiBcIDEB6AJrAlgO0wF0wHtsBnFbQjEAGhAxh3yNIVAqvlDwE8AHKBCEIAjAFZQAxnhoheEQvwgEoJViGwBDALYDOIHv0Ek8EHAHMZ9DQFcANtMQgAvrRKYAXrq59d661uEoCEtYG3tBAAZnWgkAC0xbNGhsNQNfDQgIDW4ZGEIILQ0HfQ1hVVp8KC1VPVioDQwIABUq3lsi32BgEihbGAA6TR0nJwACAAounr7+t08RgEoZSFhBVHpGAmIydgERkdpoAEdrTGg0BABtdW0BAF0RoAAA==&value=N4IgdghgtgpiBcIDuMBOLUgDQgM4EsAvOeABhwGMALfAGwBNUYwEBtUSWBPegM1z4De2PERIBmACyUaDJi3jtw0EiEL4A9iILEEARj0y6jZmwC6AXywcV3XqghgKWnDonijc04suXryrkQMNDhXMQRxDxBqY3lzC0sgAAA==&theme=bootstrap2&iconlib=fontawesome4&object_layout=normal&show_errors=interaction)

### Force properties value

```json
"type": {
  "type": "string",
  "enum": [ "gauge" ],
  "options": {
    "hidden": true
  }
},
```

### Additional properties

* [Example](http://jeremydorn.com/json-editor/?schema=N4IgLgngDgpiBcID2AjAVjAxmEAaEUATkrIWAJYwDOCosJANnPKJLAsuljvlAIZgwMQgDsACsVIVqtEADoAVLLbNOGbHgKTh0mixB8A5s1bRV5EUOOEQAX3sPbQAAA==&value=N4IgDgpg9mA2EgFygOIEsB2UmgIYHMFEBWAXwBoQAFTbZEAogRjNNKAA&theme=bootstrap2&iconlib=fontawesome4&object_layout=normal&show_errors=interaction)

* [jdorn/json-editor#214](https://github.com/jdorn/json-editor/issues/214)

```
{
  "type": "object",
  "properties": {
    "people": {
      "type": "object",
      "patternProperties": {
        ".*": {
          "type": "object",
          "properties": {
            "age": {"type": "integer"}
          }
        }
      }
    }
  }
}
```