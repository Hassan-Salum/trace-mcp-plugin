# Trace MCP

Connect compatible AI clients to Trace for compute status and GPU/cloud problem diagnosis.

## What Trace does

Trace provides two main MCP functions:

- **Compute status:** Read resource state and metadata from the RunPod, Lightning AI, and AWS accounts connected to your Trace workspace. For live host-level GPU readings, pair Trace's Linux helper with the particular machine. The helper reports only from machines where it is installed and running; provider integrations do not return live GPU utilization.
- **Problem diagnosis:** Investigate a problem or log excerpt, or inspect the last failed deployment using sources connected to Trace. Trace returns likely causes, suggested fixes, confidence, and what evidence could confirm the diagnosis. It does not apply infrastructure changes.

Other tools can check a public URL or report paired-helper status. The optional `notify_level3` tool writes an email address and Trace account ID to the Level 3 waitlist; use it only when you explicitly want a notification.

## Connect

The remote MCP endpoint is:

```text
https://mcp.trace.coreltex.com/mcp
```

Authenticate through Trace OAuth when your client prompts you to sign in. Add RunPod, Lightning AI, AWS, or GitHub credentials to Trace under [Integrations](https://trace.coreltex.com/app/integrations), not to the MCP client or this plugin. This repository includes no credentials or API keys.

### Cursor

Install the Trace plugin from the Cursor Marketplace after it is approved and published. To connect before then, add the endpoint as a remote Streamable HTTP server in Cursor's MCP settings. Cursor supports OAuth for remote MCP servers.

### VS Code

Use **MCP: Add Server**, choose HTTP, and enter the endpoint above. Compatible Agent Plugin hosts can use the portable package in [`agent-plugin/`](agent-plugin/).

### Other MCP clients

Use the endpoint above and follow the client's remote MCP/OAuth connection flow. Client support and directory availability vary. The portable Agent Plugin package is in [`agent-plugin/`](agent-plugin/); its `mcp.json` contains no credentials.

For account and setup details, see [Trace documentation](https://trace.coreltex.com/docs). Read the [Privacy Policy](https://trace.coreltex.com/privacy) before connecting.

## Example prompts

- “Show the compute resources connected to my Trace workspace.”
- “Why is my training job failing? Here are the relevant logs: …”
- “Investigate the last failed deployment for my staging service.”
- “What live GPU readings are available from my paired Linux helper?”

## Safety and support

The status, URL-check, and diagnosis tools are read-only. Trace does not start, stop, or reconfigure provider resources through those tools. The optional Level 3 waitlist tool is the exception because it records a requested email notification.

Support: [support@coreltex.com](mailto:support@coreltex.com)
