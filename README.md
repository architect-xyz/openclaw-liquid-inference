# Architect Inference for OpenClaw

Adds [Architect Inference](https://architect.co/inference/) to
[OpenClaw](https://openclaw.ai) as the model provider `liquid`. Architect
Inference is an auction exchange for LLM inference, from
[Architect](https://architect.co). The exchange auctions each model request,
fixes a price cap before the first token and charges for the tokens used.

The provider id `liquid`, the `LIQUID_API_KEY` variable and the `liquid.auto`
model keep their names, so an existing setup keeps working.

## Requirements

- OpenClaw 2026.10.5 or later, on Node 24.16 or later.
- An Architect Inference buyer key with the `spend` scope. See
  [API keys](https://architect.co/inference/docs/keys).

## Install

```bash
openclaw plugins install clawhub:@architect-xyz/openclaw-liquid-inference --accept-capabilities
printf '%s\n' "$LIQUID_API_KEY" | openclaw models auth paste-api-key --provider liquid --agent main
openclaw config set agents.defaults.model.primary "liquid/liquid.auto"
```

`--accept-capabilities` accepts what the plugin declares: a model provider.
The second command saves the key in OpenClaw's credential store, so a gateway
that runs as a service does not need the environment variable. `openclaw
onboard` also offers Architect Inference as a provider and asks for the key.

The plugin keeps your other providers and fallbacks. It sets
`liquid/liquid.auto` as the primary model only when no primary model is set.

## Cap

Every request carries `x-liquid-cap-usd`. The exchange refuses an offer that
cannot fit the cap, and a refused request costs nothing. The default cap is 1
USD. To change it:

```bash
openclaw config set plugins.entries.liquid.config.capUsd 0.25 --strict-json
```

A task sends several requests, so the cap does not limit the total charge of
a task. Set a spend limit on the key to limit total spend.

OpenClaw's own cost estimate for this provider stays at zero. The receipt in
the console shows the charge of each request, labelled OpenClaw.

## Models

`liquid/liquid.auto` lets the exchange choose a model for each request. The
plugin reads the exchange's model list at start, so `openclaw models list`
shows every model on the exchange, with its context window and whether it
takes images. Any other name also works as `liquid/<name>`, such as a preset
that you saved in the console. The exchange resolves the name on each
request.

Each model has an output limit of 8,192 tokens. Most offers accept no larger
output limit.

## Configuration

| Key                                        | Default                                     | Purpose                                 |
| ------------------------------------------ | ------------------------------------------- | --------------------------------------- |
| `plugins.entries.liquid.config.capUsd`     | `1`                                         | The most that one request may cost.     |
| `plugins.entries.liquid.config.baseUrl`    | `https://router.inference.ai.exchange/v1`   | The exchange's OpenAI-compatible endpoint. |
| `plugins.entries.liquid.config.headers`    | `{}`                                        | Extra headers on every request.         |

Every request also carries `X-Title: OpenClaw`, which labels the client on
receipts. An extra header with the name of a default header replaces it. See
[Purchasing rules](https://architect.co/inference/docs/rules) for the headers
the exchange reads.

## Refusals

| Response | Cause                                                            |
| -------- | ---------------------------------------------------------------- |
| `401`    | The saved key is wrong or expired. Save it again.               |
| `402`    | The balance or the key's spend limit does not cover the request. |
| `400`    | `eligibility.excluded` in the body names the rule each offer did not meet. |

OpenClaw retries `429` and `503`. A `402` disables the key for a short
window; adding credit does not end the window.

A newer OpenClaw refuses `openclaw config set` while a gateway runs. Run
`openclaw gateway stop` first, then start the gateway again. See
[the OpenClaw guide](https://architect.co/inference/docs/connect-openclaw) for
fallbacks, retries and troubleshooting.

## Development

```bash
npm install
npm run typecheck
npm test
npm run build
```

OpenClaw loads `dist/index.js`, a single file built from `index.ts`. It is
committed, because OpenClaw installs a plugin without running its scripts.
CI refuses a change that leaves `dist` stale.

To install a checkout into a throwaway profile:

```bash
openclaw --profile liquid-dev plugins install --link . --force
```

To test the packaged install:

```bash
npm pack --pack-destination /tmp
openclaw plugins install npm-pack:/tmp/architect-xyz-openclaw-liquid-inference-0.1.3.tgz --force
openclaw plugins inspect liquid --runtime --json
```

## Release

Set the version in `package.json`, commit, and push a tag `v<version>`. The
tag run checks the build and previews the publish. Then publish from the
Actions tab: run the release workflow with the tag selected as the branch or
tag to run on, and `dry_run` off. ClawHub trusts the dispatched run directly,
so no secret is needed.

```bash
gh workflow run release.yml --ref v<version> -f dry_run=false
```

## Links

- [Architect Inference](https://architect.co/inference/): the exchange.
- [Documentation](https://architect.co/inference/docs): guides for each app and API.
- [Models](https://architect.co/inference/models): the models on the exchange and their prices.

Other open-source tools for Architect Inference:

| Repository                                                                              | What it is                                                  |
| --------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| [arc-cli](https://github.com/architect-xyz/arc-cli)                                     | The `arc` command. It runs a coding agent on the exchange.  |
| [liquid-inference-guide](https://github.com/architect-xyz/liquid-inference-guide)       | Setup guides, agent skills and reference provider code.     |
| [ai-sdk-provider](https://github.com/architect-xyz/ai-sdk-provider)                     | The provider for the Vercel AI SDK.                         |
| [hermes-liquid-inference](https://github.com/architect-xyz/hermes-liquid-inference)     | The plugin for Hermes Agent.                                |
| [liquid-dify-plugin](https://github.com/architect-xyz/liquid-dify-plugin)               | The plugin for Dify.                                        |
| [liquid-dsh-plugin](https://github.com/architect-xyz/liquid-dsh-plugin)                 | The plugin for DeepSeek Harness.                            |
| [comfyui-liquid-inference](https://github.com/architect-xyz/comfyui-liquid-inference)   | The image and video nodes for ComfyUI.                      |
