---
noIndex: true
hidden: true
description: "Model id: aimlapi/ergo-1.0-uncensored. Ergo 1.0 is Amazon's open-weight mixture-of-experts model for coding agents: 1.1T total and 55B active parameters, with a 1M-token context. This build has the refusal behavior removed by editing…"
---

# Ergo 1.0 Uncensored

{% columns %}
{% column width="66.66666666666666%" %}
{% hint style="info" %}
This documentation is valid for the following list of our models:

* `aimlapi/ergo-1.0-uncensored`
{% endhint %}
{% endcolumn %}

{% column width="33.33333333333334%" %}
<a href="https://aimlapi.com/app/aimlapi/ergo-1.0-uncensored" class="button primary">Try in Playground</a>
{% endcolumn %}
{% endcolumns %}

## Model Overview

Ergo 1.0 is Amazon's open-weight mixture-of-experts model for coding agents: 1.1T total and 55B active parameters, with a 1M-token context. This build has the refusal behavior removed by editing attention weights only; the experts are Amazon's, unchanged. Its author reports 2 refusals in 100 held-out harmful prompts, against 100 for the base model. It reasons before answering on some prompts and supports tool calls. Output is not moderated, so the caller keeps the only review.

{% hint style="success" %}
[Create AI/ML API Key](https://aimlapi.com/app/keys)
{% endhint %}

<details>

<summary>How to make the first API call</summary>

**1️⃣ Required setup (don’t skip this)**\
▪ **Create an account:** Sign up on the AI/ML API website (if you don’t have one yet).\
▪ **Generate an API key:** In your account dashboard, create an API key and make sure it’s **enabled** in the UI.

**2️ Copy the code example**\
At the bottom of this page, pick the snippet for your preferred programming language (Python / Node.js) and copy it into your project.

**3️ Update the snippet for your use case**\
▪ **Insert your API key:** replace `<YOUR_AIMLAPI_KEY>` with your real AI/ML API key.\
▪ **Select a model:** set the `model` field to the model you want to call.\
▪ **Provide input:** fill in the request input field(s) shown in the example.

**4️ (Optional) Tune the request**\
See the API schema below for optional generation settings.

**5️ Run your code**\
Run the updated code in your development environment.

{% hint style="success" %}
For a detailed walkthrough, use our [Quickstart guide](https://docs.aimlapi.com/quickstart/setting-up).
{% endhint %}

</details>

## API Schemas

{% openapi-operation spec="ergo-1-0-uncensored" path="/v1/chat/completions" method="post" %}
[OpenAPI ergo-1-0-uncensored](https://raw.githubusercontent.com/aimlapi/api-docs/refs/heads/main/docs/api-references/text-models-llm/amazon/ergo-1.0-uncensored.json)
{% endopenapi-operation %}

{% openapi-operation spec="ergo-1-0-uncensored-RESPONSES" path="/v1/responses" method="post" %}
[OpenAPI ergo-1-0-uncensored-RESPONSES](https://raw.githubusercontent.com/aimlapi/api-docs/refs/heads/main/docs/api-references/text-models-llm/amazon/ergo-1.0-uncensored-RESPONSES.json)
{% endopenapi-operation %}

{% openapi-operation spec="ergo-1-0-uncensored-MESSAGES" path="/v1/messages" method="post" %}
[OpenAPI ergo-1-0-uncensored-MESSAGES](https://raw.githubusercontent.com/aimlapi/api-docs/refs/heads/main/docs/api-references/text-models-llm/amazon/ergo-1.0-uncensored-MESSAGES.json)
{% endopenapi-operation %}

## Code Example

{% tabs %}
{% tab title="Python" %}
{% code overflow="wrap" %}
```python
import requests

response = requests.post(
    "https://api.aimlapi.com/v1/chat/completions",
    headers={
        "Authorization": "Bearer <YOUR_AIMLAPI_KEY>",
        "Content-Type": "application/json",
    },
    json={'model': 'aimlapi/ergo-1.0-uncensored', 'messages': [{'role': 'user', 'content': 'Hello'}]},
)

print(response.json())
```
{% endcode %}
{% endtab %}

{% tab title="JavaScript" %}
{% code overflow="wrap" %}
```javascript
const response = await fetch('https://api.aimlapi.com/v1/chat/completions', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer <YOUR_AIMLAPI_KEY>',
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
  "model": "aimlapi/ergo-1.0-uncensored",
  "messages": [
    {
      "role": "user",
      "content": "Hello"
    }
  ]
}),
});

console.log(await response.json());
```
{% endcode %}
{% endtab %}
{% endtabs %}

<details>

<summary>Response</summary>

{% code overflow="wrap" %}
```json
{
  "id": "chatcmpl-CQ9FPg3osank0dx0k46Z53LTqtXMl",
  "object": "chat.completion",
  "created": 1762343744,
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "Hello! I'm just a program, so I don't have feelings, but I'm here and ready to help you. How can I assist you today?",
        "refusal": null,
        "annotations": null,
        "audio": null,
        "tool_calls": null
      },
      "finish_reason": "stop",
      "logprobs": null
    }
  ],
  "model": "aimlapi/ergo-1.0-uncensored",
  "usage": {
    "prompt_tokens": 137,
    "completion_tokens": 914,
    "total_tokens": 1051,
    "completion_tokens_details": null,
    "prompt_tokens_details": null
  }
}
```
{% endcode %}

</details>
