# OwlX

![OwlX](assets/icon.png)

IT support for your AI.

Give your AI assistant the tools to investigate IT issues, explain what it finds,
and act with your permission. OwlX connects your assistant to enrolled computers
for device discovery, diagnostics, and permitted screen and device actions.
Windows, macOS, and Linux support depends on the device and enabled features.

## Connect in Grok Build

This native Grok Build plugin contains one hosted HTTP MCP connection at
`https://api.owlx.com/mcp`. It contains no executable, local command, hook, skill,
static bearer token, client secret, or environment-variable configuration.

After installing the plugin, complete the client's native OAuth sign-in with
Microsoft using your OwlX account. Access requires an applicable OwlX plan and
permission to an enrolled device. Each user's account permissions, organization
policy, device support, and required human approvals govern the available actions.
The package does not grant access to any computer by itself.

## Try it

- Which computers can I support in OwlX, and which are online?
- My laptop is slow. Help me find it and check CPU and memory use.
- Help me inspect an error in an app window and explain what to try next.

## Network and data access

- MCP and OAuth discovery: `https://api.owlx.com/mcp` and the advertised
  well-known OAuth metadata on `https://api.owlx.com`.
- Microsoft sign-in: the Microsoft identity provider advertised by OwlX's OAuth
  authorization flow. No password or token is bundled in this plugin.
- Documentation, privacy, and support: `https://connect.owlx.com`; corporate
  website: `https://owlx.com`.

Device diagnostics, screen content, and permitted actions can involve personal
or business data. Only authorize an account appropriate for the task. The root
endpoint's platform administration tools are currently hidden.

## Review status

Prepared for catalog review; not yet an approved public listing. Grok Build
installation, its exact OAuth callback, and the reviewer scenarios still require
qualification. A working connection in another client does not prove this one.
Grok web and Grok Bot use a separate connector submission and review process.

## Help and license

[Connection guide](https://connect.owlx.com/mcp/index.html) ·
[Troubleshooting](https://connect.owlx.com/mcp/index.html#troubleshooting) ·
[Privacy policy](https://connect.owlx.com/legal/privacy) ·
[Service terms](https://connect.owlx.com/legal/remote)

Copyright 2026 OwlX Inc. Distributed under the [OwlX plugin distribution license](LICENSE).
