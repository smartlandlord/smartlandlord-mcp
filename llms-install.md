# Installing SmartLandlord

SmartLandlord is a hosted (remote) MCP server. There is nothing to build or download.

1. Add this entry to the MCP settings of your client:

   ```json
   {
     "mcpServers": {
       "smartlandlord": {
         "type": "streamableHttp",
         "url": "https://mcp.smartlandlord.net/mcp"
       }
     }
   }
   ```

2. Connect. The client opens a browser window for the OAuth sign-in. No API key is needed.
3. The user needs a SmartLandlord account (https://www.smartlandlord.net, the first property is free) and chooses which data the client may read.
