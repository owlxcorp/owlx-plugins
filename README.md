# OwlX

![OwlX](assets/icon.png)

Give your AI assistant the tools to investigate IT issues, explain what it finds, and act with your permission.

Connect your AI assistant to OwlX to work through IT issues from the first question to a fix. If a user reports a slow laptop, ask your assistant to find it by name, check CPU and memory use, and explain what the readings suggest. If the next step is in an app, your assistant can view the window and interact with its controls on supported computers.

MSPs and internal IT teams can use OwlX with enrolled Windows, macOS, and Linux devices. Your assistant can access only the organizations, devices, and actions your account is authorized to use. Device support and organization policy determine which tools are available. Actions that require human approval wait for that approval.

Sign in with Microsoft using your OwlX account. You’ll need an applicable OwlX plan, access to an enrolled device, and your own AI subscription.

## Connect

MCP endpoint: `https://api.owlx.com/mcp`. Use native OAuth discovery and Microsoft sign-in.

[Connection guide](https://connect.owlx.com/mcp/index.html) · [Support](https://connect.owlx.com/mcp/index.html#troubleshooting) · [Privacy policy](https://connect.owlx.com/legal/privacy)

## Packages

- `openai/`: OpenAI plugin manifest and MCP configuration.
- `claude/`: Claude plugin; the root marketplace catalog references this folder.
- `antigravity/`: Google Antigravity plugin and MCP configuration.
- `grok/`: Grok web / Grok Bot connector handoff with listing copy and artwork.
- `grok-build/`: Native Grok Build plugin with a hosted HTTP MCP connection.

## Grok publication

Grok web and Grok Bot use the [connector submission form](https://grok.com/marketplace/submit-a-plugin), which accepts the MCP URL directly. As of December 1, 2026, the form labels Grok web listings coming soon. The connector submission is being prepared and has not been submitted. Grok Build uses a separate [official catalog PR](https://github.com/xai-org/plugin-marketplace/blob/main/CONTRIBUTING.md) pinned to a public commit and the `grok-build` directory. No Grok listing or client qualification is implied by this source publication.

## Claude Code installation

```text
/plugin install owlx --marketplace owlxcorp/owlx-plugins
```

This repository distributes OwlX’s own packages. It does not imply approval or availability in any provider’s public directory. Provider review and OAuth qualification remain separate.

## Review

`review-cases.json` contains proposed reviewer scenarios, not executed results. An isolated reviewer tenant and enrolled test device are required. Do not use customer data for review. Platform administration MCP tools are currently unavailable.

## License

See [LICENSE](LICENSE). Access to the hosted service requires the applicable account, plan, permissions and approvals.
