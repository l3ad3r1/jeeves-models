# jeeves-models

Model files downloaded by the Jeeves Android app.

## functiongemma-270m-jeeves-ft2 (Q8_0 GGUF)

A full fine-tune of Google's FunctionGemma 270M for Jeeves' on-device tool caller. It picks one of the app's own
tools and fills in its arguments in FunctionGemma's call format, or declines when the offered tool doesn't fit.

- Base model: `google/functiongemma-270m-it`. Weights came from the `unsloth/functiongemma-270m-it` copy.
- Training data: synthetic requests for the app's 59 tools, written by Qwen3-30B-A3B-Instruct-2507 (Apache-2.0) and
  checked against each tool's schema. It includes "no call" examples for requests a tool cannot serve.
- Held-out test on 358 requests, run on a phone with the same prompt the app builds:

| | base | this model |
|---|---|---|
| correct calls | 41% | 73% |
| false calls on requests the tool can't serve | 17% | 8% |

| file | size | sha256 |
|---|---|---|
| `functiongemma-270m-jeeves-ft2-Q8_0.gguf` | 291,557,792 bytes | `f872af51758217cf3aa07fa50cc3b218b7188f9730f005d78f4f5221778bd22c` |

It is made for Jeeves' prompt format and tool set, and it is not a general-purpose model.

## License

This is a Model Derivative of Gemma. Gemma is provided under and subject to the Gemma Terms of Use found at
https://ai.google.dev/gemma/terms, and its use is subject to the Gemma Prohibited Use Policy at
https://ai.google.dev/gemma/prohibited_use_policy. By using this model you agree to those Terms. This model was
modified from the original by fine-tuning.

## wepm2b-jeeves (Q4_K_M GGUF)

[WePocketModel 1.0 2B](https://huggingface.co/tencent/WePocketModel1.0-2B-GGUF) by Tencent (WeChat AI), offered in
Jeeves as an optional on-device chat model. The weights are unchanged from Tencent's `language-Q4_K_M.gguf`.

**What was changed:** only the embedded chat template, replaced with the plain ChatML template in
[`wepm2b-chat-template.jinja`](wepm2b-chat-template.jinja). The original template raises "No user query found in
messages" when it is rendered with only a system message, which aborts llama.cpp's Jinja engine. The replacement
renders text turns exactly as the original does: `<|im_start|>role\n…<|im_end|>`, with no thinking block.

Only the language model is included. The vision encoder and the embedding and decision heads need Tencent's own
runtime, and Jeeves does not use them.

| file | size | sha256 |
|---|---|---|
| `wepm2b-jeeves-Q4_K_M.gguf` | 1,274,389,024 bytes | `a86133c65fbfaa993b80478e5f062115157c85c44491ef5f51db2da7b4c70dcb` |

License: Apache-2.0, see [WePocketModel-LICENSE.txt](WePocketModel-LICENSE.txt). Copyright (C) 2026 Tencent.
