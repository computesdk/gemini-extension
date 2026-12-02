# ComputeSDK extension for Gemini CLI

Give Gemini CLI a real place to run code. This extension connects Gemini CLI to your
ComputeSDK organization so it can create cloud sandboxes, run commands and
long-running processes, read and write files, and share a preview URL for a server it
starts. Each sandbox is placed across sandbox providers (such as Tensorlake, E2B,
Daytona and Modal) through the ComputeSDK gateway, on your own provider keys or on
ComputeSDK's managed accounts.

It also works with ComputeSDK Actions, so Gemini can list your connected repos and
workflows, start a CI run, watch it, and read a failed step's logs. It can show which
provider keys your org has connected and read ComputeSDK benchmark results.

## Install

```sh
gemini extensions install https://github.com/computesdk/gemini-extension
```

## What you need

- A ComputeSDK account and organization at https://platform.computesdk.com.
- Sandboxes on managed accounts use your organization's prepaid credit; sandboxes on
  your own provider keys are billed by that provider.
- CI features need an org admin to connect repositories through the ComputeSDK GitHub
  App first.

## Connecting

The extension connects to one remote MCP server, `https://platform.computesdk.com/mcp`.
The first time it's used, Gemini CLI opens a ComputeSDK sign-in in your browser: sign
in, pick the organization to use, and approve the permissions. You can also start it
with `/mcp auth computesdk`. Nothing else is installed or run on your computer, and
no API key is stored in the extension.

## What it does with your data

- Every action is a call to the ComputeSDK MCP server above, made on your behalf with
  the permissions you approved. Commands, files and processes run inside cloud
  sandboxes, never on your machine.
- Sandboxes run on third-party providers chosen by ComputeSDK's router or by you.
  Code running inside a sandbox can reach the internet.
- Provider API keys and vault secret values are never returned to the agent; it sees
  only whether a key is connected and a masked hint.
- The extension contains no hooks, local servers or scripts; its skills are
  instructions that help the agent use the tools well.

## Skills

- `sandboxes`: create, run, files, processes, preview URLs, and clean-up.
- `actions`: CI runs, logs, dispatch, cancel and re-run.
- `providers`: provider key status and rates.
- `benchmarks`: read benchmark results and reliability.

The skills are synced automatically from
[`plugins/computesdk-router`](https://github.com/computesdk/computesdk/tree/main/plugins/computesdk-router)
in the ComputeSDK repo. Change them there, not here.

## Links

- Website: https://www.computesdk.com
- Privacy policy: https://www.computesdk.com/privacy
- Terms of service: https://www.computesdk.com/terms
- Support: https://www.computesdk.com/support

Licensed under the MIT license.
