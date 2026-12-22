# Serve513 Events

A single-page Claude app that shows Serve513 service day totals: guests, orders, items and services, plus a welcome desk intake diagram and an "Ask the data" box that answers from those totals using the viewer's own Claude usage. It reads live through each viewer's own Serve513 Connector. No event data is stored in this repo.

## Install

`index.html` runs as a claude.ai artifact, not as a standalone web page.

1. In Claude, ask to create an artifact from `index.html`.
2. Declare these capabilities:
   `{"mcp":{"servers":[{"server":"Serve513 Connector","tools":["list_events","get_event"]}]},"desktop":{},"sample":{}}`
3. Open it in the Claude desktop app and press **Install app**.
