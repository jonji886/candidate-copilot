# Sync

Use this workflow for optional local CSV and Feishu Base synchronization.

- Sync low-sensitivity status fields only.
- Never sync candidate facts, raw JD text, resume bodies, or credentials.
- If local and Base values conflict, surface both and require a human choice.
- Do not silently overwrite the newer side.
