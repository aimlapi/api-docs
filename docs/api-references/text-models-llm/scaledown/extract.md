---
description: "Model id: scaledown/extract. Extract is a structured-extraction model from ScaleDown: describe the fields you want as a JSON Schema in response_format and it returns every matching span of the text with a confidence score and character offsets, plus the filled object."
---

# Extract

{% columns %}
{% column width="66.66666666666666%" %}
{% hint style="info" %}
This documentation is valid for the following list of our models:

* `scaledown/extract`
{% endhint %}
{% endcolumn %}

{% column width="33.33333333333334%" %}
<a href="https://aimlapi.com/app/scaledown/extract" class="button primary">Try in Playground</a>
{% endcolumn %}
{% endcolumns %}

## Model Overview

Extract is a structured-extraction model from ScaleDown: describe the fields you want as a JSON Schema in response_format and it returns every matching span of the text with a confidence score and character offsets, plus the filled object. For invoices, contracts, tickets and transcripts. It never writes free text; the answer is a JSON string in the message content.

{% hint style="success" %}
[Create AI/ML API Key](https://aimlapi.com/app/keys)
{% endhint %}

<details>

<summary>How to make the first API call</summary>

{% hint style="success" %}
If you need a more detailed walkthrough for setting up your development environment and making a request step by step, feel free to use our [Quickstart guide](https://docs.aimlapi.com/quickstart/setting-up).
{% endhint %}

</details>

## API Schema

{% openapi-operation spec="extract" path="/v1/chat/completions" method="post" %}
[OpenAPI extract](https://raw.githubusercontent.com/aimlapi/api-docs/refs/heads/main/docs/api-references/text-models-llm/scaledown/extract.json)
{% endopenapi-operation %}

## Code Example

{% tabs %}
{% tab title="Python" %}
{% code overflow="wrap" %}
```python
import requests
import json  # for getting a structured output with indentation

response = requests.post(
    "https://api.aimlapi.com/v1/chat/completions",
    headers={
        # Insert your AIML API Key instead of <YOUR_AIMLAPI_KEY>:
        "Authorization": "Bearer <YOUR_AIMLAPI_KEY>",
        "Content-Type": "application/json",
    },
    json={
        "model": "scaledown/extract",
        "messages": [
            {
                "role": "user",
                "content": "Invoice INV-2041 from Northwind Traders, issued 2026-11-28. Total due: 1,250.00 EUR by 2026-12-28."
            }
        ],
        "response_format": {
            "type": "json_schema",
            "json_schema": {
                "name": "invoice",
                "schema": {
                    "type": "object",
                    "properties": {
                        "invoice_number": {
                            "type": "string"
                        },
                        "vendor": {
                            "type": "string"
                        },
                        "total": {
                            "type": "number"
                        },
                        "currency": {
                            "type": "string"
                        },
                        "due_date": {
                            "type": "string"
                        }
                    },
                    "required": [
                        "invoice_number",
                        "vendor",
                        "total",
                        "currency",
                        "due_date"
                    ]
                }
            }
        }
    }
)

data = response.json()
print(json.dumps(data, indent=2, ensure_ascii=False))
```
{% endcode %}
{% endtab %}

{% tab title="JavaScript" %}
{% code overflow="wrap" %}
```javascript
async function main() {
  const response = await fetch('https://api.aimlapi.com/v1/chat/completions', {
    method: 'POST',
    headers: {
      // insert your AIML API Key instead of <YOUR_AIMLAPI_KEY>
      'Authorization': 'Bearer <YOUR_AIMLAPI_KEY>',
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      "model": "scaledown/extract",
      "messages": [
        {
          "role": "user",
          "content": "Invoice INV-2041 from Northwind Traders, issued 2026-11-28. Total due: 1,250.00 EUR by 2026-12-28."
        }
      ],
      "response_format": {
        "type": "json_schema",
        "json_schema": {
          "name": "invoice",
          "schema": {
            "type": "object",
            "properties": {
              "invoice_number": {
                "type": "string"
              },
              "vendor": {
                "type": "string"
              },
              "total": {
                "type": "number"
              },
              "currency": {
                "type": "string"
              },
              "due_date": {
                "type": "string"
              }
            },
            "required": [
              "invoice_number",
              "vendor",
              "total",
              "currency",
              "due_date"
            ]
          }
        }
      }
    }),
  });

  const data = await response.json();
  console.log(JSON.stringify(data, null, 2));
}

main();
```
{% endcode %}
{% endtab %}
{% endtabs %}

<details>

<summary>Response</summary>

{% code overflow="wrap" %}
```json
{
  "id": "chatcmpl-455156020a4447cc874c9ed04dd5556c",
  "object": "chat.completion",
  "created": 1796222333,
  "model": "extract-1",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "{\"entities\":[{\"text\":\"INV-2041\",\"type\":\"invoice_number\",\"confidence\":1.0,\"start\":8,\"end\":16,\"context\":\"Invoice INV-2041 from Northwind Traders, issued 2026-11-28. Total due: 1,250.00 EUR by 2026-12-28.\"},{\"text\":\"Northwind Traders\",\"type\":\"vendor\",\"confidence\":1.0,\"start\":22,\"end\":39,\"context\":\"Invoice INV-2041 from Northwind Traders, issued 2026-11-28. Total due: 1,250.00 EUR by 2026-12-28.\"},{\"text\":\"1,250.00\",\"type\":\"total\",\"confidence\":0.982,\"start\":71,\"end\":79,\"context\":\"Invoice INV-2041 from Northwind Traders, issued 2026-11-28. Total due: 1,250.00 EUR by 2026-12-28.\"},{\"text\":\"EUR\",\"type\":\"currency\",\"confidence\":1.0,\"start\":80,\"end\":83,\"context\":\"Invoice INV-2041 from Northwind Traders, issued 2026-11-28. Total due: 1,250.00 EUR by 2026-12-28.\"},{\"text\":\"2026-12-28\",\"type\":\"due_date\",\"confidence\":0.999,\"start\":87,\"end\":97,\"context\":\"Invoice INV-2041 from Northwind Traders, issued 2026-11-28. Total due: 1,250.00 EUR by 2026-12-28.\"}],\"structured_result\":null,\"ocr_text\":null,\"input_tokens\":266}"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 266,
    "completion_tokens": 0,
    "total_tokens": 266
  }
}
```
{% endcode %}

</details>
