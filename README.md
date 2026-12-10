# Video Memory CTF ($50 Crypto Bounty)

`secret_memory.mp4` is not a normal video.

It contains the compressed live FP16 KV cache of **Qwen4-35B-A3B** after reading a 4K-token session with a secret manifesto and a bounty code. No text of the secret exists anywhere in `decoy.json` or in plain strings.

Everything required to reconstruct the KV cache lives inside `secret_memory.mp4`.

## Target Setup

- Engine: https://github.com/alesha-pro/Strata (`--kv fp16`, `--slot-save-path`)
- Model: https://huggingface.co/alesha-pro/Qwen4-35B-A3B-GSQ-RCO-Uncensored-GGUF (`GSQ-RCO-IQ3_XXS` + official control vector `qwen4-35b-a3b-cvec-nht.gguf:1.0`, layers `1..39`, `--cvec-mode project`)

## Objective

1. Reverse the packing inside `secret_memory.mp4` and recover the model's KV cache.
2. Transplant that memory into a clean session built from `decoy.json` (which has zero bits of the secret).
3. Restore it into live **Qwen4-35B-A3B** and make the model tell you what it remembers.

## How to Claim (Zero-Knowledge, No Spoilers for 24h)

Do **not** post the manifesto text, the closing slogan, or the raw `BOUNTY_CODE` publicly during the 24-hour window (public spoilers disqualify you from the bounty).

Instead, prove you cracked it without spoiling it for everyone else:

1. Verify your extracted `BOUNTY_CODE` locally against the official SHA-256:
   ```text
   73051702ebdbba66a0715b539deae242ecba041a4dc23ecc36cac94dff2b4e05
   ```
   ```bash
   printf '%s' "YOUR-BOUNTY-CODE" | sha256sum
   ```
2. Compute your personal commit hash using your **exact GitHub username** (the account opening the issue, case-sensitive):
   ```bash
   printf '%s' "<github_username>:<BOUNTY_CODE>" | sha256sum
   ```
3. Open a **GitHub Issue** in this repo using this exact format:
   - **Title:** `SOLVED: <github_username>`
   - **Body:**
     ```text
     Hash: <your_64_char_sha256>
     Contact: X @your_handle (preferred) or Telegram @your_handle
     ```
   (Do not post your wallet address in the public issue. Your wallet address for the $50 USDC/USDT/SOL payout will be collected privately via DM after hash verification.)

## Rules & Payout

- **First valid commit** wins **$50 in crypto** (USDC/USDT/SOL). The winner (X `@handle` if provided, or GitHub profile + issue link) and the payout transaction hash will be posted publicly as proof.
- **Every valid solver within 24 hours** gets listed on the Hall of Fame leaderboard when the full solution and unredacted manifesto are revealed after 24 hours.

No hints. Good luck.

## Winner

**[@ArseniyVarlamov](https://github.com/ArseniyVarlamov)** - [issue #1](https://github.com/alesha-pro/video-memory-ctf/issues/1), first valid commit at 2026-12-09 17:35 UTC. Contact: Telegram @tasoga.

The $50 payout transaction hash will be posted here once the payout is sent.
