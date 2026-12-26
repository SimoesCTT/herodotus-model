# Attribution and licence

The Herodotus translation model weights are **Hy-MT3-1.8B** by Tencent, in
its GGUF (Q4_K_M) build, redistributed by reference (download link in
`model.json`) unmodified under the Apache License 2.0. Full licence text:
`LICENSE`. The upstream licence file states: "Tencent Hy-MT3 is licensed
under Apache-2.0. Tencent Hy-MT3 does not impose any additional
restrictions beyond those specified in the license."

- Upstream model: https://huggingface.co/tencent/Hy-MT3-1.8B
- GGUF weights: https://huggingface.co/tencent/Hy-MT3-1.8B-GGUF
  (`Hy-MT3-1.8B-Q4_K_M.gguf`, 1,348,432,160 bytes,
  SHA-256 `bae6e591103654ff43ef0de7d1492f6e6df1f955505f6bb2cc52e86fc399a942`)
- Upstream source: https://github.com/Tencent-Hunyuan/Hy-MT3
- Licence: Apache License 2.0

Language support, verified from the upstream model card (accessed
2026-12-26): Hy-MT3 supports 102 languages, expanding from 38 in Hy-MT2.
Portuguese (`pt`) and Malay (`ms`) are both listed among the 33 languages
supported since Hy-MT2 and carried into Hy-MT3.

Herodotus branding, the Rust CLI and this packaging are by Americo Simoes
(OLYSSIPO). The weights themselves remain Apache 2.0; anyone may use them
commercially with attribution.
