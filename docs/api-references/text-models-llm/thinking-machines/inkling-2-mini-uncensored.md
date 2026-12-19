---
noIndex: true
hidden: true
description: "Model id: aimlapi/inkling-2-mini-uncensored. Inkling 2 Mini is Thinking Machines' 26.4B-parameter mixture-of-experts model with 3.4B active and a looped core. This build is AtomicChat's Apache-2.0 fine-tune with the refusal behavior removed…"
---

# Inkling 2 Mini Uncensored

{% columns %}
{% column width="66.66666666666666%" %}
{% hint style="info" %}
This documentation is valid for the following list of our models:

* `aimlapi/inkling-2-mini-uncensored`
{% endhint %}
{% endcolumn %}

{% column width="33.33333333333334%" %}
<a href="https://aimlapi.com/app/aimlapi/inkling-2-mini-uncensored" class="button primary">Try in Playground</a>
{% endcolumn %}
{% endcolumns %}

## Model Overview

Inkling 2 Mini is Thinking Machines' 26.4B-parameter mixture-of-experts model with 3.4B active and a looped core. This build is AtomicChat's Apache-2.0 fine-tune with the refusal behavior removed, served by us on our own GPUs at Q4_K (KLD 0.0117 against the BF16 original). The server holds 262,144 tokens in total, served as two slots of 131,072, so two long requests run at once. It suits fiction, red teaming and other work where a refusal is the failure. Output is not moderated, so the caller keeps the only review.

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

{% openapi-operation spec="inkling-2-mini-uncensored" path="/v1/chat/completions" method="post" %}
[OpenAPI inkling-2-mini-uncensored](https://raw.githubusercontent.com/aimlapi/api-docs/refs/heads/main/docs/api-references/text-models-llm/thinking-machines/inkling-2-mini-uncensored.json)
{% endopenapi-operation %}

{% openapi-operation spec="inkling-2-mini-uncensored-RESPONSES" path="/v1/responses" method="post" %}
[OpenAPI inkling-2-mini-uncensored-RESPONSES](https://raw.githubusercontent.com/aimlapi/api-docs/refs/heads/main/docs/api-references/text-models-llm/thinking-machines/inkling-2-mini-uncensored-RESPONSES.json)
{% endopenapi-operation %}

{% openapi-operation spec="inkling-2-mini-uncensored-MESSAGES" path="/v1/messages" method="post" %}
[OpenAPI inkling-2-mini-uncensored-MESSAGES](https://raw.githubusercontent.com/aimlapi/api-docs/refs/heads/main/docs/api-references/text-models-llm/thinking-machines/inkling-2-mini-uncensored-MESSAGES.json)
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
    json={'model': 'aimlapi/inkling-2-mini-uncensored', 'messages': [{'role': 'user', 'content': 'Hello'}]},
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
  "model": "aimlapi/inkling-2-mini-uncensored",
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
  "model": "aimlapi/inkling-2-mini-uncensored",
  "usage": {
    "prompt_tokens": 137,
    "completion_tokens": 914,
    "total_tokens": 1051,
    "completion_tokens_details": null,
    "prompt_tokens_details": null
  },
  "meta": {
    "usage": {
      "credits_used": 120000,
      "usd_spent": 0.06
    }
  }
}
```
{% endcode %}

</details>
