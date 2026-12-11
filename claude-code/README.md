# Trace MCP for Claude Code and VS Code

Connect Claude Code or VS Code Agent Plugins to Trace for compute status and GPU/cloud problem diagnosis.

## What Trace does

Trace reads resource state and metadata from the RunPod, Lightning AI, and AWS accounts connected to your Trace workspace. Its diagnosis tools investigate a problem, log excerpt, or last failed deployment and return likely causes, suggested fixes, and confidence. They do not change infrastructure.

Live host-level GPU readings require Trace's paired Linux helper on the specific machine. Provider integrations do not provide live GPU utilization. The optional `notify_level3` tool writes the supplied email and Trace account ID to Trace's Level 3 waitlist; use it only when you explicitly want a notification.

## Install in Claude Code

From a terminal, add this Git-hosted marketplace and install the plugin:

```sh
claude plugin marketplace add Hassan-Salum/trace-mcp-plugin
claude plugin install trace-mcp@trace-coreltex
```

When Claude Code connects to Trace, complete the Trace OAuth sign-in flow when prompted. To check or manage the connection, open `/mcp` in Claude Code.

## Install in VS Code

Open **Chat: Open Customizations**, go to **Browse** → **Configure Marketplaces** → **Add Marketplace**, and enter `Hassan-Salum/trace-mcp-plugin`. Return to Browse, select the Trace marketplace, and install **Trace MCP**. Choose the Copilot harness when prompted, if applicable. Review the source and plugin contents before accepting the marketplace trust prompt.

The VS Code deep link for adding the marketplace is:

```text
vscode://chat-plugin/add-marketplace?ref=Hassan-Salum%2Ftrace-mcp-plugin
```

## Sign in and connect accounts

Authenticate through Trace OAuth when the client prompts you. Add RunPod, Lightning AI, AWS, or GitHub credentials to Trace under [Integrations](https://trace.coreltex.com/app/integrations), not to the AI client or this plugin. This package contains no credentials or API keys.

Example prompts:

- “Show the compute resources connected to my Trace workspace.”
- “Why is my training job failing? Here are the relevant logs: …”
- “Investigate the last failed deployment for my staging service.”
- “What live GPU readings are available from my paired Linux helper?”

## Distribution note

This is a Git-hosted plugin marketplace. It is not a listing in Anthropic's Claude Directory or the VS Code Extension Marketplace.

For account and setup details, see [Trace documentation](https://trace.coreltex.com/docs). Read the [Privacy Policy](https://trace.coreltex.com/privacy) before connecting. Support: [support@coreltex.com](mailto:support@coreltex.com).
