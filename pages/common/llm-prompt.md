# llm-prompt

> Execute a prompt using LLM.
> More information: <https://llm.datasette.io/en/stable/usage.html#executing-a-prompt>.

- Run a prompt:

`llm prompt "{{Ten fun names for a pet pelican}}"`

- Run a prompt using a specific model:

`llm prompt "{{What is the capital of France?}}" {{[-m|--model]}} {{gpt-4o}}`

- Run a prompt with a system prompt:

`llm prompt "{{Explain this code}}" {{[-s|--system]}} "{{You are an expert Python reviewer}}"`

- Run a prompt against `stdin`:

`cat {{path/to/file.py}} | llm prompt "{{Explain this code}}"`

- Disable streaming and print the response when it is complete:

`llm prompt "{{Ten names for cheesecakes}}" --no-stream`
