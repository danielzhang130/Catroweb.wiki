field = {title, description, credit}

## GET /translate/project/custom/{field}/{id}

Return current value, or 404 not found

## HEAD /translate/project/custom/{field}/{id}

Same as GET, except only header and status code are returned

## PUT /translate/project/custom/{field}/{id}/{text}

Sets new translation, replaces old value if exists

## DELETE /translate/project/custom/{field}/{id}

Delete translation, noop if not exists