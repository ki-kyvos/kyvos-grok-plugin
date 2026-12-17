# Kyvos Plugins for Grok Build

Connect Grok Build to the Kyvos semantic layer through its MCP Server and skills to support accurate, high-performance agentic analysis.

## Before You Connect

Ensure that you have:

- A Kyvos deployment with the MCP Server enabled.
- Access to a Kyvos folder and an AI space.

## Install the Plugin

1. Add the Kyvos plugin to Grok Build using one of the following methods:

   - **Git repository:** Select **Import from Git repository** and enter:
     `https://github.com/ki-kyvos/kyvos-grok-plugin`
   - **Local copy:** Clone the repository and add the cloned folder as a plugin marketplace. To get the latest updates later, run `git pull` from the cloned repository folder.

   To clone the repository, run:

   ```bash
   git clone https://github.com/ki-kyvos/kyvos-grok-plugin.git
   ```

2. Install the **Kyvos** plugin. Open **Configure** and provide the following details:

   | Field | Value |
   |---|---|
   | Kyvos MCP URL | `https://<your-kyvos-domain>/mcp` |
   | Kyvos folder name | Your Kyvos folder name |
   | Kyvos AI space name | Your Kyvos AI space name |
   | Kyvos toolkit | `building_blocks` or `insights` |

3. When prompted, sign in to Kyvos. After authentication, verify that the server appears as connected under **MCPs**.

## Configure Environment Variables

If the **Configure** option is unavailable, set the following environment variables:

- `KYVOS_BASE_URL`
- `KYVOS_FOLDER_NAME`
- `KYVOS_SPACE_NAME`
- `KYVOS_TOOLKIT`

After setting the variables, quit and reopen Grok Build.

### macOS

Run the following commands in Terminal:

```bash
launchctl setenv KYVOS_BASE_URL "https://<your-kyvos-domain>/mcp"
launchctl setenv KYVOS_FOLDER_NAME "<your-kyvos-folder-name>"
launchctl setenv KYVOS_SPACE_NAME "<your-kyvos-ai-space-name>"
launchctl setenv KYVOS_TOOLKIT "building_blocks"
```

These environment variables are reset whenever the Mac restarts. Run the commands again after each restart.

### Windows

Run the following commands in PowerShell or Command Prompt:

```powershell
setx KYVOS_BASE_URL "https://<your-kyvos-domain>/mcp"
setx KYVOS_FOLDER_NAME "<your-kyvos-folder-name>"
setx KYVOS_SPACE_NAME "<your-kyvos-ai-space-name>"
setx KYVOS_TOOLKIT "building_blocks"
```

Alternatively, open **Start** and search for **Edit environment variables for your account**.

## Skills

The Kyvos plugin provides the following skills:

| Skill | Example | Description |
|---|---|---|
| `explain-change` | `/explain-change why did refunds rise in November?` | Checks whether a change is significant and identifies its underlying drivers. |
| `discover` | `/discover what am I missing in waste?` | Identifies two or three less-obvious insights in an area and supports each insight with data. |

You can also ask questions directly in chat. The Kyvos MCP Server processes the questions.

## Toolkits

Choose a toolkit based on the level of control required:

- **`insights`:** Kyvos handles each question end to end.
- **`building_blocks`:** The agent works directly with the semantic model, business context graph, and documents, providing more control over the analysis.

## Notes

- Queries run as the signed-in Kyvos user and follow that user's permissions.
- You can also configure Kyvos as a standalone MCP Server in Cursor by adding the following configuration to `~/.cursor/mcp.json`:

  ```json
  {
    "mcpServers": {
      "kyvos": {
        "url": "https://<your-kyvos-domain>/mcp?toolkit=building_blocks",
        "headers": {
          "Kyvos-Folder-Name": "<your-kyvos-folder-name>",
          "Kyvos-Entity-Name": "<your-kyvos-ai-space-name>"
        }
      }
    }
  }
  ```

## Support

For issues or questions, contact [support@kyvos.io](mailto:support@kyvos.io).

## License

Apache-2.0
