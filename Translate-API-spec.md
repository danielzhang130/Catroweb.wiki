- Endpoint: TBD

- Method: GET

- Request:

    - Parameters
         - Project or comment ID
         - Target language
         - Optional source language for manual selection

- Response:
 
JSON

```
{
  id: 123,
  source_language: "en_US",
  target_language: "en_GB",
  translation: "text",
  provider: "itranslate"
}
```

