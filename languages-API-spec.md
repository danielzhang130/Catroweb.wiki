- Endpoint: `/languages`
- Method: `GET`
- Cache: 1 day?

## Response:

array of object below:

```
{
    language_code: 'en' or 'en-US', // 2 or 5 character code
    display_text: 'English' or 'English (United States)' // language name in the user's display language
} 
```