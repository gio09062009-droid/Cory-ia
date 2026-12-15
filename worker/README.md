# Cory Worker recovery

This directory contains the source exported from the currently deployed `cory-ai-api` Worker, with only the `SKULL_PROMPT` changed to the theatrical Yandere-inspired persona.

## Safe deployment

The GitHub Actions workflow is manual-only. It does not deploy on every push.

Before running it, add a repository Actions secret named `CLOUDFLARE_API_TOKEN`. The token must belong to the Cloudflare account configured in `wrangler.toml` and have permission to edit Workers scripts. Do not paste the token into source code or chat.

The existing API keys are Cloudflare Worker secrets and are not copied into this repository. After deployment, verify the Worker bindings in Cloudflare and test all three modes plus TTS. If any binding is missing, stop and restore it in Cloudflare before testing.

Workflow: Actions → Deploy Cory Worker → Run workflow.
