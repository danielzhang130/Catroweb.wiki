field = {name, description, credit}

## GET /translate/custom/project/{id}?field={field}&language={lang}

Return current value, or 404 not found

## HEAD /translate/custom/project/{id}?field={field}&language={lang}

Same as GET, except only header and status code are returned

## PUT /translate/custom/project/{id}?field={field}&text={text}&language={lang}

Sets new translation, replaces old value if exists

## DELETE /translate/custom/project/{id}?language={lang}

Delete translation, noop if not exists

## GET /translate/custom/project/list/{id}

List in json array language codes with translation defined