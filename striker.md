## HTTP APIs (agentsh gateway)

- Prefer environment variables ending in `_API_URL` as the API base URL when present.
- Do not call the real upstream host directly if a matching `*_API_URL` exists.
- On 403 / blocked access to an external API: run `env | grep '_API_URL'`, pick the matching service URL, and retry with that as the base (append the same path).
