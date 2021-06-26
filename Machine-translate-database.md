## Schema: project_machine_translation

project_id, source_language, target_language, count, last_updated

- can be extended with cached translated text
- can infer source language
- last_updated can be used to purge old entries

## Schema: comment_machine_translation

source_language, target_language, count, last_updated