# Dialog MCP

Run AI-powered qualitative research interviews directly from your IDE or terminal.

## Installation

### Claude Code

```bash
claude mcp add dialog --transport streamable-http https://api.rundialog.com/mcp
```

### Cursor

```
cursor://anysphere.cursor-deeplink/mcp/install?name=dialog&config=eyJ1cmwiOiJodHRwczo
vL2FwaS5ydW5kaWFsb2cuY29tL21jcCJ9
```

### Manual Configuration (ex. Claude.ai)

Add the following to your MCP settings:

```
{
  "mcpServers": {
    "dialog": {
      "url": "https://api.rundialog.com/mcp"
    }
  }
}
```

### Setup

After adding the MCP, you'll need to create a Dialog account to authorize your
organization. The MCP will guide you through the authentication flow on first use.

### Learn More

Visit https://rundialog.com to learn more about Dialog.
