# ComputeSDK

The `computesdk` MCP server connects you to the user's ComputeSDK organization at
https://platform.computesdk.com. Use it to run code in cloud sandboxes instead of on
the user's machine, to work with ComputeSDK Actions CI runs, to check which provider
keys the organization has connected, and to read benchmark results.

- The first tool call opens a ComputeSDK sign-in in the browser. If a call fails
  with an auth error, ask the user to run `/mcp auth computesdk`.
- Commands, files and processes run inside remote sandboxes. Destroy sandboxes you
  no longer need.
- Load the matching skill before a task: `sandboxes`, `actions`, `providers` or
  `benchmarks`.
