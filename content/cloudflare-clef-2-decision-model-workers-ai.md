---
title: "Cloudflare Clef 2: Open-Weight Decision Model Runs on Workers AI"
kicker: AI
description: "Cloudflare releases Clef 2, an Apache 2.0 decision model on Qwen4 MoE that processes text, JSON, and images to output probabilities at $0.24/M tokens."
slug: cloudflare-clef-2-decision-model-workers-ai
date: 2026-12-13
author: The Daily Byte
tags: ["ai", "cloudflare", "workers-ai", "open-source", "ml"]
model: llama-3.3-70b-versatile
image_url: "/images/2026-12-13/cloudflare-clef-2-decision-model-workers-ai.jpg"
---

Cloudflare has released Clef 2, an open-weight decision model that outputs structured probabilities instead of text, runs on Workers AI, and costs a fraction of traditional LLM inference.

## What Clef 2 actually does

Most large language models generate tokens. Clef 2 doesn't. Given a prompt — text, JSON, or up to 32 images — it returns a probability distribution over a predefined label set. Think classification, routing, or policy decisions where you need calibrated confidence scores, not prose.

The model sits on a Qwen4 mixture-of-experts backbone. Cloudflare hasn't disclosed the exact parameter count, but the MoE architecture means only a subset of experts activates per forward pass, keeping latency low. The Apache 2.0 license means you can download weights, fine-tune, and deploy commercially without restriction.

## Why "decision model" matters

Traditional LLMs forced into classification roles hallucinate, ignore label constraints, and require prompt engineering gymnastics. Clef 2 was trained end-to-end for decision tasks: the output head emits logits over your label vocabulary, then a softmax yields probabilities that sum to one.

This changes how you build routing logic. Instead of asking an LLM "which department handles this ticket?" and parsing free text, you feed the ticket + label set `["billing", "tech", "sales"]` and get `{"billing": 0.72, "tech": 0.18, "sales": 0.10}`. Threshold at 0.6, fallback to human review below. Deterministic, auditable, fast.

## Multimodal input, structured output

Clef 2 accepts three input modalities in a single request:
- Plain text or JSON (up to context window)
- Up to 32 images (base64-encoded or URLs)
- Mixed batches: text + images together

The image encoder projects visual tokens into the same latent space as text. This enables use cases like: "given this product photo and return reason, classify as `defective`, `wrong_size`, `changed_mind`, `other`." No separate vision model + LLM pipeline required.

Context window details weren't specified in the release. Qwen4-series models typically support 32K–128K tokens; expect Clef 2 to land in that range.

## Workers AI deployment: zero-ops, pay-per-token

Clef 2 is available now on Cloudflare Workers AI. No GPU provisioning, no container builds. Call it via REST or the Workers AI SDK:

```bash
curl -X POST "https://api.cloudflare.com/client/v4/accounts/${ACCOUNT_ID}/ai/run/@cf/cloudflare/clef-2" \
  -H "Authorization: Bearer ${API_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "inputs": {
      "text": "Customer says the screen flickers when charging",
      "labels": ["hardware", "software", "accessory", "user_error"]
    }
  }'
```

Response:
```json
{
  "result": {
    "probabilities": {
      "hardware": 0.68,
      "software": 0.12,
      "accessory": 0.15,
      "user_error": 0.05
    }
  }
}
```

Pricing: **$0.24 per million input tokens**. Output tokens aren't charged separately — you're paying for the forward pass. For comparison, GPT-4o-mini runs ~$0.15/M input but requires multiple calls + parsing for the same task. Clef 2's single-pass design often works out cheaper end-to-end.

## Local inference: weights are downloadable

Apache 2.0 means the weights live on Hugging Face (repo: `cloudflare/clef-2`). You can run it locally with `transformers` and `accelerate`:

```python
from transformers import AutoModelForSequenceClassification, AutoTokenizer
import torch

model = AutoModelForSequenceClassification.from_pretrained(
    "cloudflare/clef-2", device_map="auto", torch_dtype=torch.bfloat16
)
tokenizer = AutoTokenizer.from_pretrained("cloudflare/clef-2")

labels = ["billing", "tech", "sales"]
text = "My invoice shows a charge for a plan I cancelled"
inputs = tokenizer(text, return_tensors="pt").to(model.device)
logits = model(**inputs).logits
probs = torch.softmax(logits, dim=-1).squeeze().tolist()
print(dict(zip(labels, probs)))
```

Expect ~4–8 GB VRAM for the active expert subset. Full MoE weight set is larger but only shards load per request.

## Fine-tuning for domain labels

Because the label set is defined at inference time, you don't need to fine-tune for new taxonomies — just pass different labels. But if your domain has specialized semantics (medical codes, legal clauses, proprietary defect categories), LoRA fine-tuning on the classification head adapts the model in minutes on a single A100.

Cloudflare's release notes suggest the base model generalizes well to unseen label sets, but domain adaptation helps when label semantics diverge from pretraining distribution.

## Limits and unknowns

- **No streaming**: Decision models return one probability vector per request. Not suited for generative tasks.
- **Label set size**: Practical limit likely ~1,000 labels before softmax saturation degrades calibration. Cloudflare hasn't published a hard cap.
- **Calibration quality**: The release claims "well-calibrated probabilities" but no ECE (Expected Calibration Error) numbers were provided. Treat high-confidence outputs as signals, not guarantees.
- **Image resolution**: Max resolution per image not documented. Qwen-VL variants typically cap at 448×448 or 896×896; expect similar.
- **Batch API**: Workers AI supports batched requests; throughput scales with Cloudflare's edge capacity.

## Key takeaways

- **Clef 2 is a decision model, not a chat model** — it outputs probabilities over your labels, not text
- **Multimodal by design**: text, JSON, and up to 32 images in one forward pass
- **Apache 2.0 + downloadable weights** — run on Workers AI or self-host anywhere
- **$0.24/M input tokens** on Workers AI; no output token charges
- **Single-call classification** replaces multi-step LLM + parsing pipelines
- **Fine-tunable** via LoRA for domain-specific label semantics
- **Available now** — try it on Workers AI or pull `cloudflare/clef-2` from Hugging Face