- Endpoint: 
   - Project `/translateProject`

   - Comment `/translateComment`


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


- Edge cases and errors
  - Server returned errors

    All server returned unexpected response should result in redirect to translate.google.com
  - Server internal errors
      - Current API unavailable, returns error or quota exceeded

        Try next API if possible, or return error
      - Invalid query parameters, ie, invalid id, invalid language

        Return error
  - UI for choosing source and target languages

    Source and target cannot be the same