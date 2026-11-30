# Local Translator — self-hosted translation

A reference implementation guide using [LibreTranslate](https://github.com/LibreTranslate/LibreTranslate), a local machine translation service powered by Argos Translate. This is a suggested implementation, not a recovered copy of an existing custom translator.

## 1. Requirements

- A Linux host with Docker and Docker Compose, or a supported TrueNAS Custom App deployment.
- Sufficient RAM and persistent disk space for the desired language models.
- Internet during the initial image and model download. Translation can run offline once the required models are available.

## 2. Start the service

Clone this repository and run:

```sh
docker compose config
docker compose up -d
docker compose logs -f translator
```

Allow the model installation to finish. The example uses English, Dutch and French as a starting selection; check which pairs are actually available. Open http://localhost:5000 on the host and use the built-in web interface. On a NAS, change the bind address to the private LAN address if needed and restrict access with firewall or VPN. Do not publish the unauthenticated API to the internet.

## 3. Check supported languages and translate

```sh
curl -fsS http://localhost:5000/languages
curl -fsS http://localhost:5000/translate \
  -H 'Content-Type: application/json' \
  -d '{"q":"Hello, how are you?","source":"en","target":"nl","format":"text"}'
```

The response contains translatedText on success. A language listed in the response may not support every possible target; inspect its targets first. Translation quality varies by pair.

## 4. Build a custom frontend

Create two text areas, source and target selectors populated from /languages, a swap button, a translate button and a copy-output action. Send JSON via POST /translate and show translatedText. Handle loading, empty input, unsupported pairs, request failures and timeouts. Escape output as plain text, never inject raw HTML.

For deployment, serve the frontend and API on the same origin using a private reverse proxy, or configure a restricted CORS policy if separate origins are necessary. Never put secrets into frontend JavaScript.

## 5. Offline operation and updates

After downloading the required models, stop external connectivity and verify the language endpoint and several translations. For a completely disconnected installation, follow the upstream build instructions to prepare an image with models included on a connected machine first, then transfer it securely. Use reviewed pinned image versions for reproducible deployments.

## 6. Troubleshooting and security

- Startup takes time while models initialize; inspect logs before restarting.
- If an unsupported pair fails, check /languages and installed models.
- If memory is exhausted, use fewer languages, fewer worker threads or a larger host.
- If accessing remotely, verify network binding and firewall rules.
- Protect any shared deployment with authentication, request limits and TLS; keep user inputs private.
- Back up model/configuration data as appropriate and review upstream licensing before redistributing software or models.

## Sources

- [LibreTranslate documentation](https://docs.libretranslate.com/)
- [Installation](https://docs.libretranslate.com/guides/installation/)
- [Offline build instructions](https://docs.libretranslate.com/guides/build_from_sources/)
- [API documentation](https://docs.libretranslate.com/api/)

This configuration is an untested reference example; verify it on your own machine.

## Step-by-step validation and troubleshooting

1. Choose a persistent model directory and an unused private service port. Back up the existing configuration before replacing an application.
2. Start the service and inspect the startup logs until model initialization finishes.
3. Query /languages to confirm source and target pairs rather than assuming all installed languages translate in every direction.
4. Test a short neutral phrase in both directions. Check punctuation, Unicode and multiline input.
5. Implement a frontend with source/target selectors, loading and error states, and a copy button. Disable submission for empty input and avoid placing credentials in browser code.
6. Test offline operation with external connectivity disabled but the local network intact. Record the model and service versions for reproducibility.

```sh
docker compose ps
docker compose logs --tail 100 translator
curl -fsS http://127.0.0.1:5000/languages
```

| Problem | What to check |
| --- | --- |
| Connection refused | Service status, port mapping, local bind address and firewall. |
| Models not loaded | Startup logs, model download completion, permissions and persistent storage. |
| Unsupported language pair | Inspect available targets returned by /languages; install supported models. |
| Slow translation | CPU/RAM limits, input size, worker count and concurrent requests. |
| Browser CORS error | Use same-origin deployment or a narrowly scoped origin policy. |
| HTTP 401/403 | Check configured authentication; never disable authentication just to solve remote access. |
| HTTP 429 or timeout | Reduce concurrency, retry conservatively and review service limits. |

Keep user text, API keys, private URLs and logs out of public repositories. Restore the previous app configuration if an update fails. This guide is a reference implementation, not a verified copy of the user's original translator.
