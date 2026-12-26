# Herodotus Translation Model

![Herodotus](docs/cover.png)

The model behind **Herodotus**, the offline document and book translator.
A 1.8-billion-parameter translation model covering **102 languages —
including Malay and Portuguese** — small enough to translate a whole book
on an ordinary laptop CPU, with no cloud and no per-word billing.

**Get the app:** [Herodotus](https://github.com/SimoesCTT/herodotus-translate)
**Page:** https://simoesctt.github.io/herodotus-translate/

## Model card

| | |
|---|---|
| Parameters | 1.8B |
| Weights | GGUF Q4_K_M, 1,348,432,160 bytes (about 1.3 GB) |
| Languages | 102, including Malay (`ms`) and Portuguese (`pt`) |
| Context | 8,192 tokens |
| Runtime | llama.cpp-compatible (`llama-completion` / `llama-cli`) |
| Licence | Apache License 2.0 (see LICENSE and ATTRIBUTION.md) |
| SHA-256 | `bae6e591103654ff43ef0de7d1492f6e6df1f955505f6bb2cc52e86fc399a942` |

## Download

The weights download link, size and checksum are in
[`model.json`](model.json) — that manifest is what `herodotus setup`
reads, downloads and checksum-verifies automatically:

```bash
herodotus setup
herodotus text "The histories of Herodotus" --to ms
herodotus translate book.md --to pt -o livro.md
```

## Languages

Malay, Portuguese, English, Chinese (including Traditional), French,
Spanish, Indonesian, Arabic, Japanese, Korean, German, Italian, Russian,
Hindi, Thai, Vietnamese, Filipino, Turkish, Polish, Dutch, Ukrainian,
Greek, Welsh, Catalan, Romanian, Hungarian, Bulgarian, Serbian, Croatian,
Slovak, Maltese and many more — 102 in total. The model follows
translation instructions, including terminology (glossary) and style
instructions, which is how Herodotus keeps names and terms consistent
across a whole book.

## Use it

The easy way is the **Herodotus** Rust CLI: free demo (one document at a
time, 3 a day), **Herodotus Pro US$9/month** for batch folders, whole
books, glossary and style control. **Subscribe to Herodotus Pro (US$9/month):** [Stripe checkout](https://buy.stripe.com/cNi28keH50dz1BnfibbbG0C) or [Payhip](https://payhip.com/b/q9cBE). Your monthly unlock code is emailed after payment. No refunds.

Developers may use the weights under Apache 2.0, including commercially,
keeping the licence and attribution notices.

## Honest limits

- The 1.8B size is chosen for laptop CPUs; larger siblings exist upstream
  (see ATTRIBUTION.md) for those with the hardware.
- Machine translation is not a human translator: check legal or literary
  output before relying on it.
- This is a packaging of the upstream model under its licence, not a
  retrain. See ATTRIBUTION.md.

Built and packaged by Americo Simoes (OLYSSIPO). Support:
amexsimoes@gmail.com
