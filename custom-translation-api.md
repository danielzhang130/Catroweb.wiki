field = {title, description, credit}

## GET /translate/custom/project/{id}?field={field}

Return current value, or 404 not found

## HEAD /translate/custom/project/{id}?field={field}

Same as GET, except only header and status code are returned

## PUT /translate/custom/project/{id}?field={field}&text={text}

Sets new translation, replaces old value if exists

## DELETE /translate/custom/project/{id}?field={field}

Delete translation, noop if not exists