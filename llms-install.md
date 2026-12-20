# Installing GSTkite

GSTkite is a hosted remote MCP server. There is nothing to download, build or run locally.

1. Add a remote MCP server with:
   - Name: `gstkite`
   - URL: `https://gstkite.com/mcp`
   - Transport: Streamable HTTP (`"type": "streamableHttp"`)
   - Authentication: OAuth. The server supports dynamic client registration and PKCE, so no client ID, secret or API key is needed.

   Example settings entry:

   ```json
   {
     "mcpServers": {
       "gstkite": {
         "type": "streamableHttp",
         "url": "https://gstkite.com/mcp"
       }
     }
   }
   ```

2. When the first tool is used, a browser window opens on gstkite.com. Sign in with a GSTkite account (sign up at https://gstkite.com; a free plan is available) and press Allow.

3. Check it works by asking: "Check whether 29AAQFP2233N1ZN is a valid GSTIN."

Sample files to try the other tools (sales and purchase registers and a GSTR-2B) are in the `samples` folder of this repository.

Notes for the assistant: start with `get_business_profile`; if there is none, ask for the GSTIN, legal name, address and filing frequency and call `set_business_profile`. GSTkite prepares drafts for review and never files a return. Support: support@gstkite.com
