---
description: what the service is and is not; read before any build stage
status: draft
---
# Product principles

- **It is Erik's MSP tool first.** Clients use it because Erik manages their printers. Every feature is judged by one question: does it make managing client printers faster or less error-prone?
- **Print from anywhere, no drivers on the user's device.** Like Google Cloud Print: the connector at the site does the talking to the printer.
- **One pane for every client.** Multi-tenant from day one: each client is a tenant, isolated from every other.
- **Boring and reliable beats clever.** A job either prints or tells the user and Erik why it didn't.
- **Printer-side extensions come later and gated.** Vendor app platforms first; custom firmware only per [fleet rules](../fleet/CONTEXT.md).

Not in scope (for now): public or guest printing, a print shop, billing per page.
