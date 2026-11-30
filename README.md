# nnlink-cutover-blob

`nnlink-cutover.enc` is an **AES-256-CBC (PBKDF2, 600k iter)** encrypted tar of the
cutover keys, the eero desired-state, and the topology reports. It is **ciphertext
only** - useless without the passphrase, which is held offline (1Password).

Decrypt:
```
openssl enc -d -aes-256-cbc -pbkdf2 -iter 600000 -in nnlink-cutover.enc -pass pass:'<passphrase>' | tar -xf -
```
Runbook: [cutover-runbook.md](cutover-runbook.md) in this repo (a copy of the claude.ai Project doc
`claude/cutover-runbook.md`).

Status: the eero gateway cutover was executed on 2026-11-18; the eero Max 7 is now the gateway at
192.168.1.1. The runbook and this bundle are kept as the record and as a recovery lifeline. The
eero-toolkit it mentions now lives in `norjms/local-ai-stack` under `tools/eero-toolkit/` (the
`norjms/eero-toolkit` repo was archived on 2026-11-24).
