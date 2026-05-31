# twurl-alias

> Create aliases for Twitter API paths in twurl.
> More information: <https://github.com/twitter/twurl#creating-aliases>.

- Create an alias for an API path:

`twurl alias {{alias_name}} {{api_path}}`

- Create an alias for the home timeline endpoint:

`twurl alias {{home}} {{/1.1/statuses/home_timeline.json}}`

- Use an alias:

`twurl {{home}}`

- Create an alias for the status update endpoint:

`twurl alias {{tweet}} {{/1.1/statuses/update.json}}`

- Use an alias with request data:

`twurl {{tweet}} {{[-d|--data]}} "{{status=Hello}}"`
