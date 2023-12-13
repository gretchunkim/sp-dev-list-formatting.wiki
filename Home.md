
1. Title + URL = Hyperlink 

{
  "$schema": "https://developer.microsoft.com/json-schemas/sp/v2/row-formatting.schema.json",
  "elmType": "div",
  "attributes": {
    "class": "sp-field-dataLink"
  },
  "children": [
    {
      "elmType": "a",
      "txtContent": "@currentField",
      "attributes": {
        "target": "_blank",
        "href": "[$URL]"
      }
    }
  ]
} 